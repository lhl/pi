# Thinking Effort, Reasoning Levels, and Agent Modes in Pi

> **Status:** living research and planning document
>
> **Last checked:** 2026-07-11
>
> **Pi checkout:** `4c1861033b63a04563547ccdb5ed2bf31d4fdcd3`
>
> **Shisa `codex-pool` checkout:** `83bb8ba`
>
> **Primary upstream:** <https://github.com/earendil-works/pi>

This document explains how Pi represents and sends reasoning effort, how model-specific level mappings work, where dynamic model catalogs fit, why Codex Ultra is not just another API effort, and how Shisa can expose these capabilities correctly. It is intended to be sufficient context for planning and implementation by a developer or coding agent without repeating the original investigation.

The document is deliberately broader than one issue. It should remain the central place to:

- record upstream Pi issues and implementation changes;
- document exact current behavior and sharp corners;
- distinguish provider wire capabilities from client/agent modes;
- compare implementation options;
- plan Shisa and Pi changes;
- add test and acceptance criteria;
- track unresolved questions and new evidence.

## Contents

1. [Executive summary](#executive-summary)
2. [Evidence and terminology](#evidence-and-terminology)
3. [Pi's current model](#pis-current-model)
4. [Exact `thinkingLevelMap` behavior](#exact-thinkinglevelmap-behavior)
5. [End-to-end request flow](#end-to-end-request-flow)
6. [Provider-specific serialization](#provider-specific-serialization)
7. [Built-in model metadata and generation](#built-in-model-metadata-and-generation)
8. [GitHub Copilot catalog behavior and issue #6475](#github-copilot-catalog-behavior-and-issue-6475)
9. [Codex Ultra: effort versus agent mode](#codex-ultra-effort-versus-agent-mode)
10. [Current Shisa behavior and gaps](#current-shisa-behavior-and-gaps)
11. [Recommended Shisa capability model](#recommended-shisa-capability-model)
12. [Extension points available today](#extension-points-available-today)
13. [Implementation options](#implementation-options)
14. [Recommended phased plan](#recommended-phased-plan)
15. [Testing and acceptance criteria](#testing-and-acceptance-criteria)
16. [Open design questions](#open-design-questions)
17. [Upstream issue and PR tracker](#upstream-issue-and-pr-tracker)
18. [File map](#file-map)
19. [Research log and maintenance procedure](#research-log-and-maintenance-procedure)
20. [References](#references)

## Executive summary

Pi uses a fixed, client-owned reasoning ladder:

```text
off -> minimal -> low -> medium -> high -> xhigh -> max
```

Models do not define arbitrary additional Pi levels. Instead, each model can attach a `thinkingLevelMap` that:

- hides unsupported canonical levels with `null`;
- maps a canonical Pi level to a provider-specific string;
- leaves ordinary levels on the provider's default identity mapping when omitted.

There is one important asymmetry: `xhigh` and `max` are opt-in. They are hidden unless explicitly present as non-null mappings. The base levels `off` through `high` remain visible when omitted.

First-class `max` support landed upstream in commit [`fbdd4638`](https://github.com/earendil-works/pi/commit/fbdd46389c3a0c03b62f5e9eabe31a85044ef8ce) on 2026-07-09. The current Pi types, CLI, selector, session state, SDK/RPC, model registry, serializers, themes, and tests all know about `max`.

Pi does not know about an `ultra` thinking level. Adding an `ultra` key to `thinkingLevelMap` does not add a selector entry, CLI value, session value, SDK/RPC value, or provider request path. The key is outside Pi's canonical type and is never enumerated by normal thinking-level logic.

Codex Ultra is also not simply a new Responses API effort. The strongest current evidence says Codex treats Ultra as a composite client mode:

```text
wire reasoning effort = max
multi-agent behavior = proactive delegation
```

Issue [#6488](https://github.com/earendil-works/pi/issues/6488) reports that sending `ultra` directly to the Responses API is rejected and cites the relevant Codex source. That issue and PR [#6489](https://github.com/earendil-works/pi/pull/6489) were auto-closed by the contributor gate without maintainer technical review; this is not evidence that maintainers rejected the design on its merits.

The current Shisa `codex-pool` implementation conflates three things:

1. effort names advertised by the Codex client catalog;
2. effort strings accepted by the upstream Responses API;
3. composite client modes such as Ultra.

It currently emits an `ultra` key into Pi `thinkingLevelMap` and preserves `ultra` through Responses translation. The first is ineffective in Pi. The second is likely wrong for direct upstream Responses requests unless the pool deliberately intercepts and converts Ultra into `max` plus separate orchestration behavior.

The recommended direction is:

1. Correct Shisa's generated Pi maps immediately, using only Pi's canonical keys.
2. Represent wire efforts and client modes separately in Shisa's inventory.
3. Implement Ultra as a Shisa Pi extension/preset that selects `max`, enables proactive subagent policy/tooling, persists mode state, and shows its own status.
4. Prefer an async Pi extension factory for live Shisa model discovery and `pi.registerProvider()` rather than relying indefinitely on downloaded static `models.json`.
5. If proposing upstream work, propose generic agent modes/presets or better capability ingestion—not arbitrary provider strings in the canonical reasoning selector.

## Evidence and terminology

### Evidence labels

When maintaining this document, distinguish these evidence classes:

- **Confirmed in Pi source**: directly observed in this checkout.
- **Confirmed in Shisa source**: directly observed in the sibling `codex-pool` checkout.
- **Upstream report**: stated in an issue, PR, or provider announcement but not independently live-tested here.
- **Needs validation**: a design assumption or behavior that should be tested before implementation/release.

### Terminology

#### Pi canonical thinking level

One of Pi's fixed user-facing choices:

```text
off, minimal, low, medium, high, xhigh, max
```

These values are used in the TUI, CLI, session state, SDK/RPC, agent state, and model mappings.

#### Provider wire effort

The value serialized into a provider request, such as:

```json
{ "reasoning": { "effort": "max" } }
```

Wire vocabulary is provider- and API-specific. It does not have to equal the Pi canonical name.

#### Thinking budget

A token budget used by older or budget-based reasoning APIs. Pi normally maps its qualitative levels to budgets such as 1,024, 2,048, 8,192, or 16,384 tokens. These APIs may collapse `xhigh` and `max` to the same high budget unless a provider has native support.

#### Model capability

Metadata describing whether a concrete model supports reasoning and how Pi's canonical levels map to it. In Pi this is primarily:

```ts
reasoning: boolean
thinkingLevelMap?: Partial<Record<ModelThinkingLevel, string | null>>
```

#### Agent mode or preset

A client behavior composed from more than a provider parameter. It can select a model and thinking level, enable tools, inject system instructions, change orchestration policy, and persist state. Codex Ultra fits this category better than a wire effort.

#### Dynamic model catalog

A runtime model list fetched from a provider or proxy, often account-specific. A dynamic catalog can expose availability and capability metadata that is newer or more specific than Pi's generated static model files.

## Pi's current model

### Canonical types

In `packages/ai/src/types.ts`:

```ts
export type ThinkingLevel = "minimal" | "low" | "medium" | "high" | "xhigh" | "max";
export type ModelThinkingLevel = "off" | ThinkingLevel;
export type ThinkingLevelMap = Partial<Record<ModelThinkingLevel, string | null>>;
```

The AI package separates `off` from request reasoning levels because the agent normally represents `off` by omitting the reasoning option.

In `packages/agent/src/types.ts`, the agent-facing type includes `off`:

```ts
export type ThinkingLevel = "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max";
```

That agent type propagates into coding-agent CLI, settings, session state, SDK/RPC, and extension APIs.

### User-facing surfaces

The canonical set is enforced across:

- `--thinking <level>` CLI parsing;
- model patterns such as `provider/model:max`;
- the interactive thinking selector and cycle keybinding;
- default settings and model switching;
- session `thinking_level_change` entries;
- agent state;
- SDK options;
- RPC `set_thinking_level` and session state;
- `pi.getThinkingLevel()` and `pi.setThinkingLevel()`;
- `thinking_level_select` extension events;
- themes and level-specific display colors.

Adding a genuinely first-class level is therefore cross-cutting. Commit `fbdd4638` changed 61 files to add `max`, including tests and generated model metadata. PR #6489 showed the same broad shape for `ultra`.

### Default and persistence behavior

The coding agent defaults to `medium` when settings or restored session state do not provide a level. Non-reasoning models clamp to `off`.

`AgentSession.setThinkingLevel()`:

1. obtains the current model's available levels;
2. uses the requested level if directly available;
3. otherwise clamps it;
4. updates agent state;
5. appends a session entry and updates default settings if the effective level changed;
6. emits `thinking_level_select` through the extension layer.

### Model switching behavior

On a model switch, Pi re-clamps the current effective level to the new model. It does not retain a separate unmodified user-intent value.

This creates the round-trip loss described by issue #6329:

```text
wide model at xhigh -> narrow model clamps to high -> wide model remains high
```

Once `xhigh` has become `high`, Pi no longer knows that the user originally wanted the top rung. PR #6330 proposed normalized relative intent, but it was not merged.

## Exact `thinkingLevelMap` behavior

### Tristate values

For a canonical key:

| Map value | Meaning in normal Pi use |
| --- | --- |
| omitted | Use default/identity behavior for base levels; `xhigh` and `max` are hidden because they are opt-in |
| string | Expose the level and serialize the mapped string where the API adapter supports it |
| `null` | Mark the level unsupported; hide it from selection and clamp away from it |

Example:

```json
{
  "reasoning": true,
  "thinkingLevelMap": {
    "off": null,
    "minimal": "low",
    "xhigh": "xhigh",
    "max": "max"
  }
}
```

This means:

- `off` is not selectable;
- Pi's `minimal` sends provider value `low`;
- omitted `low`, `medium`, and `high` remain available with identity/default behavior;
- `xhigh` and `max` are explicitly enabled.

### Available-level algorithm

`packages/ai/src/models.ts` defines:

```text
off, minimal, low, medium, high, xhigh, max
```

`getSupportedThinkingLevels(model)` behaves as follows:

1. If `model.reasoning` is false, return only `off`.
2. For every canonical level:
   - exclude it if its map value is `null`;
   - for `xhigh` and `max`, include it only if a mapping is explicitly present;
   - for `off` through `high`, include it unless explicitly null.

Consequences:

- A bare `reasoning: true` model exposes `off` through `high`.
- A bare reasoning model does not expose `xhigh` or `max`.
- Sparse ladders and holes are supported; for example, `high` and `max` can be available while `xhigh` is null.
- Provider-native names cannot become new Pi selector levels merely by appearing as extra object keys.

### Clamping algorithm

`clampThinkingLevel(model, requested)`:

1. returns the requested level if available;
2. otherwise searches upward in the canonical ladder, starting at the requested index;
3. if no higher level is available, searches downward;
4. falls back to the first available level or `off`.

Examples:

| Requested | Available relevant levels | Effective |
| --- | --- | --- |
| `minimal` | `minimal` is null, `low` exists | `low` |
| `xhigh` | `xhigh` is null, `max` exists | `max` |
| `max` | highest available is `high` | `high` |
| `low` | only `off` and `high` exist | `high` |

The upward-first rule can increase effort. It is intentional in current source but should be considered when designing sparse maps.

### Unknown keys such as `ultra`

The model-registry schema and TypeScript type list only the seven canonical keys. An extra JSON object property may survive permissive object parsing, but normal Pi code never enumerates or requests it. Specifically, it cannot:

- appear in the built-in selector;
- pass CLI validation;
- be used as a model-pattern suffix;
- be represented in typed SDK/RPC state;
- be passed to `pi.setThinkingLevel()`;
- participate in cycling or clamping;
- reach the provider serializer through the normal agent path.

Therefore this is ineffective:

```json
{
  "thinkingLevelMap": {
    "ultra": "ultra"
  }
}
```

### `off` is special

The agent converts `off` to `reasoning: undefined` before calling `streamSimple()`. For OpenAI Responses/Codex adapters, that generally means omitting the reasoning effort field rather than sending a literal `none`.

This distinction matters for models that always reason or default to a nonzero effort when the field is omitted. Showing `off` does not guarantee that the upstream model actually disables reasoning. If omission means "provider default," a correct capability map should normally set `off: null` unless the API has a verified disable value.

Pi's current built-in OpenAI Codex GPT-5.6 metadata still exposes `off`; tests explicitly expect it. That is current behavior, not proof that omission disables reasoning. Shisa should make its own semantic choice based on the pool/upstream contract and live tests.

## End-to-end request flow

The normal coding-agent path is:

```text
CLI/settings/session/TUI/extension
    -> AgentSession thinking level
    -> Agent state
    -> Agent loop SimpleStreamOptions.reasoning
    -> model capability clamp
    -> API-specific streamSimple adapter
    -> provider-specific payload construction
    -> thinkingLevelMap wire translation
    -> before_provider_request/onPayload hook
    -> HTTP request
```

More precisely:

1. The coding agent chooses a canonical level.
2. `Agent` omits the `reasoning` option when the level is `off`.
3. Most `streamSimple()` adapters call `clampThinkingLevel()` against the concrete model.
4. The adapter derives API-specific options such as `reasoningEffort` or a token budget.
5. Payload construction applies `model.thinkingLevelMap?.[level] ?? level` where appropriate.
6. The extension `before_provider_request` hook receives the already serialized payload and may replace it.

The payload hook is useful for validation, diagnostics, or defensive normalization. It is not a good primary mechanism for defining user-visible capabilities because it runs after selection, persistence, and clamping.

## Provider-specific serialization

`thinkingLevelMap` is shared metadata, but each API adapter decides how to use it.

| API family | Current behavior |
| --- | --- |
| OpenAI Responses | Clamps the canonical level, omits effort for `off`, maps selected effort through `thinkingLevelMap`, and sends `reasoning.effort`. |
| OpenAI Codex Responses | Same general flow; supports typed wire efforts through `max`; maps `off` only in lower-level paths and normally omits reasoning when agent level is off. |
| Azure OpenAI Responses | Mirrors OpenAI Responses mapping. |
| OpenAI Chat Completions | Behavior depends on `compat.thinkingFormat`; may send `reasoning_effort`, `reasoning: { effort }`, `thinking`, `enable_thinking`, or chat-template kwargs. Most formats consult `thinkingLevelMap`. |
| Anthropic adaptive thinking | Maps canonical levels to adaptive `output_config.effort`; native `max` is available on adaptive models and native `xhigh` only on selected models. |
| Anthropic legacy thinking | Uses token budgets. `xhigh` and `max` collapse to the high budget unless custom behavior exists. |
| Google APIs | Use model-specific levels or budgets; unsupported extended values may clamp/collapse. |
| Mistral Conversations | Maps through model metadata into Mistral's supported reasoning effort set. |
| Custom `streamSimple` | The extension owns all semantics and must explicitly apply or replace Pi's canonical mapping. |

Do not assume that adding a map entry is sufficient for every API. Verify the adapter that will serialize the model.

## Built-in model metadata and generation

### Sources

Pi's built-in model files under `packages/ai/src/providers/*.models.ts` are generated. Do not edit generated model files directly. Update:

```text
packages/ai/scripts/generate-models.ts
```

and regenerate.

The generator consumes external catalogs such as `models.dev`, then applies Pi-specific compatibility and thinking metadata.

### Current OpenAI heuristics

As of this checkout, generator logic still infers capabilities partly from model IDs:

- IDs containing GPT-5.2 through GPT-5.6 opt into `xhigh`.
- GPT-5.6 on supported OpenAI-style APIs opts into `max`.
- GitHub Copilot GPT-5 models map `minimal` to `low`.
- OpenAI Codex models supporting `xhigh` also map `minimal` to `low`.
- Direct OpenAI/Azure GPT-5 Responses entries generally hide `off` unless a known model supports `none`.
- Other families have explicit model/provider rules for adaptive thinking, fixed reasoning, sparse ladders, or aliases.

This is not yet a generic ingestion of provider-advertised `reasoning_options`.

### Why the canonical ladder helps

A fixed ladder gives Pi stable semantics across:

- providers with different native vocabularies;
- settings and session persistence;
- model cycling;
- SDK/RPC clients;
- themes and selectors;
- provider API changes.

The cost is that new provider/client concepts cannot appear automatically. They must either map onto a canonical rung or become a separate mode/capability.

## GitHub Copilot catalog behavior and issue #6475

### Current behavior

Pi's Copilot model availability combines two inputs:

1. **Static metadata** generated from `models.dev` into `packages/ai/src/providers/github-copilot.models.ts`.
2. **Live account availability** fetched from Copilot's `/models` endpoint during OAuth handling.

`packages/ai/src/utils/oauth/github-copilot.ts` fetches live model IDs and filters Pi's known static models to those available to the account. The live endpoint does not currently create complete new model definitions by itself.

The practical result is an intersection:

```text
selectable models = Pi static catalog ∩ account live model IDs
```

A model present only in the live response remains invisible because Pi lacks API type, context, cost, input, compatibility, and thinking metadata for it.

### Issue #6475

Issue [#6475](https://github.com/earendil-works/pi/issues/6475), "Add GPT-5.6 (Sol/Terra/Luna) to the GitHub Copilot provider catalog," is open and was reopened after the contributor gate auto-closed it.

Relevant sequence:

1. GitHub announced GPT-5.6 Sol, Terra, and Luna for Copilot on 2026-07-09.
2. The models were not yet present in the `models.dev` GitHub Copilot provider data.
3. A contributor opened [`models.dev` issue #3177](https://github.com/anomalyco/models.dev/issues/3177) and a corresponding fix.
4. The fix was reported merged.
5. Pi now needs a model regeneration and release.

As of the checked Pi HEAD, `packages/ai/src/providers/github-copilot.models.ts` still contains no GPT-5.6 entries.

### Manual workaround caveat

A comment on #6475 supplies a `models.json` workaround. It maps:

```json
{
  "off": null,
  "minimal": "low",
  "xhigh": "xhigh"
}
```

That workaround predates or omits Pi's new GPT-5.6 `max` capability. Copying it verbatim would expose `xhigh` but not `max`. A current workaround should include `max: "max"` after verifying Copilot accepts it for the model/account.

### Dynamic discovery direction

Issue [#4599](https://github.com/earendil-works/pi/issues/4599) asked for full Copilot runtime discovery. The maintainer response was: "you can write an extension. ask pi."

Pi now explicitly supports this pattern:

- extension factories may be async;
- Pi awaits them before startup continues;
- they can fetch remote model metadata;
- `pi.registerProvider()` makes fetched models available during normal startup and `--list-models`.

This is the strongest evidence for the expected integration boundary: provider/account-specific dynamic discovery belongs in an extension unless core adopts a generic dynamic provider implementation.

## Codex Ultra: effort versus agent mode

### Reported Codex semantics

Issue #6488 cites Codex source showing two separate decisions:

- [`reasoning_effort_for_request`](https://github.com/openai/codex/blob/44918ea10c0f99151c6710411b4322c2f5c96bea/codex-rs/core/src/client.rs#L174-L178) maps Ultra to a request effort of `max`.
- [`effective_multi_agent_mode`](https://github.com/openai/codex/blob/44918ea10c0f99151c6710411b4322c2f5c96bea/codex-rs/core/src/session/multi_agents.rs#L41-L55) separately enables proactive multi-agent behavior.

Conceptually:

```text
Ultra = max wire effort + proactive delegation policy
```

The issue reports that direct `reasoning.effort = "ultra"` is rejected by the Responses API. This should be confirmed with a small live test against the exact Shisa upstream route before changing production translation, but client source already strongly supports normalization to `max`.

### Why Ultra does not fit `thinkingLevelMap`

`thinkingLevelMap` answers:

> When the user selects Pi canonical effort X, what provider value should this model receive?

Ultra answers a broader question:

> What model, effort, tools, orchestration policy, and prompt behavior should this agent session use?

Treating Ultra as an effort creates several problems:

- It implies a wire value that apparently does not exist.
- It forces all Pi APIs, settings, selectors, themes, SDK/RPC types, and providers to understand a provider-specific client mode.
- Providers without subagent semantics still have to clamp or reject it.
- A map cannot activate tools or change delegation behavior.
- It couples orchestration to model capability metadata.

### Status of upstream Ultra proposal

- Issue [#6488](https://github.com/earendil-works/pi/issues/6488) was auto-closed as `not_planned` by the new-contributor gate.
- PR [#6489](https://github.com/earendil-works/pi/pull/6489) was also closed without merge.
- Neither contains maintainer technical review.

Do not interpret these states as a settled core-team decision. They only show that no first-class Ultra implementation has been accepted.

### When first-class core Ultra might still be justified

A core level could be justified if Pi deliberately decides that:

- Ultra is a stable cross-provider user intent;
- selector/session/SDK/RPC parity is required;
- core owns the distinction between selected level and wire effort;
- extension-owned orchestration can reliably observe and implement it;
- every API family has defined clamp behavior.

That is a much larger policy decision than adding model metadata. Until then, a mode/preset is cleaner.

## Current Shisa behavior and gaps

The sibling checkout is expected at:

```text
~/github/shisa-ai/codex-pool
```

Primary local design documents:

- `docs/PI-SETUP.md`
- `docs/MODEL-REFACTOR.md`

### Current inventory

`model_inventory.go` defines:

| Model | Advertised names |
| --- | --- |
| GPT-5.6 Sol | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` |
| GPT-5.6 Terra | `low`, `medium`, `high`, `xhigh`, `max`, `ultra` |
| GPT-5.6 Luna | `low`, `medium`, `high`, `xhigh`, `max` |
| GPT-5.5/5.4/5.3 Codex Spark | through `xhigh` |

This is modeled as one `Reasoning []string` field. That field currently does not distinguish catalog/client modes from direct wire efforts.

### Current generated Pi map

`pi_models.go` loops over the inventory and adds map entries only for:

```text
xhigh, max, ultra
```

Therefore generated maps are effectively:

```json
// Sol and Terra
{
  "xhigh": "xhigh",
  "max": "max",
  "ultra": "ultra"
}
```

```json
// Luna
{
  "xhigh": "xhigh",
  "max": "max"
}
```

### What Pi actually exposes

For Sol and Terra, Pi exposes:

```text
off, minimal, low, medium, high, xhigh, max
```

It does not expose Ultra. The extra key has no normal consumer.

For Luna, Pi exposes the same seven canonical levels through `max`.

Because the base levels are omitted from the map rather than explicitly resolved:

- `off` remains visible even though the inventory does not advertise a disable/none effort;
- `minimal` remains visible and is passed as `minimal`, even though the inventory begins at `low`;
- `low`, `medium`, and `high` use identity/default mapping.

The `minimal` behavior differs from Pi's built-in OpenAI Codex/Copilot metadata, which maps `minimal` to `low`.

### Current pool translation

Shisa currently:

- recognizes suffixes including `-xhigh`, `-max`, and `-ultra`;
- preserves `xhigh`, `max`, and `ultra` in translated Responses requests;
- advertises Ultra in fallback Codex catalog reasoning levels;
- describes Ultra as maximum reasoning with automatic task delegation.

The catalog description recognizes that Ultra includes delegation, but the translation path still treats it as a wire effort. If the upstream Responses API rejects `ultra`, suffix-derived or cross-format requests can fail.

### Documentation inaccuracies to correct

The current Shisa docs state that:

- Pi explicitly maps Ultra so Pi can show and send it when supported;
- the pool preserves `reasoning.effort = ultra` through Responses translation.

The first statement is false for current Pi. The second is at least unsafe and likely incorrect for direct OpenAI Responses forwarding.

### Immediate recommended map

For a Codex model whose verified wire efforts are `low` through `max` and that cannot disable reasoning, use an explicit resolved map:

```json
{
  "off": null,
  "minimal": "low",
  "low": "low",
  "medium": "medium",
  "high": "high",
  "xhigh": "xhigh",
  "max": "max"
}
```

Identity entries for `low` through `high` are not required by Pi, but emitting a complete resolved map makes the generated contract easier to inspect and prevents omitted-key semantics from hiding capability mistakes.

For a model without `max`, either omit `max` or set it to `null`; both keep it hidden. Explicit `null` is clearer in a generated resolved inventory.

For a model without `xhigh`, set `xhigh: null` if the map is intended to be fully resolved.

The choice for `off` must be live-tested. If omission truly disables reasoning on the Shisa route, map `off` to a verified provider value or preserve off behavior. If omission means provider default reasoning, hide `off` with `null`.

## Recommended Shisa capability model

Shisa should stop using one flat string list for all reasoning-related concepts.

### Proposed conceptual shape

The exact Go/JSON schema can differ, but it should represent at least:

```ts
interface ReasoningCapabilities {
  /** Values accepted by the upstream request API. */
  wireEfforts: string[];

  /** Whether explicit disabling is supported and how. */
  off: "unsupported" | "omit" | { value: string };

  /** Provider default when effort is omitted, if known. */
  defaultEffort?: string;

  /** Client-level composite modes. */
  modes?: AgentModeCapability[];
}

interface AgentModeCapability {
  id: string;
  wireEffort: string;
  proactiveDelegation?: boolean;
  serviceTier?: string;
  modelAliases?: string[];
}
```

For Sol/Terra:

```json
{
  "wireEfforts": ["low", "medium", "high", "xhigh", "max"],
  "off": "unsupported",
  "defaultEffort": "medium",
  "modes": [
    {
      "id": "ultra",
      "wireEffort": "max",
      "proactiveDelegation": true
    }
  ]
}
```

For Luna:

```json
{
  "wireEfforts": ["low", "medium", "high", "xhigh", "max"],
  "off": "unsupported"
}
```

### Pi adapter policy

Build Pi's map from capabilities, not from arbitrary native names:

1. Start with every Pi canonical key explicitly unsupported.
2. Resolve exact identity matches.
3. Apply intentional aliases, such as Pi `minimal -> low`.
4. Expose `xhigh` and `max` only when verified.
5. Never copy client mode names into `thinkingLevelMap`.
6. Validate that every non-null mapped value is present in `wireEfforts`.
7. Record mode support separately for the extension/UI.

### Validation invariants

The Shisa loader/generator should reject or omit an invalid model entry when:

- a Pi map key is outside the canonical Pi set;
- a mapped value is not a verified wire effort;
- a mode references an unknown wire effort;
- Ultra maps to wire `ultra` instead of `max` without an explicit custom upstream contract;
- a default model has no viable canonical level;
- `reasoning: false` conflicts with non-null effort mappings.

## Extension points available today

Pi's extension system is already sufficient for a strong Shisa integration.

### Async provider discovery

An extension factory may be async. Pi waits for it before startup and before queued provider registrations are flushed.

Use this to:

1. fetch a sanitized Shisa inventory/config endpoint;
2. validate it;
3. translate capabilities to Pi canonical maps;
4. call `pi.registerProvider("codex", config)`;
5. make models available to normal startup and `--list-models`.

This avoids requiring Pi core to understand Shisa's catalog and avoids a stale downloaded model list. Static `models.json` can remain a fallback or bootstrap path.

### Ultra command/custom selector

An extension can register:

- `/ultra on|off|toggle`;
- a custom `ctx.ui.select()` or `ctx.ui.custom()` mode selector;
- a configurable shortcut;
- a status item such as `mode:ultra`;
- a CLI flag such as `--ultra`.

It cannot inject an arbitrary value into Pi's built-in thinking selector without core changes. The extension should display Ultra as a separate mode and leave the built-in thinking selector at `max`.

### Applying Ultra behavior

When Ultra is enabled:

1. Verify the current model advertises the Ultra mode.
2. Call `pi.setThinkingLevel("max")`.
3. Enable the required subagent/delegation tools with `pi.setActiveTools()`.
4. Inject explicit proactive-delegation guidance in `before_agent_start`.
5. Show mode status independently from Pi's thinking status.
6. Persist mode state with `pi.appendEntry()` and reconstruct it on `session_start`.
7. Re-evaluate compatibility in `model_select`.

The example `packages/coding-agent/examples/extensions/preset.ts` already demonstrates most of this composition: model, thinking, tools, instructions, status, command, shortcut, flag, and session persistence.

### Payload guard

`before_provider_request` runs after provider serialization and can defensively enforce:

```text
if mode == ultra and provider == shisa-codex:
    reasoning.effort = max
```

It can also reject or log any accidental outgoing `ultra` wire value.

This should be defense in depth. Mode selection and model metadata should already produce `max`.

### Model selection hook

`model_select` should define behavior when Ultra is active and the user switches models:

- compatible Ultra model: retain mode and force `max`;
- model supports `max` but not Ultra: either downgrade to plain max with a warning or disable Ultra;
- model lacks `max`: disable Ultra or clamp according to explicit policy;
- switching back: restore Ultra if mode intent was retained.

This can also solve Shisa's local version of issue #6329 by keeping an extension-owned intent separate from Pi's clamped effective level.

### Headless modes

Extension behavior must account for:

- TUI: full selector/status interaction;
- RPC: notification/dialog protocol but no custom TUI component;
- JSON/print: no interactive UI.

Commands, flags, provider registration, state, and prompt policy should still work headlessly. UI calls must be guarded by `ctx.hasUI` or `ctx.mode` as documented.

## Implementation options

### Option A: Correct static `models.json` only

**Scope**

- Remove `ultra` Pi map entries.
- Emit complete canonical maps.
- Normalize Ultra aliases/requests to `max` where appropriate.
- Correct Shisa docs and tests.

**Advantages**

- Smallest and fastest safe change.
- No Pi fork changes.
- Preserves the existing setup workflow.

**Limitations**

- No user-visible Ultra mode.
- Catalog remains snapshot-based.
- Model updates still require config regeneration/download.

**Recommendation**: do immediately as correctness work.

### Option B: Shisa Pi extension for dynamic models

**Scope**

- Async inventory fetch.
- Dynamic `pi.registerProvider()`.
- Canonical capability conversion.
- Optional refresh/re-register command.

**Advantages**

- Matches Pi maintainer guidance for dynamic discovery.
- Models are available at startup and in `--list-models`.
- Keeps Shisa-specific account and routing logic outside core.
- Can evolve faster than upstream generated catalogs.

**Limitations**

- Requires extension installation/distribution and secure token handling.
- Registration currently replaces provider models when a model list is supplied.
- A failed startup fetch needs a defined cached/fallback policy.

**Recommendation**: preferred medium-term catalog architecture.

### Option C: Shisa Ultra mode extension

**Scope**

- Separate mode state and UI.
- Max thinking level.
- Subagent tools and proactive policy.
- Persistence and model-switch handling.
- Payload normalization guard.

**Advantages**

- Models Ultra's actual composite behavior.
- Requires no Pi core type changes.
- Can be Shisa-specific and account-aware.
- Provides a clean experiment before any upstream proposal.

**Limitations**

- Ultra is not shown in Pi's built-in thinking selector.
- Exact Codex proactive-delegation semantics must be reproduced and tested.
- Requires a reliable subagent tool implementation.

**Recommendation**: preferred way to expose Ultra.

### Option D: Model aliases such as `gpt-5.6-sol-ultra`

**Scope**

- Add alias model rows or allow unknown suffix IDs.
- Pool strips the suffix and maps it to mode + wire effort.
- Extension observes model selection and activates policy.

**Advantages**

- Mode is visible in the model picker.
- Works with explicit model selection patterns.

**Limitations**

- Clutters model lists.
- Conflates model identity and mode.
- Without the extension, the alias may change wire effort but not delegation behavior.
- Pi only selects registered model IDs, so aliases need real model definitions.

**Recommendation**: optional convenience, not the primary data model.

### Option E: Add first-class `ultra` to this Pi fork

**Scope**

- Extend all core types, CLI, settings, selector, themes, session state, SDK/RPC, maps, serializers, tests, and docs.
- Map Codex Ultra to wire `max`.
- Keep delegation extension-owned or add a core mode layer.

**Advantages**

- Native selector and persistence.
- Explicit SDK/RPC state.
- Closest visual parity with Codex.

**Limitations**

- Large permanent fork delta.
- Still cannot implement delegation using a map alone.
- Provider-specific client behavior enters the global effort ladder.
- Ongoing upstream merge burden.

**Recommendation**: defer unless native selector parity is a hard requirement.

### Option F: Propose generic agent modes upstream

**Scope**

A generic mode/preset abstraction could compose:

- model constraints;
- canonical thinking preference;
- active tools;
- prompt policy;
- extension-owned state/status;
- optional mode capabilities advertised by providers.

**Advantages**

- Solves Ultra without distorting reasoning semantics.
- Generalizes to plan, review, fast, delegation, or safety modes.
- Existing preset/plan-mode examples prove the composition.

**Limitations**

- Requires design discussion and maintainer interest.
- Core may prefer extensions to remain the mode layer.

**Recommendation**: upstream proposal only after a successful Shisa extension proves requirements.

### Decision matrix

| Requirement | Static config | Dynamic provider extension | Ultra mode extension | Core Ultra level | Generic core modes |
| --- | ---: | ---: | ---: | ---: | ---: |
| Correct `xhigh`/`max` wire values | Yes | Yes | Yes | Yes | Yes |
| Live account-specific models | No | Yes | Optional | No | Optional |
| Native built-in thinking selector shows Ultra | No | No | No | Yes | Separate selector |
| Proactive subagent behavior | No | No | Yes | Still needs extension/core mode | Yes |
| Small fork maintenance cost | Yes | Yes | Yes | No | Medium/high upstream work |
| Matches current Pi maintainer direction | Yes | Yes | Yes | Unclear | Unclear |

## Recommended phased plan

### Phase 0: Correct current Shisa metadata and documentation

Goal: make generated Pi configuration truthful and prevent invalid Ultra wire forwarding.

Tasks:

1. Split the notion of wire efforts from client modes in the inventory, or add a minimal interim distinction.
2. Remove `ultra` from generated Pi `thinkingLevelMap`.
3. Generate explicit canonical maps, including `minimal -> low` for current Codex models.
4. Decide and test `off` semantics; likely hide it if omission does not disable reasoning.
5. Normalize suffix-derived Ultra to wire `max` before forwarding upstream.
6. Preserve a separate Ultra mode signal only where a client can act on it.
7. Update `docs/PI-SETUP.md` and `docs/MODEL-REFACTOR.md`.
8. Update Go tests that currently require Pi `ultra -> ultra` and Responses preservation.

Deliverable: correct static Pi config and translation behavior with no Pi source changes.

### Phase 1: Prototype the Shisa Ultra extension

Goal: reproduce the useful Ultra semantics without changing Pi's canonical ladder.

Tasks:

1. Create a small extension with `/ultra`, `--ultra`, and status display.
2. Represent mode state separately from `pi.getThinkingLevel()`.
3. Set Pi effort to `max` when active.
4. Enable a chosen subagent tool and inject proactive delegation guidance.
5. Persist and restore mode state.
6. Handle model changes explicitly.
7. Add a payload guard against outgoing `ultra`.
8. Test in TUI, print, and RPC modes.

Deliverable: a usable experimental mode and concrete evidence for or against upstreaming a mode abstraction.

### Phase 2: Dynamic Shisa provider extension

Goal: eliminate stale hand-downloaded model metadata as the primary path.

Tasks:

1. Define a sanitized model-capability endpoint that does not expose raw pool credentials unnecessarily.
2. Add typed validation and canonical map conversion.
3. Register Shisa providers in an async extension factory.
4. Define startup failure behavior: last-known cache, static fallback, or clear hard failure.
5. Add a refresh command that safely re-registers provider models.
6. Package/install the extension through the existing Shisa setup page.
7. Retain downloadable `models.json` as fallback until the extension is proven.

Deliverable: account-aware model discovery available during Pi startup and `--list-models`.

### Phase 3: Evaluate upstream proposals

After the extension has real usage data, decide whether to propose:

1. structured reasoning capability ingestion instead of model-ID heuristics;
2. a generic agent mode/preset surface;
3. a distinct stored "reasoning intent" to fix model-switch round trips;
4. a provider refresh interface exposed through coding-agent extensions;
5. first-class Ultra only if generic modes are insufficient.

Do not start with a large Ultra PR before these requirements are validated.

## Testing and acceptance criteria

### Shisa generated-config tests

For Sol/Terra:

- `thinkingLevelMap` contains only canonical Pi keys.
- `xhigh` maps to `xhigh`.
- `max` maps to `max`.
- `minimal` maps to `low`.
- `ultra` is absent.
- `off` matches the decided and live-tested contract.

For Luna:

- same through `max`;
- no Ultra mode capability.

For older models:

- no accidental `max` exposure;
- existing `xhigh` support remains intact.

### Wire translation tests

- Pi `max` produces `reasoning.effort = max`.
- Pi `xhigh` produces `reasoning.effort = xhigh`.
- Pi `minimal` produces the intended accepted wire value.
- Ultra aliases/modes never send `reasoning.effort = ultra` upstream unless a custom endpoint explicitly documents support.
- Ultra normalizes to `max` while retaining mode metadata separately.
- `off` either omits or sends a verified disable value according to contract.

### Pi compatibility tests

Use a payload-capture test analogous to `packages/ai/test/max-thinking.test.ts`:

- load the generated Shisa model definition;
- call the Codex `streamSimple` adapter;
- capture the payload with `onPayload`;
- assert the exact reasoning body.

Also assert `getSupportedThinkingLevels()` for every generated model fixture.

### Ultra extension tests

- Enabling Ultra sets effective Pi thinking to `max`.
- It activates the required tool set.
- It injects policy only while enabled.
- Status accurately distinguishes `max` from `mode:ultra`.
- Session reload restores mode.
- Switching to an incompatible model follows the chosen downgrade policy.
- Switching back restores mode intent if policy says it should.
- Print/JSON modes do not attempt interactive UI.
- RPC receives consistent state/notifications.
- Payload guard rewrites or rejects accidental Ultra wire values.

### Live smoke tests

Before production rollout:

1. Fetch the live Codex catalog with the installed client version.
2. Record Sol/Terra/Luna advertised capabilities.
3. Send tiny requests at `low`, `xhigh`, and `max` through the pool.
4. Attempt direct `ultra` once in a controlled test and record the exact response.
5. Test Ultra mode through Pi and verify the wire payload is `max`.
6. Verify at least one proactive subagent delegation task.
7. Confirm model/account entitlement filtering.

### Acceptance policy

A change is complete only when:

- generated metadata matches Pi's canonical semantics;
- no unsupported value is sent upstream;
- docs distinguish effort from mode;
- focused tests pass;
- a real Shisa route smoke test passes for each changed wire effort;
- fallback behavior is documented.

## Open design questions

Track decisions here rather than rediscovering them.

| Question | Current view | Evidence needed / owner |
| --- | --- | --- |
| Does omission of Codex reasoning effort actually disable reasoning? | Probably not; hide Pi `off` unless verified. | Capture upstream behavior/token usage for omitted versus explicit efforts. |
| Is `ultra` ever accepted by the Shisa upstream Responses endpoint? | Reported rejected by OpenAI; current pool preservation is suspect. | Controlled live request and exact error. |
| Does the live catalog label Ultra as an effort even though it is a client mode? | Yes in current Shisa observation. Catalog vocabulary should not be treated as direct API schema. | Preserve raw catalog fixture and compare Codex source behavior. |
| What exactly counts as proactive delegation? | Needs a documented policy and tool contract. | Compare Codex behavior and design Shisa subagent tool prompts. |
| Should Ultra persist when switching to an incompatible model? | Prefer retaining mode intent with visible temporary downgrade, but avoid hidden behavior. | UX prototype and user feedback. |
| Should `minimal` alias to `low` or be hidden? | Align with Pi built-in Codex/Copilot: map to `low`. | Live request verification. |
| Should Shisa emit complete maps or sparse maps? | Complete resolved maps improve auditability. | Validate against current Pi schema and future compatibility. |
| How should dynamic provider fetch failures behave? | Last-known validated cache plus explicit warning is likely best. | Security/reliability design. |
| Where should the Shisa extension obtain credentials? | Avoid embedding download tokens or pool API keys in source/config logs. | Define install and secret-storage flow. |
| Should normalized `[0,1]` effort intent be revived upstream? | Useful independently of Ultra. | Re-evaluate #6329/#6330 against current max ladder. |
| Is a generic mode API needed in Pi core? | Existing extension APIs may be sufficient; prove gaps first. | Extension prototype findings. |

## Upstream issue and PR tracker

Status checked 2026-07-11. `not_planned` on new-contributor issues may reflect the automatic contributor gate rather than a technical maintainer decision; read comments before drawing conclusions.

| Link | State | Significance | Follow-up |
| --- | --- | --- | --- |
| [#3016: Reasoning capabilities are not represented explicitly enough and the current UX is misleading](https://github.com/earendil-works/pi/issues/3016) | Closed/completed | Established the model-capability problem. | Historical context. |
| [#3208: Custom Thinking Levels per Model](https://github.com/earendil-works/pi/issues/3208) | Closed/completed | Led to current model-specific `thinkingLevelMap` behavior. | Treat current map as canonical design. |
| [#3299: Add `max` thinking level](https://github.com/earendil-works/pi/issues/3299) | Closed/completed | Now implemented by `fbdd4638`. | No action. |
| [#4075: `reasoningEffortMap` ignored](https://github.com/earendil-works/pi/issues/4075) | Closed/completed | Historical mapping bug; old `compat.reasoningEffortMap` migrated to model-level `thinkingLevelMap`. | Avoid old config field. |
| [#4599: GitHub Copilot dynamic model discovery](https://github.com/earendil-works/pi/issues/4599) | Closed/completed | Maintainer explicitly recommended an extension. | Use async Shisa extension discovery. |
| [#5933: Per-model default thinking level](https://github.com/earendil-works/pi/issues/5933) | Closed/not planned | Related to model-specific default intent, distinct from supported levels. | Revisit only with concrete UX need. |
| [#6097: Add support for `max`](https://github.com/earendil-works/pi/issues/6097) | Open | Mostly stale after `fbdd4638`; contains useful Ultra discussion. | Watch for closure/new mode discussion. |
| [#6329: Thinking level lost across models with different tier counts](https://github.com/earendil-works/pi/issues/6329) | Closed/not planned | Documents loss of relative user intent. | Shisa extension can retain its own mode intent. |
| [#6330: Preserve thinking level across different tier counts](https://github.com/earendil-works/pi/pull/6330) | Closed/unmerged | Proposed normalized `[0,1]` mapping. | Potential basis for a future focused proposal. |
| [#6371: Sonnet/Fable thinking maps missing](https://github.com/earendil-works/pi/issues/6371) | Closed/not planned | Shows recurring metadata lag. | Superseded partly by #6490. |
| [#6475: Add GPT-5.6 to GitHub Copilot](https://github.com/earendil-works/pi/issues/6475) | Open/reopened | Static catalog waiting on models.dev regeneration/release. | Watch next generator/release; verify `max` metadata. |
| [#6488: First-class Ultra reasoning mode](https://github.com/earendil-works/pi/issues/6488) | Closed/not planned, auto-closed | Correctly identifies Ultra as max plus multi-agent mode. No maintainer review. | Use as design/source reference, not policy verdict. |
| [#6489: Add Ultra thinking level](https://github.com/earendil-works/pi/pull/6489) | Closed/unmerged, auto-closed | Demonstrates cross-cutting implementation cost. | Do not copy without deciding mode versus level. |
| [#6490: Add `xhigh` and `max` to Fable 5 providers](https://github.com/earendil-works/pi/pull/6490) | Merged | Recent example of metadata-only capability correction. | Use as pattern for generator metadata fixes. |
| [`models.dev` #3177](https://github.com/anomalyco/models.dev/issues/3177) | Reported fixed/merged | Supplies GPT-5.6 Copilot source data needed by Pi generation. | Confirm generated Pi diff on next update. |

### Adding tracker entries

For every new issue or PR, record:

```text
- link and exact title
- open/closed/merged status
- whether closure was automatic
- affected layer: core type, metadata, serializer, catalog, UX, mode, or extension
- concrete impact on Shisa
- next check or decision
```

Suggested scratch table:

| Date | Link | Layer | New evidence | Shisa impact | Next action |
| --- | --- | --- | --- | --- | --- |
| YYYY-MM-DD | URL | metadata/mode/etc. | ... | ... | ... |

## File map

### Pi AI core

| File | Purpose |
| --- | --- |
| `packages/ai/src/types.ts` | Canonical AI thinking types, `ThinkingLevelMap`, model interface, API option types. |
| `packages/ai/src/models.ts` | Supported-level enumeration and clamp algorithm; provider/model runtime collection. |
| `packages/ai/src/api/simple-options.ts` | Shared token-budget behavior; collapses `xhigh`/`max` to high for budget-based paths. |
| `packages/ai/src/api/openai-responses.ts` | OpenAI Responses effort serialization. |
| `packages/ai/src/api/openai-codex-responses.ts` | Codex Responses effort serialization. |
| `packages/ai/src/api/openai-completions.ts` | Multiple OpenAI-compatible thinking formats and map application. |
| `packages/ai/src/api/anthropic-messages.ts` | Adaptive effort and legacy token-budget behavior. |
| `packages/ai/scripts/generate-models.ts` | Built-in catalog generation and model-ID/provider capability rules. |
| `packages/ai/src/providers/github-copilot.models.ts` | Generated static Copilot metadata. |
| `packages/ai/src/utils/oauth/github-copilot.ts` | OAuth/JWT exchange and live model-ID filtering. |
| `packages/ai/test/max-thinking.test.ts` | Focused `max`, sparse-map, clamp, and Codex payload tests. |

### Pi agent and coding agent

| File | Purpose |
| --- | --- |
| `packages/agent/src/types.ts` | Agent-facing thinking type including `off`. |
| `packages/agent/src/agent.ts` | Converts `off` to omitted reasoning and sends active level into the loop. |
| `packages/coding-agent/src/cli/args.ts` | CLI canonical-level validation. |
| `packages/coding-agent/src/core/model-registry.ts` | `models.json` schema and runtime model construction. |
| `packages/coding-agent/src/core/agent-session.ts` | Selection, persistence, cycling, clamping, and model-switch behavior. |
| `packages/coding-agent/src/core/extensions/types.ts` | Extension events/API for model and thinking state plus provider registration. |
| `packages/coding-agent/docs/models.md` | Current `models.json` and map documentation. |
| `packages/coding-agent/docs/extensions.md` | Async factories, dynamic provider registration, mode/persistence/UI hooks. |
| `packages/coding-agent/docs/custom-provider.md` | Provider and custom-stream reference. |
| `packages/coding-agent/examples/extensions/preset.ts` | Closest existing composition pattern for Ultra. |
| `packages/coding-agent/examples/extensions/subagent/` | Starting point for delegation tooling. |
| `packages/coding-agent/examples/extensions/provider-payload.ts` | Payload inspection/rewrite pattern. |
| `packages/coding-agent/examples/extensions/model-status.ts` | Model-event/status pattern. |

### Shisa `codex-pool`

| File | Purpose / current concern |
| --- | --- |
| `model_inventory.go` | Current flat reasoning-name list; should split wire efforts and modes. |
| `pi_models.go` | Generates Pi models and currently copies `ultra` into `thinkingLevelMap`. |
| `pi_models_test.go` | Currently asserts ineffective Ultra map entries; needs revised expectations. |
| `format_translate_responses.go` | Currently accepts/preserves `ultra` as a Responses effort; likely needs normalization. |
| `main.go` | Parses model suffix controls including `-ultra`. |
| `format_translate.go` | Fallback catalog descriptions, including delegation description for Ultra. |
| `main_test.go` | Current suffix and preserved-effort tests. |
| `docs/PI-SETUP.md` | Current Pi setup claims that overstate Ultra support. |
| `docs/MODEL-REFACTOR.md` | Inventory refactor target; should incorporate capability separation. |

## Research log and maintenance procedure

### 2026-07-11 findings

- Confirmed current Pi canonical ladder ends at `max`.
- Confirmed `max` landed in `fbdd4638` and is present in current source/tests.
- Confirmed `xhigh` and `max` are opt-in map levels while base levels are opt-out.
- Confirmed clamp searches upward before downward and model switching stores only effective clamped level.
- Confirmed current generator uses model-ID/provider heuristics rather than generic live `reasoning_options` ingestion.
- Confirmed Copilot uses static metadata filtered by live account model IDs.
- Confirmed #6475 is open/reopened and the needed models.dev data was reported merged.
- Confirmed Pi extension docs recommend async factories for dynamic model discovery.
- Confirmed Ultra issue/PR were auto-closed without maintainer technical review.
- Confirmed Shisa emits an ineffective `ultra` Pi map key and preserves Ultra as a Responses wire effort.
- Identified recommended split between wire efforts and agent modes.

### Procedure for future updates

1. Record the date and Pi/Shisa commit hashes at the top.
2. Re-check issue states and new comments with `gh issue view` / `gh pr view`.
3. Inspect changes to the canonical types, `getSupportedThinkingLevels`, `clampThinkingLevel`, serializers, and generator.
4. Re-run focused source searches for `thinkingLevelMap`, `ThinkingLevel`, `reasoningEffort`, and `ultra`.
5. Compare Shisa inventory and translation code.
6. Update the issue tracker before changing conclusions.
7. Separate confirmed source behavior from reports and proposed policy.
8. Add test evidence and live smoke results, including exact provider errors where safe.
9. Keep this document focused on architecture and planning; put secrets and raw authenticated catalog responses elsewhere.

## References

### Upstream implementation

- Pi repository: <https://github.com/earendil-works/pi>
- Max implementation commit: <https://github.com/earendil-works/pi/commit/fbdd46389c3a0c03b62f5e9eabe31a85044ef8ce>
- Current custom model documentation: [`packages/coding-agent/docs/models.md`](../../packages/coding-agent/docs/models.md)
- Current extension documentation: [`packages/coding-agent/docs/extensions.md`](../../packages/coding-agent/docs/extensions.md)
- Current custom provider documentation: [`packages/coding-agent/docs/custom-provider.md`](../../packages/coding-agent/docs/custom-provider.md)

### Provider/catalog sources

- GitHub announcement: <https://github.blog/changelog/2026-07-09-openais-gpt-5-6-sol-terra-and-luna-are-now-available-in-github-copilot/>
- `models.dev` Copilot tracking issue: <https://github.com/anomalyco/models.dev/issues/3177>
- Codex Ultra request-effort source: <https://github.com/openai/codex/blob/44918ea10c0f99151c6710411b4322c2f5c96bea/codex-rs/core/src/client.rs#L174-L178>
- Codex multi-agent-mode source: <https://github.com/openai/codex/blob/44918ea10c0f99151c6710411b4322c2f5c96bea/codex-rs/core/src/session/multi_agents.rs#L41-L55>

### Shisa design context

- `~/github/shisa-ai/codex-pool/docs/PI-SETUP.md`
- `~/github/shisa-ai/codex-pool/docs/MODEL-REFACTOR.md`
- Shisa commits `3ae8dc1`, `6189ebc`, and `83bb8ba` for GPT-5.6 effort/catalog work.
