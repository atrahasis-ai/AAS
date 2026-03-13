# T-251 Domain Translator Brief

Domain:
- agent-to-agent protocol bridge
- discovery and manifest translation
- task-lifecycle mediation and semantic artifact lift

Problem statement:
- How should `Atrahasis` wrap any `A2A` agent as an `AACP` endpoint so that
  discovery, message exchange, and task outputs remain usable inside the
  sovereign stack without overstating native trust, native semantics, or native
  capability?

## Analogy 1: Airline codeshare flight listing

Source domain:
- commercial airline booking and codeshare operations

Structural parallel:
- one airline markets a flight through its own listing surface,
- another airline may actually operate the aircraft,
- passengers need one booking-facing representation,
- the operating carrier, aircraft class, and service limits still must remain
  visible,
- not every benefit or entitlement maps cleanly across carriers.

Where the analogy breaks:
- airline schedules and seating are slower-moving than protocol exchanges.
- a codeshare booking is not a live message-class translation problem.

Design insight:
- the bridge should present one coherent `Atrahasis`-facing endpoint while still
  exposing the real source operator and any downgraded guarantees,
- "marketed as native" is dangerous if the operating reality is bridged.

## Analogy 2: Certified court interpreter

Source domain:
- spoken-language interpretation in a legal proceeding

Structural parallel:
- one party speaks in the source language,
- another party consumes a translated version through a strict procedural
  channel,
- the interpreter must preserve meaning, indicate uncertainty, and avoid
  embellishing testimony,
- the record must show that translation occurred.

Where the analogy breaks:
- human interpretation is probabilistic and conversational in ways protocol
  translation should minimize.
- legal testimony lacks machine-readable schema and lifecycle headers.

Design insight:
- translated artifacts must carry explicit translator provenance,
- ambiguity or mismatch should be disclosed rather than smoothed over,
- bridge-enriched `AASL` bundles should distinguish observed source fact from
  bridge-added normalization.

## Analogy 3: Power transformer with adapter plug

Source domain:
- electrical adaptation between voltage/plug standards

Structural parallel:
- a device from one standard can be made usable in another environment through a
  transformer and adapter,
- the adapter makes connection possible,
- it does not magically make the source device native to the destination grid,
- safety ratings and operating ceilings remain explicit.

Where the analogy breaks:
- electrical standards are more rigid than agent protocols.
- there is no equivalent of task lineage or semantic bundle lift.

Design insight:
- the bridge should expose a usable `AACP` surface while enforcing a visible
  trust ceiling,
- compatibility does not imply equivalence,
- downgrade rules are a first-class design feature, not an implementation detail.

## Analogy 4: Customs broker converting shipping declarations

Source domain:
- international customs and import/export filing

Structural parallel:
- a shipment enters a new jurisdiction with source paperwork,
- a broker transforms those declarations into the destination system's required
  forms,
- the goods, origin, and declared contents must stay traceable across the
  conversion,
- exceptions, unsupported declarations, and inspections create holds rather than
  silent acceptance.

Where the analogy breaks:
- customs processing is slower and more document-centric than interactive agent
  exchange.
- physical goods do not map cleanly to live multi-message task lifecycles.

Design insight:
- the bridge needs durable source-to-destination crosswalks,
- unsupported or risky source shapes should become explicit exceptions,
- semantic lifting should produce a destination-valid package without erasing the
  source record.

## Cross-domain synthesis

Shared structural lessons:
1. One surface can front a foreign system without claiming native equivalence.
2. Translation provenance must remain visible at both identity and artifact
   levels.
3. Not every capability maps one-to-one; downgrade or quarantine paths are part
   of a correct design.
4. Stable crosswalk identifiers are essential when a destination system wants
   durable lineage, caching, or trust decisions.
5. Discovery truth, runtime truth, and translated artifact truth should remain
   related but distinct.

Translation guidance for the Ideation Council:
- prefer concepts that keep source identity, translated identity, and provenance
  visibly linked,
- preserve explicit capability ceilings and downgrade disclosure,
- avoid concepts that either reduce the bridge to a shallow passthrough or
  inflate it into a full shadow runtime with too much independent behavior,
- treat `A2A` compatibility as a migration surface, not the normative definition
  of native `AACP`.
