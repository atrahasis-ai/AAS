# T-260 PRE-IDEATION Quick Scan

## Problem Frame

`T-260` must define the native `AACP` server framework that developers use to
expose tools over the Alternative B stack. The framework must satisfy the
source-packet mandate for a decorator-based API and a 50-line target for simple
tools, while also honoring `C42`'s requirement that servers support:
- simple immediate invocation,
- optional continuation support,
- optional execution-priming hooks,
- and automatic accountable result wrapping.

It also has to fit:
- `C39` message-family boundaries,
- `C40` authority and grant rules,
- `C41` manifest publication,
- `C42` tool-authority semantics,
- and `C23` runtime handoff without taking runtime authority away from SCR.

## Known Solution Families

### 1. Decorator / annotation-first web frameworks

Typical mechanisms:
- route decorators and handler annotations
- auto-generated schema docs
- dependency injection and middleware stacks

Strengths:
- excellent developer ergonomics
- strong "plain function becomes endpoint" workflow
- good fit for the Alternative B 50-line target

Gaps relative to Atrahasis:
- usually framework-coupled rather than protocol-core-first
- do not natively emit `CLM + CNF + EVD + PRV`
- rarely model continuation, priming, or semantic-native-versus-bridge posture

### 2. Schema-first RPC / service frameworks

Typical mechanisms:
- protobuf / IDL contracts
- generated stubs and service interfaces
- strong transport/runtime typing

Strengths:
- explicit contracts
- good fit for `gRPC` and multi-language surfaces
- better cross-language consistency than reflection-heavy frameworks

Gaps relative to Atrahasis:
- developer ergonomics often suffer compared to decorator-first APIs
- semantic wrapping and provenance become add-ons rather than the center
- poor fit for a single framework that must feel equally natural in HTTP and gRPC

### 3. Tool / plugin SDK patterns

Typical mechanisms:
- register a callable capability
- expose input schema and metadata
- return structured results through a host-managed protocol wrapper

Strengths:
- closest family to the actual task
- good fit for `TL{}`-style registration and catalog publication
- already assumes provider-managed discovery and invocation lifecycle

Gaps relative to Atrahasis:
- most existing tool SDKs return raw JSON-like results, not accountable semantic
  bundles
- few distinguish simple invocation from continuation or execution-primed flows
- native-versus-bridge provenance is usually absent

### 4. Workflow / background-job runtimes

Typical mechanisms:
- enqueue work
- track job state
- support continuation / retry / resumption

Strengths:
- good fit for long-running tools
- helpful analogy for continuation and deferred completion
- can surface lifecycle state more clearly than plain RPC

Gaps relative to Atrahasis:
- can easily overtake the problem and turn the server framework into a workflow
  engine
- tends to blur the boundary between framework convenience and runtime authority
- does not inherently bind to `C23` lease issuance

### 5. Middleware-pipeline cores with thin adapters

Typical mechanisms:
- one canonical request-processing pipeline
- separate adapters for specific transports / host frameworks
- stable internal representation with pluggable bindings

Strengths:
- best fit for multi-language / multi-framework consistency
- allows semantic core logic to stay transport-neutral
- naturally supports policy, validation, and wrapping stages

Gaps relative to Atrahasis:
- can become abstract and heavy if the adapter/core split is too rigid
- risks weaker "plain function" ergonomics unless the outer API is designed well

## Atrahasis-Specific Gap Summary

No existing solution family, by itself, satisfies all of the following:
- native `TL{}` registration and `C41`-aligned manifest publication,
- `C40` authority binding and grant-aware invocation gating,
- `C42` immediate / continuation / primed execution profiles,
- automatic accountable result wrapping at the framework boundary,
- explicit native-versus-bridge posture,
- clean `FastAPI`, `Express`, and `Actix` adapters,
- a 50-line developer target for simple tool exposure,
- and a hard boundary where `C23` remains runtime authority.

## Design Axes For Ideation

The concept space is defined by five tensions:
1. decorator magic vs explicit protocol-core contracts
2. framework-coupled ergonomics vs transport-neutral semantic core
3. simple-tool fast path vs advanced continuation / priming hooks
4. host-runtime convenience vs strict `C23` authority separation
5. cross-language consistency vs idiomatic Python / TypeScript / Rust feel
