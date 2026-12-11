# Lessons learned: decompiling Akalabeth byte for byte

This repository rebuilds AK.EXE, Corey Roth's 1997/98 MS-DOS port of Akalabeth, identical to
the GOG file from C++ source, with the period tools (gcc 2.7.2.1 for DJGPP, binutils 2.8.1 and
2.7, Allegro 2.2) in a headless DOSBox. This file collects what that work taught: what carried
over from the sister projects, what was new, and what to do differently next time.

It is the "why". The how-to is elsewhere and is linked, not repeated:
- [MATCHING.md](MATCHING.md): how to write C++ that gcc 2.7.2.1 turns into the original bytes,
  with the evidence for every rule;
- [HANDOFF.md](HANDOFF.md), "Changing the source without breaking the match": the short list of
  rules for editing matched code;
- [PLAN.md](PLAN.md), section 1: the 14 lessons brought in from Ultima I-III and Ultima VI
  before the work started, and how each was expected to apply.

## 1. What carried over, and what mattered most

PLAN.md section 1 lists the lessons from U1, U2, U3 and U6. Three of them decided how fast this
went:

- **Find out what the code is before choosing a method** (PLAN lesson 2). Akalabeth is nothing
  like Ultima I-III: it is 32-bit protected-mode C++ inside a WDOSX wrapper, not 16-bit Lattice
  C or hand-written 8086 assembly. That made it the U1 path (match functions in the source
  language), and it meant most of the sisters' tools did not carry over (PLAN.md lists which).
- **Build the compile-and-compare loop before writing any C** (PLAN lesson 3).
  `tools/gxx.py` compiles one file in DOSBox in about 4 seconds and compares every function by
  its mangled name, so each change is checked at once.
- **Find the library code before cutting the program into modules** (PLAN lesson 4). Rebuilding
  Allegro 2.2 identical, and matching all 257 library objects, proved the compiler, its flags
  and the link before a line of game code was written. After that only the five `ak*.cc`
  files were left.

The rule behind all of them held throughout: only the real compiler decides, and the whole-file
match is checked after every change (PLAN lesson 1).

## 2. What was new here

- **An unstripped program is a huge head start.** The COFF inside the wrapper keeps its whole
  symbol table: 268 objects in link order, every name, every local label, and `-g` information
  for ak.cc. The link order, class layouts and function names were read off the file instead
  of guessed. Phases 0 to 4 and 7 (unpack, toolchain, libraries, all game code, the shipped
  file) were all done on 2026-11-13.
- **Two layers, two matches.** The real build is the COFF program (`build/AK.COF`); the file GOG
  ships is that program packed inside a WDOSX 0.97 wrapper dated 2002, a re-wrap done after the
  game. Matching the COFF first and the wrapper as a separate post-link step (`tools/postlink.py`
  with a Python port of WDOSX's packer) kept the two problems apart. The wrapper's bytes are
  copied from gamedata at build time and never committed.
- **Two assemblers in one program.** Allegro was built with binutils 2.7 and the game with 2.8.1.
  The only visible difference is the alignment filler (`8d 36` against `89 f6` for a 2-byte
  fill). A measured filler table (MATCHING.md) settled it. Check alignment relative to each
  object's start, not by absolute address.
- **The symbol table and debug information are part of the match.** Code alone was not enough:
  AK.COF is identical down to its 9382 symbols, ak.cc's debug types and its 316 line numbers.
  That turned many choices that are free in a code-only match into constraints (section 3).

## 3. What gcc 2.7.2.1 at -O0 records, and how it bit

At `-O0` the code follows the source closely, but gcc writes down more than the code. Each item
below was found the hard way; MATCHING.md has the detail.

- **State carries between functions.** The dead jumps before some epilogues depend on a gcc
  global (`current_function_return_value`) that is never reset between functions. A function's
  bytes can depend on the functions before it in the file. **Compile whole files in their
  original order**: a one-function probe can show a difference that the full file does not have.
- **Label numbers run across the whole file, headers included.** The order of `#include`s shows
  in the label numbers even when the code is identical. Adding or removing a `goto` label, a
  `case`, an `if`, a loop or an inline call renumbers everything after it. Unused labels must
  stay.
- **ak.cc's line numbers are in the binary.** Every statement must stay on its line, and code
  that shared a line in the original must share one in the source.
- **The order of label symbols gives away the order of case labels**, even when the code is the
  same. Only an in-order comparison of the symbol table catches it.
- **The source form shows through constant folding.** Where a constant ends up after gcc's
  reassociation tells whether the source was `a - 3 - b`, `a - b - 3` or `a - (b + 3)`.
  `rundungeon`'s trap damage turned out to be written in the Apple original's form.
- **Operand order, casts, `&` instead of `&&`, and empty then-parts** all show in the code.
  When only registers or operands swap, try the other order first.

## 4. Tool lessons

- **Make the comparison report the first real difference.** Calls to a file's own inline copies
  are pc-relative without relocations, so one size change earlier in the file moves all of them.
  `gxx.py` compares those calls by the name of their target, which keeps the reported first
  difference the real one.
- **Check in order what the binary stores in order.** `gxx.py`'s SYMBOLS check sorts by address
  and missed the case-label order; the DEBUG check, which compares the symbol table in order,
  found it.
- **Generate what is too big to type.** `tools/pseudo.py` turns -O0 code into pseudo code close
  to the source. `drawmonsters` (340 calls to `line()`) was generated from that output by a
  script and matched on the first compile.
- **Commit early.** A session that ended mid-write once left `tools/coff.py` as all zero bytes
  (HANDOFF.md, Conventions).

## 5. The readable pass

The readable pass (phase 5) changed no byte, because only what the binary does not record was
changed:
- names of locals, parameters and user labels in the four files built without `-g` (gcc numbers
  its labels `Ln` whatever the source calls them, and frame slots follow declaration order);
- `#define` constants in a separate header (`src/akdefs.h`), included by ak.cc on what was a blank
  line, so no statement moved;
- char literals for int literals in comparisons, and comments anywhere a line number allows.

What stayed fixed: everything ak.cc's debug information records (its locals' names, and the
classes in the headers, members and order included), method and class names (they are in the
mangled symbols), declaration order, and new types in any header ak.cc includes.

The pass itself was done by scoped, count-checked substitutions (each rename limited to one
function, literals left alone, the expected number of hits asserted), followed by a full
rebuild. Watch inline comments: a rename can leak into them.

## 6. What is still open, and what to do next time

- **Nothing is checked in play yet.** The mechanics and the 17 findings come from reading the
  code; HANDOFF.md, "Open work", lists the cheapest checks first. Next time, plan the in-play
  checks into the same phase as the write-up rather than after it.
- **The Apple II comparison is not done.** Where the port differs from Garriott's Applesoft
  original (the seeding of RND, the formulas, rounding, and whether bugs are his or the port's)
  is a finding in its own right.
- **Add to this file as work goes on**, the way MATCHING.md grows: a lesson belongs here when it
  would change how the next decompilation is planned.
