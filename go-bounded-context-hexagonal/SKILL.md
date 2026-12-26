---
name: go-bounded-context-hexagonal
description: Bounded-Context Hexagonal for Go CLI and backend service applications. Use whenever the user asks how to structure a Go application, choose package boundaries, define ports and adapters, wire dependencies, design a modular monolith, or compare approaches with hexagonal, clean architecture, or DDD. Prefer this skill by default for the user's own and new Go applications, even when the user only mentions package layout, hexagonal architecture, clean architecture, DDD, ports/adapters, or project structure. Do not use it as the primary architecture guide for reusable libraries, and do not let generic architecture or design-pattern skills override it for the user's default app structure.
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for Go CLI and backend service applications. For reusable libraries, prefer library-focused Go skills instead of this application-architecture skill.
metadata:
  author: powerman
  version: '0.9.0'
---

# Bounded-Context Hexagonal

This skill defines the Bounded-Context Hexagonal Go application architecture
for CLI and backend service applications.
It is closest to Hexagonal Architecture, but it is stricter about bounded-context boundaries,
flatter package layout, and the separation between application and executable.

When recommendations conflict:

- This skill wins for application boundaries, package layout, ports/adapters, and wiring.
- For the user's own projects and for new application code,
  this skill explicitly supersedes generic architecture or design-pattern guidance,
  including `samber/cc-skills-golang@golang-design-patterns`.
  So do not ask the user to choose an architecture,
  unless they want to compare alternatives.
- `golang-design-patterns` remains useful as background reference material
  and for understanding or adapting third-party codebases
  that already follow another architecture.
- `go-engineering-policy` still applies for non-architectural Go conventions unless it conflicts
  with this skill's application structure.

Apply these rules during:

- Architecture discussions.
- Package layout design.
- Refactoring an app structure.
- Designing CLI and backend services.
- Modular monolith design.
- Testing strategy discussions for application boundaries.

## Scope

- Use this skill for applications, not reusable libraries.
- Treat **Bounded Context = Application**.
- A tiny CLI may collapse packages into files without changing responsibilities.
- Prefer one coherent application boundary over multiple internal architectural layers.

## Core Model

### One application = one bounded context

Treat a Go application as one bounded context owned by one team.
Do not introduce extra internal bounded-context-like boundaries inside the app by default.

Consequences:

- Use **one In port for the whole application**.
- Use **one Repo/DAL Out port per owned database**.
- The application is the only owner of its database data.
  Other apps must use its API, or in a modular monolith call its `port.InprocApp` API.

### Executable != Application

Do not equate a binary with an application.

- A binary is a deployment unit.
- An application is a bounded context.
- One binary may include multiple applications.
- Different binaries may include the same application.

This means application code must stay importable
whenever the app is meant to be imported by other packages.
Do not bury an importable application inside an executable-local `internal/` tree.

### Business logic is one `app` package by default

Do not split the business logic into `domain/` and `application/` by default.
That split is often a workaround for package cycles, not an architectural necessity.

The public architecture is fixed by `wire.go`, `port.App`, and the adapter boundaries.
The internal architecture of `app` should follow the needs of the specific business logic.
Inside `app`, organize code by use case, workflow, invariant cluster, subdomain,
or private helper interfaces whenever that improves clarity.
Do not force one universal inner style on every application.

Prefer this order of growth:

1. Keep business logic in one `app` package.
2. Split it into files first.
3. If needed, add helper subpackages under `internal/app/...` while keeping `app` the facade.
4. If it still feels too large, re-check whether the bounded context is too wide.

### Adapters must stay thin

Adapters are allowed to do only three things:

- Talk to the outside world.
- Validate external protocol or transport shape.
- Convert between external formats and application-facing types.

Adapters must not contain business decisions.
The business logic package must not import transport or process packages like
`net/http`, `os`, or transport SDKs.

## Layout Selection

Choose the layout shape before proposing a package tree.

### Prefer the simplest sufficient layout

Start with the simplest layout that honestly fits the application today.
Move to a special variant only when a concrete need appears,
not just because the app might grow later.

Default progression:

1. **Flat** — when the executable is truly small and separate packages would mostly add noise.
2. **Default layout** — when the app benefits from explicit packages
   but still does not need to be imported from outside the executable boundary.
3. **Importable** — only when another package, binary, application,
   or repository must import the application boundary.

