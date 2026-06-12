# IBC v1 Core Spec

This document describes the current IBC v1 core [realm](Glossary#realm) implementation under
[gno.land/r/core/ibc/v1/core](https://github.com/onbloc/gno-ibc/tree/main/gno.land/r/core/ibc/v1/core). The realm
is published under the module path `gno.land/r/onbloc/unionibc/v1/core`, while
its filesystem location uses `gno.land/r/core/...`.

## Scope

The core realm owns the IBC state machine for:

- light-client registration and client lifecycle
- [connection](IBC-v1-Core-Connection-and-Channel-Lifecycle) and [channel](IBC-v1-Core-Connection-and-Channel-Lifecycle) handshakes
- [packet commitments](IBC-v1-Core-Store-and-Paths), receipts, [acknowledgements](IBC-v1-Core-Packet-Lifecycle), and [timeouts](IBC-v1-Core-Packet-Lifecycle)
- application registration and callback dispatch
- events emitted for [relayers](Glossary#relayer) and indexers

The implementation is a Gno realm. Entry points that mutate core state take
`cur realm` and are invoked from other realms with `cross(cur)`.

## Registered Interfaces

[Light clients](Light-Clients) are registered by [client type](Glossary#client-type) through `RegisterClient` or the
[deployer](Glossary#deployer)-only `RegisterClientForType`. Ordinary registration is constrained to
the owning light-client realm for known production client types, or to a client
type scoped under the caller realm's package path for custom types. Core stores
the [adapter](Light-Clients) instance and delegates create, update, status, membership, and
non-membership verification to it.

Applications self-register at the caller realm package path through
`RegisterApp`. The deployer-only `RegisterAppForPort` path registers an
explicit [port](IBC-v1-Core-App-Interface) id for loader-style deployments. Channel and [packet](IBC-v1-Core-Packet-Lifecycle) entry points
use the previous realm package path as the application identity, so app realms
must call core entry points directly rather than through unregistered helper
realms.

The core-facing light-client interface contains create, update, membership
verification, non-membership verification, timestamp, latest-height, and status
methods. `IForceLightClient` is an optional extension used only by
`ForceUpdateClient`.

The app interface contains channel-open callbacks, packet receive callbacks,
[intent receive](Glossary#intent-receive) callbacks, acknowledgement callbacks, and timeout callbacks.
`Send` is not part of the core app callback interface. Apps call core send
entry points directly.

Authorization details for these entry points are catalogued in
[Authorization and Errors](IBC-v1-Core-Authorization-and-Errors).

## Module Reference

| File | Topic |
| --- | --- |
| [App Interface](IBC-v1-Core-App-Interface) | `IApp` interface and port binding |
| [Domain Types and Encoding](IBC-v1-Core-Domain-Types-and-Encoding) | Core structs and ABI encoding |
| [Store and Paths](IBC-v1-Core-Store-and-Paths) | In-memory stores and commitment path derivation |
| [Client Lifecycle](IBC-v1-Core-Client-Lifecycle) | `CreateClient`, `UpdateClient`, `ForceUpdateClient` |
| [Connection and Channel Lifecycle](IBC-v1-Core-Connection-and-Channel-Lifecycle) | Handshake state machines |
| [Packet Lifecycle](IBC-v1-Core-Packet-Lifecycle) | Send, receive, acknowledge, timeout |
| [Authorization and Errors](IBC-v1-Core-Authorization-and-Errors) | Authorization roles and error catalog |
| [Surface and Deltas](IBC-v1-Core-Surface-and-Deltas) | Query RPCs, events, and differences from ibc-go |
