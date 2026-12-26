# Error Catalog — semcod/wupbro

Consumer error catalog required by `wellmanifest/logs` for `semcod/wupbro`.

## HTTP Error Surface (`wupbro/routers/`)

| Status | Source | Summary |
| --- | --- | --- |
| `404` | `wupbro/routers/notifications.py` | `Subscription not found` when querying or modifying an unknown notification subscription. |
| `503` | `wupbro/routers/drivers.py` | `wup package not available` or `browserless unreachable` when an optional driver backend cannot be reached. |
| Upstream status | `wupbro/routers/drivers.py` | Proxied `HTTPException(resp.status_code, detail=resp.text)` returned by the browserless backend. |

## Runbook Registration Rule

Whenever `semcod/wupbro` introduces a custom structured error code `{CODE}`, register it in this catalog with a matching `errors/{CODE}.md` runbook.
