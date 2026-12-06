# pico-cloud — Design Context

This file captures the intent and constraints that led to the project so future work stays aligned.

## Origin

The goal is a system that does word processing, data analysis, structured data work, and reporting with extreme efficiency (high power per line of code / minimal machinery). Not conventional GUI office software, and not a featureful embedded database that sits on top of an OS and filesystem.

It should cover as many office-suite / data tasks as possible (documents, calculation, tables, reports, notes, analysis) while remaining freestanding and minimal from the lowest hardware level upward.

## Key influences and ranking of efficiency

1. Array languages (APL, J, q/kdb+, BQN) — highest density for pure data work.
2. Emacs + Org-mode — best existing environment for mixed prose + data analysis + reports.
3. Acme / Plan 9-style text environments.
4. Classic Forth block systems and literate Forth ideas.
5. CollapseOS and Dusk OS — modern freestanding Forth systems that already use blocks and prioritize simplicity and self-hosting.

## Design direction

A Forth-native analogue of Org-mode:

- Blocks (classic 1 KB units) and the dictionary are the primary structure.
- A “heading” or section is a named block or range of blocks with a parent link, created by words rather than parsed markup.
- Data (fixed-layout records or simple KV) and prose live in the same block space.
- Scanning, filtering, aggregation, and report generation are ordinary Forth words that walk blocks.
- The REPL is the interface. Export/report is just another word.
- The system should be able to grow by defining new words against its own blocks.

## Portability requirements

- Core must run against a standard blocks file on a host Forth (Gforth is the reference).
- Same block image must be usable on CollapseOS and Dusk OS (POSIX VM, usermode, or bare metal / emulator).
- Prefer standard BLOCK word set + core Forth so the vocabulary transfers with minimal change.
- Host-only conveniences (pretty printing, unpack/pack helpers) live in a separate vocabulary.

## Minimum viable features

- Block header layout (type byte, parent block number, name).
- Words: create section/node, list/show, scan range, simple sum/filter, text dump or basic report.
- Example blocks demonstrating a small document + a small data set + a report word.
- Clear instructions for packing/unpacking and loading under Gforth, Dusk, and CollapseOS.

## Non-goals (for the prototype)

- Full Org-mode feature parity.
- GUI.
- Complex indexing or secondary data structures beyond what can be expressed with blocks and a few words.
- Dependency on a modern OS filesystem or external runtime at target runtime.

## Next steps

1. Define the exact block header layout and a few loader words.
2. Implement the core vocabulary in a form that can be loaded from blocks.
3. Create a small test/example block image.
4. Document the Gforth → Dusk/CollapseOS transfer path.
5. Iterate on the word set based on real use for notes, simple records, and reports.