Typical transition signals:

- Move from **Flat** to the **default layout** when the app stops feeling flat,
  adapters multiply, tests become awkward, or `app` wants helper subpackages.
- Move from the **default layout** to **Importable** when another binary, package,
  or repository must call the app through a stable in-process API.
- Do not skip straight to a more complex layout only because future growth is imaginable.

### Use the **Flat** variant when:

- The executable is tiny.
- Splitting packages would add ceremony without improving tests or reuse.
- You still keep the same roles (`wire`, `port`, `app`, `out`, `dal`)
  but collapse them into files.

### Use the **default layout** when:

- Only the executable should use the app.
- No external package should import the app boundary.
- The app is large enough that explicit packages help.
- Hiding the app behind `package main` is acceptable.

### Use the **Importable** variant when:

- Another package or binary must import the app.
- Another repository's tests must run the app as a function.
- The app participates in a modular monolith.
- The app should expose a direct in-process API.

## Flat Layout

Use this only for very small applications where separate packages would be mostly noise.

```text
tool-basic/
├── go.mod
├── main.go
├── wire.go                     Returns a Runtime + startable units.
├── port.go                     App + other Out ports + port-level errors.
├── app.go                      Implements port.App.
├── redis.go
└── ...
```

Rules for this variant:

- Keep responsibilities separated even if files share a package.
- Do not move wiring logic into `main.go` just because the app is small.
- Collapse packages only when the app is truly tiny.
- When the app grows, expand to the default layout first.

## Default Layout

Use this layout when the app does not need to be imported from outside the executable boundary.

```text
tool/
├── go.mod
├── main.go
├── wire.go                     Returns a Runtime + startable units.
└── internal/
    ├── port/
    │   ├── port.go             App + Repo + other Out ports + port-level errors.
    │   └── types.go            Optional boundary DTO/types file.
    ├── app/
    │   ├── app.go              Implements port.App.
    │   └── ...
    ├── in/
    │   ├── http/
    │   │   └── adapter.go
    │   └── nats/
    │       └── adapter.go
    ├── dal/
    │   ├── adapter.go
    │   └── migrations/
    │       └── 00001_some_name.sql
    └── out/
        ├── nats/
        │   └── adapter.go
        └── redis/
            └── adapter.go
```

Rules for this layout:

- `wire.go` is still mandatory.
- `wire.go` may live in `package main`.
- Keep the private in-process contract in `internal/port`.
- `internal/app` stays focused on business logic and implements `port.App`.

## Importable Layout

When the app is (or must become) imported by another package, binary or repository,
or the repository contains multiple `apps/*`,
read `references/importable-and-monolith.md` before designing or changing it.
It has mandatory rules: the package tree, `port.InprocApp`,
shared packages `dom` and `xport`, and a modular monolith.

## Ports

### Keep port interfaces together

Prefer one `port.go` file containing all application-facing interfaces:

- `App`
- `Repo` / DAL port(s)
- other Out ports
- port-level errors

Why:

- In `Transaction Script` style, `Repo` methods often mirror `App` methods closely.
- Reading all port interfaces together makes it easier to verify
  whether the available Out ports are sufficient to implement `App` methods.
- Splitting interface files too early hides the contract surface.

Optional split:

- move DTO-like boundary types to `types.go`
- move errors to `errors.go` only if `port.go` becomes noisy

Even when split into files, keep them in the same `port` package.
Errors are part of the port contract, not internal implementation details.
So the doc of each interface method must tell which significant errors it returns
(at least the ones declared in `port`), e.g.:

```go
// LoginByEmail returns a new access token.
// Errors: ErrNotFound, ErrWrongPassword.
LoginByEmail(ctx Ctx, email, password string) (AccessToken, error)
// Logout invalidates the access token.
// Errors: none.
Logout(ctx Ctx, token AccessToken) error
```

### Keep `port` outside `app` except in the Flat variant

Treat `port` as the application boundary contract and `app` as its implementation.
That means the default shape is either:

- everything collapsed into one package for a truly flat executable, or
- `port` as a separate package and `app` implementing it

Why this split matters:

- if everything is still in one flat package, there is no package-boundary problem to solve yet
- once `app` grows and wants helper subpackages, a `port.go` inside `app` starts pushing
  those subpackages to import `app` just to reach the contract
