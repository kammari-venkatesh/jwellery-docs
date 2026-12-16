# Pay-later orders — implementation tracker

Status as of 2026-12-16. Production flags: `PAY_LATER_ORDERS_ENABLED=false`,
`ONLINE_PAYMENTS_ENABLED=false`. Nothing deployed or pushed.

## Branches and commits

| Repo | Branch | Commit | Summary |
|------|--------|--------|---------|
| backend | `feat/pay-later-orders` | `1690a7d` | Fail-closed pay-later placement, order numbers, commit/restore inventory |
| backend | `feat/pay-later-orders` | `ecacf03` | fix: partial (not sparse) `orderNumber` index so commerce storage passes readiness |
| backend | `feat/pay-later-orders` | `798b932` | fix: customer cancellation body optional (sandbox contract); pay-later still needs a reason |
| backend | `feat/pay-later-orders` | `32b2670` | test: live replica-set pay-later suite (9 tests) |
| backend | `feat/pay-later-orders` | `6d4dfd7` | test: isolated loopback `_test` seed for the browser journey |
| frontend | `feat/pay-later-orders` | `804e1a5` | Pay-later checkout, confirmation, admin fulfilment |
| frontend | `feat/pay-later-orders` | `ac86b7a` | fix: My Orders labels for `awaiting_payment` / `expired` |
| frontend | `feat/pay-later-orders` | `d5a148a` | test(e2e): real pay-later checkout + admin fulfilment journey |
| parent docs | `feature/pay-later-orders` | `ad17904` + this update | Architecture, lifecycle, release plan, test results |

## Verification status

| Item | Status | Evidence |
|------|--------|----------|
| Flags fail closed (unit) | DONE | `payLaterOrders.test.js`, `env.test.js` — 241/241 unit pass |
| Live Mongo place → persist | DONE | `payLaterOrders.live.test.js` — document read back from `commerceorders` |
| Admin retrieval | DONE | detail, list by orderNumber / q / id / filters, stats, notes (live + browser) |
| Inventory commit on place | DONE | available decremented, reserved 0 (live + browser DB read-back) |
| Inventory restore on cancel | DONE | customer and admin cancel restore exactly once; blocked after ship |
| Fulfilment prepare → pack → ship → deliver | DONE | live suite; browser "Mark processing" |
| Oversell / concurrency / idempotency | DONE | `[201, 409]` on last unit; 5 concurrent distinct order numbers |
| Index migration path | DONE | `prepare-storage.mjs --apply` from a pre-feature DB verifies storage |
| Playwright pay-later journey | DONE (local) | `E2E_PAY_LATER=1`, desktop-1440, isolated servers + fixture DB |
| No regressions in existing live suites | DONE | Remaining failures reproduce identically on pre-feature `7ea4edd` |
| Staging with real catalogue stock | TODO | Per `ORDER_PRODUCTION_RELEASE_PLAN.md` |
| Production index migration | TODO | `prepare-storage.mjs --plan/--apply` on the target DB before enabling |
| Flag-aware admin "Commercial operations are disabled" notice | DONE | `GET /admin/orders/stats` now returns `capabilities {payLaterOrders, onlinePayments}`; `OperationsNotice` renders from it (disabled copy only when both off; neutral "status unavailable" if unreadable). Unit-tested; live stats assertion added (not re-run against Mongo) |
| Production enable | NOT STARTED | Requires staging sign-off |

Details and raw outputs: [ORDER_TEST_RESULTS.md](./ORDER_TEST_RESULTS.md).
