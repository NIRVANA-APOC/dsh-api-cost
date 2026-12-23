# Migrating from 1.x

Every breaking change between the 1.x line and the current 2.5 line, grouped by
release boundary, so an upgrade is a checklist instead of guesswork. The gate's
current contract is in [off-peak-gate.md](./off-peak-gate.md) (with the 2.1.0 and
2.2.0 contracts kept as appendices); the current keys are in
[configuration.md](./configuration.md).

## 1.x → 2.0

2.0 is a deliberate breaking release: no legacy routes, parameters, configuration
keys or data shapes are kept.

| 1.x | 2.0 |
| --- | --- |
| `GET /dsh-api-cost/api`, `/api/session`, `/api/status`, `/api/reconcile` | `GET /dsh-api-cost/v2/view`, `/v2/pricing`, `/v2/gate` |
| `tree=0`, `scope=corpus`, `force` on every route | `scope=self\|tree\|team`, `force=1` on `/view` |
| `routePrefix` configuration | fixed `/dsh-api-cost/v2` |
| Plugin-side log replay, LRU ledgers, recount button | Host projection, durable checkpoint, Refresh |
| Plain-number money | Exact decimal strings folded from BigInt nano-units |
| `index.mjs`, `client.js`, `lib/pricing.mjs` | `src/**/*.ts(x)` compiled to `dist/` |

## 2.1 → 2.2

Upgrading from **2.1 to 2.2** breaks exactly two things, both on the gate:
`GET /dsh-api-cost/v2/gate` requires `?session=<id>`, and
`POST /dsh-api-cost/v2/gate` takes `{"session":"<id>","enabled":boolean}` instead
of `{"enabled":boolean}`. The version-1 gate file is ignored (a process-global flag
cannot be attributed to a session), so every session starts from `gate.enabled`
until it is switched again.

## 2.2 → 2.3

Upgrading from **2.2 to 2.3** changes the gate's scope and its view fields; the
route shapes stay the same. One switch now governs the session *and its delegated
child sessions*, while unrelated conversations remain independent. `GateView` moves
to schemaVersion 4: it adds `source` (`self` / `inherited` / `default`) and
`inheritedFrom`, makes `holding` / `since` / `releaseAt` / `heldTotal` /
`delayedMs` **subtree aggregates** and adds `ownHolding` for this session's own
share, and `otherHolding` now means parked requests outside this subtree. The state
file is still version 2 and holds only manual per-session choices; parent links are
reconstructed from live sessions.

## 2.3 → 2.4

2.4 is the DeepSeek Harness **0.3.0** release. No route, `GateView`, state-file or
configuration key changes: the pill, the panel, `/cost`, `session_cost` and the
three `GET` routes behave exactly as they did on 2.3.

| 2.3 | 2.4 |
| --- | --- |
| Peer range `@deepseek-ai/dsh >=0.2.0-rc.2 <0.3.0-0` | `engines.dsh: "^0.3.0-alpha.1"` — DSH 0.2.x no longer loads the plugin |
| `@deepseek-ai/dsh-*` dev dependencies at `0.2.0-rc.2` | `0.3.0-alpha.1`, Cordis `4.2.0-alpha.4`, `@types/react` 19.3 |
| `@deepseek-ai/dsh-experimental-agent-team` | `@deepseek-ai/dsh-agent-team` (the Agent Teams service moved out of experimental) |
| `sessionProjections.register()` returned a disposer | It returns `Promise<ProjectionHandle>`, so the host `apply()` is asynchronous and awaits registration |
| `sessionProjectionCache` named as a required capability | `sessionData` — the 0.3.0 projection registry folds through it and does not activate without a provider |

What this means at runtime on 0.3.0:

- A projection unit the Harness **stopped** (its `apply` threw) keeps serving the
  prefix it accepted. This plugin refuses that prefix with `503
  PROJECTION_STOPPED` rather than reporting a frozen total as current spend.
- Team scope is unchanged in behaviour: the 0.3.0 `agentTeam` projection carries
  the saved selection and task board, so a Team is still verified from the live
  subagent root plus its catalogued children. Historical 0.2.0 roster records
  remain readable if a session still carries one.
- Client plugins run on React 19 in 0.3.0; the shipped `dist/client.js` is built
  against the 19.3 types and still requires only `react`, `react-dom` and
  `react-dom/client` from the browser module table.

## 2.4 → 2.5

2.5 is the DeepSeek Harness **0.4.0** release. No route, `GateView`, state-file or
configuration key changes: the pill, the panel, `/cost`, `session_cost` and the
three `GET` routes behave exactly as they did on 2.4. The projection and
session-query contracts the plugin relies on are unchanged in 0.4.0.

| 2.4 | 2.5 |
| --- | --- |
| `engines.dsh: "^0.3.0-alpha.1"` | `engines.dsh: "^0.4.0-alpha.1"` — DSH 0.3.x no longer loads the plugin |
| `@deepseek-ai/dsh-*` dev dependencies at `0.3.0-alpha.1` | `0.4.0-alpha.1`, Cordis `4.2.2-alpha.3`, `@types/react` 19.3 |
| `@deepseek-ai/cordis` peer range `^4.2.0-alpha.4 \|\| ^4.2.0` | `^4.2.2-alpha.3 \|\| ^4.2.0` |
| Client selector hook types imported from `@deepseek-ai/dsh-client-store` | Imported from `@deepseek-ai/dsh-client-ui-slots/client`; `dsh-client-store` is no longer a direct dev dependency |

What this means at runtime on 0.4.0:

- Projection registration still returns `Promise<ProjectionHandle>`, and the
  stopped-projection refusal (`503 PROJECTION_STOPPED`) keeps the same meaning.
- The `session/created` listener and the prepended `llm/stream` waterfall still
  govern the per-tree off-peak gate; the 0.4.0 `ctx.on` options object uses
  `{ prepend: true }`, which the plugin already passed.
- Client plugins still run on React 19 in 0.4.0; `dist/client.js` keeps the same
  browser module table (`react`, `react-dom`, `react-dom/client`).

## See also

- [off-peak-gate.md](./off-peak-gate.md) — the current gate contract, plus the
  historical v2.1.0 and v2.2.0 contracts in its appendices.
- [verification-gate.md](./verification-gate.md) — the claim matrices for the
  per-session and per-tree revisions.
- [configuration.md](./configuration.md) — the current `gate.*` keys.
- [http-api.md](./http-api.md) — the current route shapes and error taxonomy.
- [dsh-api-cost README](../README.md) — install and usage.
