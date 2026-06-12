# ZKGM Surface and Deltas

This page covers the public query surface, the event surface, and the points
where the gno-ibc [ZKGM](ZKGM-v1) implementation diverges from the upstream Union design.

## Query Surface

The proxy exposes a limited public query surface:

| Function | Behavior |
|----------|----------|
| `GetConfig()` | Returns `Config{ImplPath, AllowedImpls, Paused}`. |
| `Render(path)` | Returns `zkgm: impl not set` when no implementation is installed; otherwise delegates to `impl.Render(ProxyPkgPath(), path)`. |

The v0 implementation renders `zkgm v1` for an empty path. Any non-empty path
returns `zkgm/v1: render path not found: <path>`.

There are no public proxy query helpers for [channel](IBC-v1-Core-Connection-and-Channel-Lifecycle) balances, [receivers](ZKGM-v1-Receiver-Registry), or
token buckets. Ledger getters exist for implementation use and may not be a
complete [relayer](Glossary#relayer) or indexer surface.

## Event Surface

ZKGM [packet](IBC-v1-Core-Packet-Lifecycle) activity is observed through IBC core events such as `PacketSend`,
`BatchSend`, `PacketRecv`, `WriteAck`, `PacketAck`, and `PacketTimeout`.
Reserved ZKGM-specific forward-child event constants exist in the stateless
ZKGM package, but the current implementation does not emit them.

See [Event Catalog](Events) for the complete event list and attributes.

## Differences from Union

The current implementation has these intentional boundaries:

| Area | Current behavior |
|------|------------------|
| Proxy model | Hot-swappable proxy plus implementation split. |
| Channel version | The required version is `ucs03-zkgm-0`. |
| Native sends | Native attached coins require a direct user call. |
| [Token order](ZKGM-v1-Token-Order) shape | `TokenOrderV2` is active. `TokenOrderV1` remains for legacy decoding and fixtures. |
| `SOLVE` | Defined but not implemented. |
| Batch children | Only `OP_CALL` and `OP_TOKEN_ORDER` are accepted. |
| Forward children | `OP_CALL`, `OP_TOKEN_ORDER`, and `OP_BATCH` are accepted. Direct `OP_FORWARD` is rejected. |
| Forward send | Child packets are sent through one-packet `BatchSend`. |
| [Rate limiting](ZKGM-v1-Rate-Limiting-and-Admin) | Applied inside `TokenOrderV2` verification only. |
| Events | ZKGM-specific forward events are reserved but not emitted. |
| Channel close | The app exposes close callbacks, but IBC core channel close entry points currently panic. |

Out-of-scope behavior includes ordered channel semantics, multi-payload async
acks, deferred multi-hop parent ack propagation beyond the current in-flight
record and `WriteForwardAck` path, and a channel registry for receiver
discovery beyond pkgpath registration.
