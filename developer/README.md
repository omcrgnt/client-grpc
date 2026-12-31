# client-grpc — developer guide

Status: draft. Generated for org-wide developer automation; review before converting the PR.

## Purpose

Outbound gRPC client as a DI resource in the omcrgnt pipeline: `Configurable → Build → Inject → StandBy`. The package creates plaintext connections (host:port) with lazy connect semantics — no I/O happens until the first RPC. Built-in observability via Prometheus metrics and OpenTelemetry tracing; readiness probing through duck-typed methods. Supports multiple clients through generic tagging.

## Core types

| Entity | Role |
| --- | --- |
| `Config` | spec materializer (`ecfg` fills `Label`, `Host`, `Port`); `Build()` validates and returns `*Client` |
| `Client` | gRPC connection resource; implements `app.Configurable` and `runner.StandBy` |
| `Option` / `WithUnaryClientInterceptors` | construction-time options for interceptors ecfg cannot fill |
| `New(...)` | constructs `*Client` with options; catalog field must be non-nil |
| `GRPCMetrics` | singleton registered in `unique.Global()` at init; provides interceptors for all clients |
| `Tagged[Tag]` / `NewTagged[Tag]` | phantom-type wrapper for multiple clients; distinct types in type-unique registry |

## Usage

Declare the gRPC client field in the catalog with an `ecfg` tag:

```go
type catalog struct {
    GRPC *clientgrpc.Client `ecfg:"GRPC"`
}
```

Assign `New(...)` to preserve interceptor options:

```go
c := catalog{
    GRPC: clientgrpc.New(
        clientgrpc.WithUnaryClientInterceptors(myInterceptor),
    ),
}
```

Environment variables route through `EnvPrefix` to `Config` fields:

```go
pipeline := app.Pipeline{
    Registry:  unique.Global(),
    EnvPrefix: "CLIENT_GRPC_EXAMPLE",
}
// Sets CLIENT_GRPC_EXAMPLE_GRPC_HOST, CLIENT_GRPC_EXAMPLE_GRPC_PORT, etc.
```

Obtain stubs through `Conn()` after injection:

```go
conn := c.GRPC.Conn()
client := pb.NewServiceClient(conn)
```

For multiple clients, use distinct phantom tags:

```go
type UserTag struct{}
type CharacterTag struct{}

type catalog struct {
    UserGRPC      *clientgrpc.Tagged[UserTag]      `ecfg:"USER"`
    CharacterGRPC *clientgrpc.Tagged[CharacterTag] `ecfg:"CHARACTER"`
}

c := catalog{
    UserGRPC:      clientgrpc.NewTagged[UserTag](),
    CharacterGRPC: clientgrpc.NewTagged[CharacterTag](),
}
```

## Rules

1. Assign the catalog field with `New(...)` (or `NewTagged[Tag]`); leaving it nil loses options because `catalogCallable` only preserves non-nil pre-constructed state.
2. Obtain metrics through DI: `Client` declares `Deps() []any{(*GRPCMetrics)(nil)}` and receives the singleton via `Inject`; no extra wiring is needed.
3. The `StandBy` cleanup function closes the connection during Stop or rollback.
4. Two plain `*Client` fields collide in the type-unique registry ("entry for type already has TagRegular"); use `Tagged[Tag]` with distinct tag types for multiple clients.
5. `ecfg` tags route environment variables into `Config` fields (`HOST`, `PORT`, `LABEL`); the tag names control env routing only.
6. Interceptors run in order with metrics first: `append([]grpc.UnaryClientInterceptor{metrics}, extraUnary...)` implements "closest-to-the-call last" semantics.

## Integration

Pipeline roles: `app` invokes `BuildConfig → Build` (fills `*Client` from `Config`); `sdi` calls `Inject` (wires `GRPCMetrics`); `runner` calls `StandBy` (lazy connect, registers cleanup).

Key dependencies from `go.mod`: `omcrgnt/app` (pipeline), `omcrgnt/res` (type-unique registry), `omcrgnt/runner` (standby phase), `google.golang.org/grpc` (connection), `prometheus/client_golang` (metrics), `otelgrpc` (tracing).

Server-side counterpart uses the same pattern: `srv-grpc.Server[T]` and `srv-http.Server[T]` for type-distinct handler registration.
