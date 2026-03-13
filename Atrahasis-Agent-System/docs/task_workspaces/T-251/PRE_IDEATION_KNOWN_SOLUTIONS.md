# T-251 Pre-Ideation Known Solutions Scan

Scope note:
- This is the required shallow scan for ideation preparation, not the later
  deep prior-art stage.
- Per current AAS HITL rules, no external browsing or patent search was
  performed here. This scan uses the Alternative B packet, in-repo canonical
  specs, and broad known protocol patterns as orientation only.

Problem framing:
- `T-251` must define a universal bridge that wraps an `A2A` agent as an
  `AACP` endpoint.
- It must translate `A2A` Agent Cards into `Atrahasis Agent Manifests`,
  translate `A2A` message traffic into bounded `AACP` message classes, and lift
  `A2A` task artifacts into `AASL` semantic bundles without pretending bridged
  traffic is native.

## Obvious known solution families

### 1. Reverse-proxy or protocol gateway bridges

Observed pattern:
- One system terminates the client-facing protocol and relays or translates to a
  backend protocol.
- Translation is often request/response oriented and focused on reachability,
  not meaning preservation.

Why it matters:
- `T-251` is explicitly a bridge task and must expose an `AACP` surface while
  talking to a non-native backend.

Where it falls short for `T-251`:
- A generic gateway usually forwards opaque payloads.
- It does not naturally produce bounded manifest truth, `C39` lineage, or
  explicit bridge provenance.
- It tends to hide degradation rather than make it machine-readable.

### 2. Compatibility adapters that map one discovery document to another

Observed pattern:
- Adapters often transform one service descriptor or metadata card into another
  so clients can discover a foreign system through a familiar contract.

Why it matters:
- `A2A` Agent Cards and `C41` Agent Manifests are close enough in purpose that
  descriptor lift is a core part of this bridge.

Where it falls short for `T-251`:
- Metadata translation alone does not solve runtime message mapping, task-state
  continuity, or semantic artifact generation.
- A naive field mapping can overstate native capability or trust posture.

### 3. API mediation layers with canonical internal models

Observed pattern:
- Some mediation systems convert external traffic into a canonical internal
  model, then project it outward again for each protocol.

Why it matters:
- `Atrahasis` already has a canonical internal model through `AACP`, `AASL`,
  `C39` lineage headers, `C40` provenance floors, and `C41` manifest posture.

Where it falls short for `T-251`:
- A generic canonical model may ignore bridge honesty rules.
- Canonical internal normalization can become too lossy if source-task identity,
  provenance ceilings, and unsupported semantics are not preserved explicitly.

### 4. Certified translation / enrichment pipelines

Observed pattern:
- One system converts an input artifact into a richer normalized package while
  attaching translator identity, confidence, and provenance metadata.

Why it matters:
- `T-251` must lift `A2A` artifacts into `AASL` bundles, not merely relay raw
  JSON through a new transport shell.

Where it falls short for `T-251`:
- Enrichment pipelines often assume one-way document conversion, not interactive
  session or task lifecycle mapping.
- If enrichment is unconstrained, the bridge can start fabricating semantics
  instead of reporting bounded translation truth.

### 5. Federation and identity brokering

Observed pattern:
- Federation brokers map one identity and trust regime into another through
  explicit issuer chains, trust ceilings, and downgrade rules.

Why it matters:
- `C40` and `C41` already require that bridged endpoints expose non-native trust
  posture, fail closed on trust ambiguity, and avoid native-equivalence claims.

Where it falls short for `T-251`:
- Identity brokering alone does not solve message-family mapping or semantic
  bundle generation.
- Most federation systems do not need to preserve task lineage across two agent
  protocols with different message shapes.

## Design pressures that appear immediately

1. Preserve bridge honesty over convenience.
- `C38`, `C40`, and `C41` all require explicit native-versus-bridge posture.
- The bridge must make degradation and translation visible rather than hiding it
  behind a native-looking surface.

2. Separate manifest lift from live runtime translation.
- `C41` owns manifest truth.
- `T-251` must translate Agent Cards into manifests without turning manifest
  publication into a live status mirror or runtime telemetry feed.

3. Keep canonical identity crosswalks durable.
- The bridge will need stable crosswalks for agent identity, manifest identity,
  task identity, and message identity so downstream `AACP` flows remain
  traceable.

4. Lift artifacts into bounded `AASL`, not speculative semantics.
- The bridge should enrich `A2A` task artifacts enough for `Atrahasis` use, but
  it must not invent semantic guarantees the source protocol did not provide.

5. Handle unsupported capability surfaces explicitly.
- Some `A2A` behaviors may not map cleanly into the current `AACP` surface.
- The bridge needs a disciplined way to degrade, quarantine, or annotate these
  gaps instead of silently dropping them.

6. Avoid redefining native `AACP`.
- `T-251` is a migration bridge, not the authority for native manifest,
  security, or core message semantics.
- Bridge behavior must consume those specs, not rewrite them.

## Pre-ideation conclusion

The credible invention direction is not a thin proxy and not a full shadow
runtime. It is a provenance-bounded translation system that:
- lifts Agent Cards into explicitly bridged `C41` manifests,
- maps `A2A` messages into bounded `AACP` message families with durable
  crosswalks,
- converts `A2A` task artifacts into `AASL` semantic bundles with explicit
  bridge provenance,
- and enforces capability ceilings whenever the source protocol cannot satisfy
  native `Atrahasis` guarantees.
