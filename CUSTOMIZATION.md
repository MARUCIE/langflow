# Fork Customization Map — Process Visualization (过程可视化)

> This is a **maintained fork** of [`langflow-ai/langflow`](https://github.com/langflow-ai/langflow),
> customized as the process-visualization layer of an agent platform.
> This file is the canonical map of *what we change*, *where*, and *how we stay
> mergeable with upstream*. Read it before touching any code.

## 1. Fork topology

```
origin    = https://github.com/MARUCIE/langflow.git   (our fork — push here)
upstream  = https://github.com/langflow-ai/langflow.git (read-only — sync from here)
branch    = fleet/process-viz                          (our customization branch)
```

Sync upstream without losing our work:

```bash
git fetch upstream
git checkout fleet/process-viz
git merge upstream/main        # conflicts confined to customization/ if discipline holds
# or, for a clean linear history:
git rebase upstream/main
```

## 2. The golden rule of this fork

**All customization lives under `src/frontend/src/customization/`. Never edit core files.**

Langflow ships an open-core *indirection layer*: core components import their
behaviour from `@/customization/...`, and each `custom-*` file delegates to the
core implementation by default. DataStax uses this seam to swap in their cloud
build without forking core; we inherit the same seam for free.

Concrete proof (real import in core, not a guess):

```tsx
// src/frontend/src/CustomNodes/GenericNode/index.tsx
import { CustomNodeStatus } from "@/customization/components/custom-NodeStatus";
```

```tsx
// src/frontend/src/customization/components/custom-NodeStatus.tsx
import NodeStatus from "@/CustomNodes/GenericNode/components/NodeStatus";
// default: just re-exports core NodeStatus. Override HERE to change the visual.
```

So: to change how a node *looks* while executing, edit `custom-NodeStatus.tsx`.
To change how execution events are *consumed*, edit `custom-buildUtils.ts` /
`custom-poll-build-events.ts`. Core `CustomNodes/` and `utils/buildUtils.ts`
stay untouched → `git merge upstream/main` stays clean for years.

## 3. The process-visualization data path (grounded in real code)

This is the exact chain that turns a running flow into live node-by-node visuals
on the canvas. Each row is a real file in this repo.

| # | Stage | File | Role |
|---|-------|------|------|
| 1 | Trigger build | `customization/utils/custom-buildUtils.ts` → `customBuildUrl` | `POST /build/{flowId}/flow` → returns `jobId` |
| 2 | Open event stream | `customization/utils/custom-buildUtils.ts` → `customEventsUrl` | `GET /build/{jobId}/events` — **SSE stream, one event per vertex as it executes** |
| 3 | Consume events | `customization/utils/custom-poll-build-events.ts` + `utils/buildUtils.ts` | Read the stream, dispatch each vertex result |
| 4 | Hold runtime state | `stores/flowStore.ts` → `flowBuildStatus[nodeId].status` | zustand store, keyed by node id |
| 5 | Read per-node status | `CustomNodes/GenericNode/hooks/use-get-build-status.ts` | `TO_BUILD / BUILDING / BUILT / ERROR` (see `constants/enums`) |
| 6 | Render the visual | `customization/components/custom-NodeStatus.tsx` → `components/NodeStatus` | Border colour, spinner, duration, error badge on the node |
| 7 | Canvas primitive | `@xyflow/react` (v12) — `useUpdateNodeInternals` etc. | The flow canvas itself (xyflow / React Flow) |

> **Key finding:** Langflow *already* visualizes runtime execution — step 4–6 are
> a working live trace. Our fork does not build process-visualization from
> scratch; it **extends** this layer (richer per-node telemetry, timeline view,
> embedding into the host platform, custom event shapes from our own agents).

### Canvas dependency note
`package.json` declares **both** `@xyflow/react@^12` (new) and `reactflow@^11`
(legacy) — upstream is mid-migration. New canvas code must use `@xyflow/react`.
If we ever extract the canvas standalone (see §5), this is the package to keep.

## 4. Where our customizations go (the injection points)

| We want to… | Edit | Do NOT touch |
|-------------|------|--------------|
| Change node execution visuals (colors, timeline, telemetry overlay) | `customization/components/custom-NodeStatus.tsx` | `CustomNodes/GenericNode/components/NodeStatus/*` |
| Add custom execution-event types from our agents | `customization/utils/custom-poll-build-events.ts`, `custom-buildUtils.ts` | `utils/buildUtils.ts` |
| Re-skin the whole app / shell | `customization/custom-App.tsx`, `custom-wrapper.tsx`, `components/custom-header.tsx` | `pages/`, `App.tsx` |
| Flip features on/off | `customization/feature-flags.ts`, `config-constants.ts` | scattered core flags |
| Point at our own backend / auth | `customization/utils/urls.ts`, `get-fetch-credentials.ts`, `custom-get-access-token.ts` | core API client |

## 5. Open architecture question (for the platform owner, not a blocker)

The fork is set up to support either path; we are on the first by default:

- **(A) Fork-and-extend the full Langflow** — what this branch does now. Get the
  whole authoring + execution + visualization product, customize via `customization/`.
  Cost: carry a 149k-star, ~300MB repo and merge upstream periodically.
- **(B) Extract only the canvas** — lift `@xyflow/react` + the
  `flowBuildStatus → NodeStatus` rendering into a thin standalone package embedded
  in the host platform. Cost: lose the authoring UI + component library; gain a
  tiny, fully-owned dependency.

Path (A) is the right default for *visual authoring + runtime trace in one place*.
Path (B) wins only if the platform needs *just* a runtime-trace widget and never
the builder. Decide when the platform integration shape is concrete.

---
Maurice | maurice_wen@proton.me
