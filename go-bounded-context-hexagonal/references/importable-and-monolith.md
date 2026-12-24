# Importable applications and modular monoliths

Rules here are mandatory, like the ones in SKILL.md.
Sections about shared types and the modular monolith
apply only to repositories with multiple applications.

## Importable Layout

Use this layout only when the application must be imported by other packages, binaries,
or repositories.

```text
modular-monolith/
├── go.mod
├── api/                        External wire contracts: proto, events, OpenAPI, etc.
├── apps/
│   ├── apps.go                 Composition layer wiring the apps a binary includes.
│   └── exampleapp/             Suffix "…app" is optional.
│       ├── wire.go             Public wiring API; returns a Runtime + startable units.
│       ├── integration_test.go Integration smoke tests for the whole app.
│       ├── port/
│       │   ├── port.go         App + Repo + other Out ports + InprocApp in-port + errors.
│       │   └── types.go        Optional boundary DTO/types file.
│       └── internal/
│           ├── app/
│           │   ├── app.go      Implements port.App.
│           │   └── ...
│           ├── in/
│           │   ├── grpc/
│           │   │   └── adapter.go
│           │   ├── http/
│           │   │   └── adapter.go
│           │   └── nats/
│           │       └── adapter.go
│           ├── dal/
│           │   ├── adapter.go
│           │   └── migrations/
│           │       └── 00001_some_name.sql
│           └── out/
│               ├── nats/
│               │   └── adapter.go
│               └── redis/
│                   └── adapter.go
├── cmd/
│   ├── example/                Single-app binary: main.go calls exampleapp.Wire directly.
│   │   └── main.go
│   └── monolith/               Multi-app binary.
│       ├── main.go
│       └── wire.go             Composes the embedded apps via apps.go.
├── dom/                        Optional shared pure business types if public outside repo.
└── internal/
    └── dom/                    Optional shared pure business types if only repo-internal.
```

Rules for this variant:

- `wire.go` is mandatory.
- `integration_test.go` next to `wire.go` is recommended as the first place to smoke test
  the whole app.
- Other packages call the app through `port.InprocApp`,
  not `port.App` and never the concrete `internal/app` type.
- `port/` is public because it is the bounded-context contract.
- `internal/app` stays private and implements `port.App`.
- `cmd/*/main.go` stays thin and should only handle process concerns
  plus consuming the prepared values returned by `wire.go`.
- `api/*` defines wire formats between processes.
- `port/*` defines the in-process contract of the application.
- `internal/in/*` adapts `api/*` or transport-specific DTOs to `port.App`.
- `internal/out/*` and `internal/dal/*` may depend on `api/*`
  when external wire formats are shared.

### Package name

For an importable application package, an `app` suffix on the package itself
(`apps/exampleapp`, `package exampleapp`) is optional but can be convenient:
it lets embedders import it without an alias and avoids a generic, shadow-prone bare noun.
If used, keep the bare context name for runtime identity
(`port.AppName`, env prefixes, asset paths).

### Tests

For importable applications, external repositories' tests may import the app
and start it via public wiring APIs.
That is a valid use case and should shape the package mode choice.

## `InprocApp`

In the **Importable** layout `port` also declares `InprocApp`:
the in-port for callers that reach the app in-process — a sibling app or a CLI command —
rather than over the network.
It is simply the hexagon's inbound adapter for the in-process transport,
the peer of the gRPC/HTTP adapters.

Such a caller must not invoke `port.App` directly — even for a method that needs no auth —
because an inbound adapter has to run first:

- it prepares the execution environment the business logic expects
  (the middleware a network adapter applies: context setup, instrumentation, logging,
  deadlines, admission/rate control — which may even reject the call);
- it propagates out-of-band request metadata (request-id, trace-id, deadline, auth tokens)
  so it keeps flowing when the business logic goes on to call further applications.

`InprocApp` is the public part: the interface in-process callers depend on.
The concrete adapter behind it is an ordinary thin inbound adapter —
hand-written or generated from `port.App` —
whose type name and package are an implementation detail, not part of the contract.

Authenticated identity is an explicit parameter of `App` methods,
and it is the inbound adapter who resolves it.
This is exactly why `InprocApp` is not a verbatim copy of `App`:
it omits the request-scoped inputs the adapter resolves (auth above all),
so an in-process caller supplies only the business arguments.

## Shared Domain Types

Use shared pure business types only in repositories that contain multiple applications,
for example `apps/*` modular monolith repositories.
Possible locations:

- `dom/` when the shared types are part of public repo API
- `internal/dom/` when they are shared only inside the repository

Good examples:

- `Money`
- `Email`
- `CountryCode`
- `TimeRange`

Do not turn `dom/` into a generic dumping ground.
It must stay pure and must not depend on ports, adapters, or infrastructure.

## Shared Application Types

`internal/xport` is the second shared leaf package:
the neutral home for a contract that some apps' `port` must reference
but that no single app's `port` can or should own.
The name reads as the cross(-app) `port` tier —
contracts that span apps rather than belonging to any one app's `port`.
Litmus: if exactly one app can own it, it belongs in that app's `port`, not here.
Two kinds live there, with opposite rationales:

- **Cross-cutting DIP interfaces — deliberate and healthy.**
  The consumer-owned interface for an in-process dependency on another app,
  phrased in leaf terms so a `port` can depend on it without importing the provider's `port`.
- **Cycle-forced DTOs — a smell marker; minimize.**
  When two apps form an in-process dependency cycle, the DTOs each side needs cannot stay
  in either `port` (the two would import each other); moving them here breaks the cycle.
  Prefer removing these over adding them.

Keep `xport` a leaf holding interfaces and DTO/value types, not implementations.

## Modular Monolith Rules

In repositories with multiple `apps/*`, treat each application as the same application module
you would otherwise deploy as a separate service.
Moving these modules into one binary changes transport and wiring, not ownership,
dependency mapping, or interaction design.

An `apps/apps.go` composition layer assembles these modules. It owns no bounded context itself.
It is a composition root, not a service locator and not a place for unrelated business logic.

Mandatory guidelines:

- Each application is an application module: keep its `port` boundary, ownership,
  and interaction design exactly as if it were a separate service.
- Cross-application data ownership still applies:
  applications do not read each other's data directly from the database.
  Enforce this operationally, for example with separate credentials even on a shared DB.
- An app that needs a sibling depends on that sibling's `port.InprocApp`,
  injected by the composition layer after wiring —
  not on the whole composition layer.
- Document the interaction map the same way you would for separate services
  when it stops being obvious from the directory tree alone.

### Recommended composition style (reference)

The base idea (a composition root assembling modules) admits more than one implementation.
A recommended (not required) one treats the composition layer as an _active accumulator_
rather than a passive struct of boundary fields:

- it wires the included apps in parallel and bounds startup with a shared startup context;
- it collects each app's startable units, health, and closer,
  exposing one aggregate `Close` and health;
- it injects late cross-application dependencies once all apps exist,
  via a `Setup` step on each app —
  explicit two-phase init that also supports cyclic A↔B dependencies.

For the full reference implementation read `references/modular-monolith.md`.
