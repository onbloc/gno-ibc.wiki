# Glossary

Definitions for the terms used across the gno-ibc specs. Terms link here from
the other pages on their first mention.

## Acknowledgement

Destination-side result bytes that report how an application handled a packet.

## Adapter

A light-client realm that implements the core-facing client interface for one
client type.

## Application

A realm that owns a port and defines packet payload and callback semantics.

## Channel

A named, versioned conduit for application packets over a connection.

## Channel owner

The app port package path recorded as the owner of a channel.

## Client identifier

The numeric id allocated by core for one light-client instance.

## Client type

The registry key that selects a light-client adapter.

## Connection

An authenticated link between local and counterparty client identities.

## Counterparty

The chain, client, connection, channel, or port on the other side of an IBC
relationship.

## Deployer

The account allowed to perform selected privileged maintenance operations.

## Frozen client

A client disabled because misbehaviour or an adapter invariant prevents safe
verification.

## Intent receive

A market-maker receive path that bypasses proof verification and relies on app
validation.

## Light client

A verifier for counterparty headers, state roots, and membership questions.

## Market maker

An actor that submits intent receive calls for application-level settlement.

## Membership proof

Proof that a key and value exist under a committed counterparty state root.

## Non-membership proof

Proof that a key is absent under a committed counterparty state root.

## Packet

Opaque application data sent through an open channel.

## Packet commitment

Source-side commitment proving that a packet was sent.

## Packet receipt

Destination-side marker proving that a packet was received.

## Port

Application identifier used by core for channel ownership and callback dispatch.

## Port owner

The app realm package path that owns a registered port.

## Proof height

Counterparty height whose committed state root is used to verify a proof.

## Realm

A stateful Gno contract package under `gno.land/r/...`.

## Registered receiver

ZKGM receiver realm registered to accept call instructions.

## Relayer

Off-chain actor that observes events and submits packets, acknowledgements, and
timeouts.

## Status

Light-client state category. gno-ibc uses active, expired, frozen, and an
unknown sentinel for unregistered ids.

## Timeout

Source-side packet completion path used when the destination receipt is absent.

## Trusting period

Time window during which a light client accepts counterparty consensus state.

## Wire packet

Encoded packet bytes used by core for commitment and proof, and by relayers for
transport.