- at the same time, the top-level `app` package may need to import its own helper subpackages
- that creates avoidable import-cycle pressure around the very contract
  that should stay dependency-light

So prefer these defaults:

- **Flat**: keeping `port.go` and `app.go` in one package is fine
  because the app is intentionally flat
- **default layout**: use `internal/port` + `internal/app`
- **Importable**: use public `port/` + private `internal/app`

Do not put `port` inside `app` as the default for non-flat layouts.
If you do collapse them temporarily, treat it as a local simplification for a flat app,
not as the growth path.

### What `port` may import (the leaf tier)

A `port` is the bounded-context contract and the most-depended-upon package of its app:
adapters, wiring, tests, and in-process callers of sibling apps all import it.
To stay universally importable without cycles it must sit at the **leaf tier**
and import only the standard library, pure value/vocabulary libraries
that behave like extended stdlib (value semantics, no I/O or transport,
no dependency on this repo's apps or app-code — e.g. a leak-safe secret handle or a ULID type),
and the two shared leaf packages `dom` and `xport` (see `references/importable-and-monolith.md`).
Those two exhaust the shared-leaf need, so avoid inventing a third.

It must NOT import another application's `port`, any adapters,
or any non-leaf shared package (transport helpers, clients, logging).
Avoid even an acyclic `port → other-port` edge:
since cyclic in-process app dependencies are normal,
it turns a future cycle into a compile break in the worst place.
Express a cross-app dependency instead as an interface in leaf terms,
owned by the consumer's `port` or by `xport`,
with the implementation injected at the composition root —
so a `port` never names a sibling's `port` or any app-code.

The rule constrains the contract's architectural dependencies
(app-code, adapters, other apps' ports), not third-party test libraries.
Where generated mocks live is a free choice it does not touch:
co-locating a mock with its interface — in `port` or `xport` — is fine.

### `App` and `InprocApp`

`port.App` is the business interface implemented by `internal/app`,
called by the application's own inbound adapters.
Never expose `internal/app` as public API.

Prefer passing authenticated identity as an explicit parameter on the `App` methods that need it
(a `dom.Auth` value, say), rather than pulling it from the context inside `app`.
An explicit parameter turns "forgot to check authorization" into a compile error
instead of a silent omission, and keeps `app` free of transport-resolution logic.
Resolving that identity — from a token, a session, or out-of-band request metadata —
is the inbound adapter's job; it passes the resolved value in.

The flat and default layouts need no `InprocApp`:
the app is reached only by its own executable, which calls `port.App` directly.
`InprocApp` is more correct in any layout, but only in **Importable** is it _necessary_;
elsewhere it is ceremony this architecture avoids.
The little an in-process in-adapter does (context setup, metadata propagation)
is minor enough for a single non-importable app that `main.go`/`wire.go` can carry it,
without minting a separate `InprocApp` type.
Even there, reach the app through public `port` interfaces
(CLI without a fake `in/cli` adapter; tests through public methods),
never `internal/app`.

### Repo is a transaction boundary

Treat the DAL port as a `Transaction Script` style boundary.
Do not invent extra transaction abstractions unless the concrete case requires them.
A separate `app/tx.go` layer is usually unnecessary.

Use task-centric DAL methods that reflect business operations and their transactional needs.
This usually gives clearer transaction boundaries than entity-shaped `Get/Save` repositories.
It also allows SQL to be optimized for each business task instead of being distorted
by ORM-like repository shapes.

Like `app`, the internal structure of `dal` is free to follow the actual persistence complexity.
Start with one package, then split by files, helpers, or private subpackages
only when that improves clarity.

## Adapters

### `internal/in/*`

Use `internal/in/*` only for application-owned inbound adapters reached
through transport or messaging.
Typical examples:

- HTTP
- gRPC
- NATS / Kafka subscriber
- other network or message driven entrypoints

Do **not** create `internal/in/cli`.
CLI belongs to the executable layer, not to the application-owned inbound adapters.

### CLI lives in `main`

For CLI binaries:

- treat `main.go` or `cmd/*/main.go` as the CLI adapter
- wire the application in `wire.go`
- call the application's in-process API directly (`port.App`, or `port.InprocApp` when present)

This avoids creating fake abstraction layers
for Cobra, Kong, urfave/cli, and similar frameworks.

### `internal/dal`

Use `internal/dal` for the owned database adapter.
Keep migrations near it.

This is separate from `out/` because the owned DB is special:

- it defines transactional boundaries
- it carries migrations
- it is owned by the application
- it is tested differently from other outbound dependencies

### `internal/out/*`

Use `internal/out/*` for outbound adapters except the owned DB.
Examples:

- Redis
- NATS publisher
- email or SMS provider
- third-party HTTP/gRPC clients

`out/*` may depend on `api/*` when shared external wire contracts exist.

## Wiring

`wire.go` is mandatory in all package modes.

Its responsibility is wiring only:

- build the dependency graph
- prepare already-configured application and adapter objects
- return values ready to be started or used by the caller

Do not make `wire.go` start servers, background workers,
or other lifecycle-managed processes by itself.
That would make the same wiring harder to reuse from CLI code and integration tests.

Do not put dependency graph construction into `main.go`.
`main.go` should only coordinate:

- flags and env
- process lifecycle
- graceful shutdown
- starting and stopping the already-prepared values returned by `wire.go`

Before writing, changing or reviewing `wire.go`, or the start and shutdown of the app in `main.go`,
read `references/wiring-and-runtime.md`:
how many entrypoints to have, what they return, and a reference implementation.

## Naming

Prefer short, high-signal names for packages and frequently used identifiers.
Short names matter most for packages that are referenced often in code.
For package names that mostly stay in the directory tree and are rarely imported directly,
clarity and local convention matter more.
Recommended package names:

- `dom`
- `app`
- `dal`
- `srv`
- `svc`
- `sub`
- `repo` when `dal` is not the better fit

Do not repeat the same business noun at every level.
If the repository or directory already says `order_service`, do not add redundant names like:

- `order_service.go`
- `order/order.go`
- `service/order_service.go`

Prefer consistent generic filenames where the package already provides context:

- `adapter.go` for the main adapter implementation file
- `app.go` for the main business-logic file
- `port.go` for the main port contract file
- `wire.go` for wiring

Prefer `New` as the main constructor name when the package name already explains
what is being created.

## Testing Strategy

Choose between a real dependency, a fake and a mock for each test:
use the real one when a replacement can't reveal the bugs this test is for,
otherwise whatever makes the test fast and clear.
For this architecture it usually means:

- Test business logic with unit tests using mocks or fakes for Out ports.
- Test In adapters with unit tests using a mock `port.App`.
- Test DAL adapters with integration tests against a real temporary database.
- Test other Out adapters against whatever suits the particular service:
  a real instance, a fake network service started by the test, or a mock of its client.
  A third-party service (e.g. Stripe) is not different in this respect.
- For services, add smoke tests that exercise:
  - each external API entrypoint
  - each subscriber or event-consumer type

## Decision Checklist for Claude

When proposing a design or refactor, follow this checklist:

1. Decide whether the application is reusable or private.
2. Keep one `App` boundary for the whole bounded context.
3. Keep one Repo/DAL port per owned DB.
4. Make `wire.go` explicit and mandatory.
5. Expose importable apps through `port.InprocApp` (built on `port.App`), never `internal/app`.
6. Do not create `internal/in/cli`.
7. Keep adapters thin.
8. Keep the package tree flat: prefer `in/`, `out/`, `dal/`, `app/`
   over deep `adapter/primary/secondary/...` trees.
9. Introduce `dom/` or `internal/dom/` only for truly shared pure types in repositories
   with multiple applications.
10. If `app` or `dal` grows, split by files first, then by helper subpackages,
    and only then question the bounded context.
11. In modular monolith repositories, treat each application as an application module
    and assemble them in an `apps/apps.go` composition layer.
12. Inject a sibling's `port.InprocApp` after wiring,
    not the whole composition layer.
13. Document the application-module map when cross-application interactions stop being obvious
    from the directory tree.

## What to Avoid

Avoid these default moves unless the specific case truly needs them:

- splitting every app into `domain/`, `application/`, and `service/`
- one repository per entity or aggregate by default
- deep `adapter/primary/secondary` directory trees
- `internal/in/cli`
- putting all wiring into `main.go`
- exposing concrete internal app types instead of `port.App`
- placing importable application code under executable-local `internal/`
- treating multi-app repositories as if applications should import each other's
  internal business logic directly
- turning the `apps/apps.go` composition layer into a generic dumping ground or service locator
- handing an app the whole composition layer
  instead of the specific sibling `port.InprocApp`(s) it needs
