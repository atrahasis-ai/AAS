# T-260 Domain Translator Brief

## 1. Compiler Backend: One IR, Many Targets

Source domain:
- compiler architecture

Structural parallel:
- a compiler keeps one stable intermediate representation while emitting code for
  many targets.

Design insight:
- `T-260` should likely have one canonical semantic execution core and separate
  adapters for `FastAPI`, `Express`, and `Actix`.
- The decorator surface can be ergonomic, but the underlying contract should not
  fork by host framework.

Where the analogy breaks:
- compilers usually own the full transformation pipeline, while `T-260` must
  stop at server exposure and not absorb all runtime authority.

## 2. Restaurant Expo Line: One Ticket, Many Stations

Source domain:
- restaurant kitchen operations

Structural parallel:
- the expo pass holds one canonical order ticket while different stations prepare
  different parts of the meal; plating standardizes the output before service.

Design insight:
- the framework should hold one canonical invocation record, regardless of which
  host adapter receives it.
- result wrapping is like plating: every handler may cook differently, but every
  outward result should leave the framework in one accountable format.

Where the analogy breaks:
- restaurants tolerate human improvisation and tacit repair; protocol frameworks
  need deterministic error and lifecycle behavior.

## 3. Device Driver Model: Stable Kernel Contract, Vendor-Specific Drivers

Source domain:
- operating system device drivers

Structural parallel:
- the operating system exposes one stable driver contract while vendors provide
  device-specific implementations underneath it.

Design insight:
- tools should look uniform to the `AACP` server core even if their underlying
  business logic is highly diverse.
- optional capability profiles can expose advanced features without forcing every
  tool into the same complexity class.

Where the analogy breaks:
- driver models are often low-level and hardware-centric; `T-260` must preserve
  a high-level developer experience.

## 4. Airport Gate Operations: Boarding Ready vs Pushback Ready

Source domain:
- airport turnaround operations

Structural parallel:
- there is a meaningful difference between a plane being available for boarding,
  cleared for departure, and actually pushing back from the gate.

Design insight:
- this maps cleanly to `C42`:
  - immediate invocation,
  - continuation-ready state,
  - execution-primed state.
- the framework should expose those levels as explicit profiles rather than one
  undifferentiated advanced mode.

Where the analogy breaks:
- physical airport operations have centralized human control; Atrahasis needs
  machine-readable policy and runtime handoff boundaries.

## 5. Surgical Prep: Admission, Setup, and Procedure Authorization

Source domain:
- operating room preparation

Structural parallel:
- patient admission, room setup, and procedure authorization are separate stages;
  being admitted does not mean the procedure may start immediately.

Design insight:
- the framework should make advanced tool execution feel ready without silently
  crossing the line into runtime execution authority.
- priming hooks should prepare context and evidence, then hand off to `C23`
  rather than bypass it.

Where the analogy breaks:
- clinical workflows depend heavily on human judgment and escalation; protocol
  frameworks need explicit, inspectable state transitions.

## Net Synthesis

The strongest cross-domain pattern is:
- one canonical semantic core,
- thin environment-specific adapters,
- a standardized outward result contract,
- explicit readiness levels for advanced flows,
- and a hard boundary where preparation does not equal execution authority.

That pattern favors a `T-260` design with:
- a transport-neutral server core,
- ergonomic decorator or registration APIs layered on top,
- profile-gated continuation and priming hooks,
- automatic accountable wrapping,
- and explicit handoff boundaries into `C23` rather than hidden runtime magic.
