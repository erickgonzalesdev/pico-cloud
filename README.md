# pico-cloud

Minimal viable Forth-based system for structured text, data storage, manipulation, analysis, and reports.

Designed as a freestanding, block-oriented environment in the spirit of classic Forth (and systems like CollapseOS / Dusk OS). The goal is the highest possible power-to-code ratio for mixed document + data work, with the entire stack (from storage primitives to interactive words) as small as possible.

## Concept

- **Blocks** (1024-byte units) are the primary persistent structure.
- The **dictionary** and interactive loop are the interface. No separate GUI, no external runtime, no OS filesystem required at runtime.
- Prose, fixed-layout records, key-value data, executable words, and reports coexist in the same block space.
- Structure (sections, nesting, named ranges) is expressed with Forth words and simple block headers rather than markup parsers.

This is intentionally *not* a clone of Org-mode. It is an Org-mode-like capability set (structured text + computation + persistence + reports) implemented natively around Forth's strengths.

## Goals for the minimum viable prototype

1. Block header convention (type, parent pointer, name).
2. Words to create/link sections and nodes.
3. Simple record scanning and aggregation over block ranges.
4. Basic text dump / report generation.
5. Portable core that runs on:
   - Gforth (or any standard Forth with BLOCK) against a blocks file, for everyday development.
   - Dusk OS (POSIX VM / usermode) and CollapseOS (emulator / bare metal) using the same block image.

## Development approach

- Source of truth: a packed block image (and optionally an unpacked `blk.fs`-style text form).
- Iterate primarily in Gforth against the block file.
- Transfer the same image to Dusk OS or CollapseOS for target testing.
- Keep core words to standard BLOCK + core Forth so they transfer cleanly.

## Status

Early prototype / design exploration. No working code yet beyond this starting point.

See `CONTEXT.md` for design notes and conversation-derived requirements.
