# Ethan Mottram

**Roblox Backend Developer | Networking | Infrastructure | Optimization**

I build backend systems, networking libraries, and developer infrastructure for Roblox, with a focus on performance, reliability, and reusable architecture.

## About

* Roblox backend developer focused on networking, infrastructure, and optimization
* Former scripter at **Industrialist**
* Former developer at **Lapis Meta**
* Founder and CEO of **Far Boundary**
* Build reusable libraries and production systems for Roblox
* Based in the Midlands, UK

## Projects

### [Momentum](https://github.com/ethandevelopz/momentum)

Physics replication for Roblox. Momentum replicates moving models (props, NPCs, vehicles, projectiles, ragdolls) from a server-authoritative simulation to every client over Luau buffers.

**Up to 30× less network traffic compared to naive RemoteEvent replication in our 500-entity benchmark.**

* Delta compression against acknowledged state
* Compact quantisation (smallest-three rotations, quantised positions and velocities)
* Per-player bandwidth budgets and priority scheduling
* Interest management with a spatial grid
* Adaptive interpolation and bounded extrapolation
* Validated client ownership
* Client-side prediction with server reconciliation
* Lag compensation (`Raycast`, `QueryRadius`)

### [Network Library](https://github.com/ethandevelopz/network-library) (deprecated)

> **Deprecated:** this library is no longer maintained. Use [Momentum](https://github.com/ethandevelopz/momentum) instead.

A Roblox networking library built around Luau buffers and binary serialization.

* Integer-ID packet serialization
* Binary encoding and decoding
* Heartbeat batching
* Rate limiting
* Request/response multiplexing
* Custom codecs

### [Promise](https://github.com/ethandevelopz/promise)

A cancellation-aware Promise library for Luau/Roblox built around structured cancellation, multiple return values, composable async workflows, and Roblox-native utilities.

* Consumer-aware cancellation
* Multiple return values
* Thenable assimilation
* Promise chaining and error handling
* `all`, `race`, `allSettled`, `any`, `some`
* `map`, `filter`, `each`
* `try`, `defer`, `promisify`, `tap`
* `delay`, `timeout`, `retry`, `fromEvent`

**62 tests passed, 0 failed**

## Experience

### Industrialist

Former scripter working on gameplay systems, backend infrastructure, and optimization.

Contributed to:

* Pipe manager optimization
* Converting Nodes to a structure-of-arrays architecture
* Pollution systems
* Weather Station
* Toy Rocket
* Footstep Power Generator

### Lapis Meta

Former developer contributing to Roblox development and engineering.

## Far Boundary

**Far Boundary** is a Roblox studio focused on development, LiveOps, game acquisitions, backend engineering, networking, and optimization.

**Beyond what's possible.**

## Links

* **X:** [@ethandevelopz](https://x.com/ethandevelopz)
* **Roport:** [ethandevelopz](https://roport.lol/ethandevelopz)
* **Roblox:** [Ethan](https://www.roblox.com/users/281018055/profile)
