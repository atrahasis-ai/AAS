# T-251 Ideation Council Addendum

Question:
- Can `IC-2` and `IC-3` be combined?
- If yes, what would that mean architecturally?

Short answer:
- Yes, but only in a constrained form.
- The viable hybrid is **`IC-2` as the core architecture** plus a **bounded
  continuity layer** borrowed from `IC-3`.
- A full 50/50 merge is not recommended because it would push `T-251` beyond a
  universal bridge and into shadow-runtime / shadow-registry territory.

## Council synthesis

### What may be combined safely

The following `IC-3` ideas can strengthen `IC-2` without breaking task scope:

1. Durable crosswalk identity
- Keep stable mappings for:
  - source `A2A` agent ID -> bridged manifest identity
  - source task ID -> translated `AACP` task/correlation identity
  - source message ID -> translated message lineage
  - source artifact ID -> lifted `AASL` bundle lineage

2. Bounded continuity cache
- Allow the bridge to cache:
  - translated manifest projections,
  - task-state crosswalks,
  - recent translated artifact bundles,
  - replay-safe translation metadata.
- This improves auditability and continuity without claiming the bridge is now a
  native Atrahasis runtime.

3. Reusable bridge memory for translation honesty
- Preserve enough state to avoid re-guessing mappings on every exchange.
- This should support consistency, not autonomous reinterpretation.

### What should NOT be combined

The following `IC-3` elements are considered overreach for `T-251`:

1. Persistent surrogate agents with independent behavior
- The bridge must not become a second autonomous actor that behaves as if it
  were the native endpoint.

2. Shadow control plane behavior
- The bridge should not take over registry truth, trust truth, or runtime policy
  that belongs to other canonical components.

3. Native-equivalence illusion
- The bridge must not make a bridged `A2A` agent appear native simply because
  it has stable cached state.

## What the hybrid would mean

If combined correctly, the result is:

- **Core model:** `IC-2 Provenance-Bounded Translation Corridor`
- **Augmentation:** limited continuity and crosswalk persistence from `IC-3`

That yields a bridge that:
- translates Agent Cards into bridged `C41` manifests,
- translates `A2A` messages into bounded `AACP` classes,
- lifts `A2A` artifacts into `AASL` bundles with explicit bridge provenance,
- keeps durable source-to-destination crosswalks,
- caches enough translated state for coherence and replay-safe continuity,
- but does **not** become a shadow-native runtime or registry layer.

## Architectural consequences

If this hybrid is chosen, later stages would need to define:

1. Crosswalk objects
- canonical identifiers for agent, manifest, task, message, and artifact
  mappings

2. Cache and expiry rules
- how long translated manifests and task-state mirrors persist
- when supersession or invalidation occurs

3. Authority limits
- what the bridge may remember versus what it may authoritatively assert

4. Provenance ceilings
- cached or reused translated state must still remain
  `BRIDGE_ENRICHED` or `BRIDGE_DEGRADED`, never `NATIVE`

## Council recommendation

- If the user wants the strongest safe design, treat the hybrid as:
  **`IC-2` with constrained continuity memory**
- Do **not** treat it as a full `IC-2 + IC-3` fusion.

Recommended approval interpretation:
- approve `IC-2`, with an explicit design note that FEASIBILITY and DESIGN
  should incorporate bounded crosswalk persistence and continuity caching from
  `IC-3`

Not recommended:
- approving a full twin-based bridge that behaves like a persistent shadow agent
  runtime
