# Project Principles

**Status:** Living document

**Purpose:** The fundamental engineering principles behind this module and the
reasons its architecture exists. This is the architectural constitution. It
doesn't replace the design in [`architecture.md`](architecture.md) or the
implementation order in [`roadmap.md`](roadmap.md).

Reviews cite these principles by number, so **don't renumber them**. Retire a
principle by marking it retired, and add new ones at the end.

## Core principles

### Principle 1: Signal first

The module exists to produce clean, uninterrupted audio and CV. If a decision
improves the UI, logging or convenience but risks the signal path, choose the
signal path.

### Principle 2: Deterministic execution

Identical inputs produce identical behaviour. Avoid hidden state, timing
dependencies, race conditions and unbounded work.

### Principle 3: Survive the rack

The module tolerates what a Eurorack system does to it: a reversed or
mis-seated ribbon, ±12 V on any jack, hot-patching, shorted outputs, and power
arriving in any order. Protection is designed in, never assumed.

### Principle 4: Separation of responsibilities

Each subsystem owns one responsibility (for example control scanning,
parameter mapping, DSP, output drivers, persistence). Subsystems collaborate
without overlapping.

### Principle 5: Hardware independence

DSP and module logic don't know the DAC, codec, ADC mux or GPIO numbers.
Hardware changes stay in drivers and config headers.

### Principle 6: Explicit ownership and immutable handoff

Every piece of state has one owner and one writer. Data crosses execution
domains (ISR, sample callback, control loop, UI) as a complete immutable
snapshot. Never pass partially updated state between domains.

### Principle 7: The panel is the interface

Every function is reachable from the panel, and the module's state is visible
on it. No hidden modes without an indicator and an exit. The panel legend, the
firmware and the manual agree.

### Principle 8: Incremental development

Every commit builds. Hardware claims need bench evidence: compiling is not
evidence that the module boots, sounds right or tracks 1 V/oct. When
verification is unavailable, say so.

### Principle 9: Library first

Before writing custom code, check the vendor HAL/SDK, the platform's DSP
library (for example CMSIS-DSP), and established audio libraries. Write
custom code only when they don't fit.

### Principle 10: Measure before optimizing

Never optimize because something feels slow. Measure callback time, CPU load,
memory and latency first, and report the numbers.

### Principle 11: Single source of truth

Pins and flags live in the config headers, geometry in the KiCad design,
signal conventions in `architecture.md`, and decisions in one doc. Everything
else links to them.

### Principle 12: Documentation is code

Docs live in the repository and change in the same commit as the behaviour
they describe.

### Principle 13: Favor simplicity; keep version 1 small

Prefer simple, predictable, measured code and circuits over clever ones.
Version 1 proves the core function and its stability. It isn't meant to
maximize features.

## Decision filter

Before merging any significant change, ask:

1. Does it preserve a clean, deterministic signal path?
2. Does the module still survive the rack?
3. Does it reduce coupling and simplify ownership?
4. Is it visible and understandable from the panel?
5. Can another developer understand it six months from now?
6. Does it align with these principles?

If several answers are "no", redesign before merging.

## Coding-agent rules

These principles take precedence over implementation convenience. When
documentation and code disagree, fix the code if the documentation is right,
or update the documentation if the design deliberately evolved. Don't invent
principles without updating this document. Constitutional review findings cite
the principle number and a concrete failure mode.
