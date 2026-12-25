# ArchiveOrderReceipt v1.0

[配布ZIPをダウンロード](./ArchiveOrderReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Free, offline, read-only static archive order review CLI for a bounded ELF64/GNU ar subset. Detect missing or retargeted strong symbols, test selected movable archive slots, and produce a digest-bound GNU ld response file for the best complete provider-preserving order. It does not run a linker, execute objects, extract members to disk, or change source files.

## Why

A build can reorder its explicit static libraries while retaining the same exact object bytes. GNU ld normally searches an archive at its command-line position, extracting members to resolve outstanding strong references. Later archives may introduce new requirements that an earlier archive could have satisfied but will not be searched again. Competing symbol providers in different archives may also change which implementation is selected. Unlike a final executable link, partial link ld -r can succeed and still contain unresolved symbols.

In a real self-authored data-object probe, root references a; libA provides a and references b; libB provides b. Order A,B is closed, order B,A returns successfully from ld -r but leaves b undefined. With two different libA/libB members defining a, their order determines the selected member. With libA providing a and libB providing a and b, requesting both a and b can cause duplicate definitions in A,B but not B,A. These are specific observed native outcomes.

The GNU ld --start-group feature can revisit archives; our test confirms it can close a synthetic cyclic dependency. This tool deliberately models the different, once-per-archive ordinary explicit order workflow. It does not silently introduce groups, duplicate archives, force-load members, change flags or claim final-link success.

Our contribution: read the actual ELF relocatable symbol tables and GNU archive index, check index/member agreement, record exact file/member hashes and suppliers, compare baseline/candidate unresolved and duplicate states, exhaustively search only explicitly movable final slots, minimize adjacent-swap distance, and emit reproducible response file and recheckable receipt. This is static archive selection, not dynamic library search.

Official references:
- GNU ld 2.44 options (archive positioning and --start-group): https://sourceware.org/binutils/docs-2.44/ld/Options.html
- GNU ar command line and deterministic symbol index: https://sourceware.org/binutils/docs/binutils/ar-cmdline.html
- ELF gABI symbol table semantics (strong, weak, undefined, common): https://refspecs.linuxfoundation.org/elf/gabi4+/ch4.symtab.html

## Run

Python 3.12+ standard library only. The main application calls no external tools. Input is a directory of explicitly named regular ELF64 .o objects and regular indexed GNU ar .a archives.

    python archiveorder.py inspect examples/chain_reorder/bundle examples/chain_reorder/request.json
    python archiveorder.py plan examples/chain_reorder/bundle examples/chain_reorder/contract.json
    python archiveorder.py emit examples/chain_reorder/bundle examples/chain_reorder/contract.json reviewed
    python archiveorder.py verify examples/chain_reorder/bundle reviewed/replay.rsp reviewed/receipt.json

To test with native GNU ld on a controlled copy, change directory to the exact bundle and explicitly choose a fresh output:

    cd examples/chain_reorder/bundle
    ld -r -o new-linked.o @../../../reviewed/replay.rsp
    nm -u new-linked.o

This native command writes a new relocatable object; choose a new name to avoid replacing data. Do not execute it. Use the response file only with the exact verified input files and ordinary GNU ld partial-link configuration. For example, nm -u should show no undefined symbols in this supported example. Actual build flags, architecture or environment outside the profile need independent review.

Inventory request JSON:

    {
      "format":"archiveorder.inventory",
      "version":1,
      "roots":["root.o"],
      "archives":["libA.a","libB.a"]
    }

Inspect returns file hashes and sizes, member SHA-256, defined strong globals and undefined globals. Build the contract using the inventory hashes and your intended protected symbols. Sample placeholder format:

    {
      "format":"archiveorder.contract",
      "version":1,
      "roots":[{"file":"root.o","sha256":"<root digest>"}],
      "archives":[{"file":"libA.a","sha256":"<archive A digest>"},
                  {"file":"libB.a","sha256":"<archive B digest>"}],
      "baseline_order":["libA.a","libB.a"],
      "candidate_order":["libB.a","libA.a"],
      "movable":["libA.a","libB.a"],
      "protect":["a","b"]
    }

Both archive lists must be permutations of every named archive. Roots are explicitly ordered and precede all archives; their bytes and order are fixed. Root and archive names, actual binary file hashes and member hashes are checked, not deduced from command text, paths or external packages. Names are simple ASCII names without directory components or leading hyphens; only explicit .o and .a files, no symlink or special file. Inventory remembers exact root/file identities. Protect nonempty list of strong symbol names whose baseline providers must be retained, including exact archive/member identity and SHA. An unresolved baseline, a baseline conflict, or a protected symbol that has no selected baseline provider holds the whole plan; unrecognized symbols are invalid.

Movable is an explicit set of at most six archives. Only their existing candidate slots may be permuted; all other final slot positions must stay fixed. Empty list evaluates the candidate as-is. The search tries every allowed final permutation, requires no remaining undefined names or extracted duplicate strong definitions, and preserves every selected baseline provider. Among feasible orders minimize inversion distance from candidate (equivalently minimum adjacent transpositions between complete orderings without constraints on intermediate states); if equal, lexicographic order of archive names. Fixed slots are a final-order constraint only. This is not a cost estimate for actual build edits or link latency.

Report includes baseline and candidate providers, unresolved symbols, detected duplicate definitions, simulator included members, protection comparison and search counts. Selected plan additionally lists changed providers relative to candidate, including unprotected changes; review those effects. Included sequence is the simulator's deterministic scan order; native verification checks extracted set and suppliers, not exact extraction trace order. A duplicate state may be partial because the model stops at first detection; it is never eligible for a plan.

Plan returns 0 when ready, 2 on hold (JSON report on stdout). Emit produces a new folder only if ready: plan.json, replay.rsp (root then chosen archive names, one per line), receipt.json (contract, selected order and SHA of response and plan). No binary outputs are created. Verify re-reads the exact bundle, repeats the complete finite search and accepts only an identical response file and receipt. Existing destinations are refused; abrupt interruption may leave partial newly-created output. Invalid/malformed/unsupported input or I/O error exits 2 with a short stderr refusal. SHA-256 checks consistency, not authenticity or signatures. File/symbol inventories could themselves be confidential; keep real reports private. All bundled examples and tests are self-authored fictional data or C objects. Do not link untrusted archives outside a controlled environment.

## Supported profile

- ELF64 little-endian x86-64 ET_REL, ordinary SHT_SYMTAB, default-visibility strong global NOTYPE/OBJECT/FUNC names in restricted ASCII syntax, undefined globals with actual relocation references, ordinary allocated PROGBITS/NOBITS definitions. Bounded ordinary x86-64 RELA types 64, PC32, PLT32, 32, 32S, PC64. Nonallocated merge/string metadata (e.g. GCC comments) permitted; allocated merge pools excluded.
- GNU regular archive with first 32-bit symbol index (/), simple and GNU long member names, every member contains at least one supported strong definition. Member names unique within archive; definitions unique within each archive; duplicates across archives permitted and modeled if actually extracted. No thin archives, 64-bit/BSD index variant, duplicate member names, missing or stale index.
- 1–4 roots, 1–8 archives, <=6 movable, <=256 objects total and <=4,096 global symbol occurrences (including definitions/references), max object 1 MiB, archive 16 MiB, total 32 MiB, section count 128 and symbol table entry count 512 per object, JSON control 8 MiB.
- No weak/common/absolute globals, hidden/protected visibility, COMDAT/groups/LTO/LLVM bitcode, TLS, nonordinary relocations/section kinds, linking scripts, archive repeats/group/whole-archive, dynamic libraries, symbol wrapping, linker plugin, implicit system libraries, or alternate architectures. This is a restricted symbol-selection audit and not a full ELF validator or relocation evaluator; invalid relocation semantics, layout, overflow or other aspects of actual native linking are not certified. No concurrent modifications to inputs. No final executable construction, running user code, linking sandbox security guarantee or complete compiler/linker compatibility claim.

## Verification

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

Move examples aside before generating again; examples refuse reused case directories. The oracle uses already-installed GNU assembler/ar/nm/ld 2.44 and GCC 14-series compiler on synthetic source only. Neither generated functions nor generated object files were executed. For each of Python 3.12.16 and 3.13.5: 96 contracts; 47 ready, 35 baseline held and 14 no feasible order. 557 parsed objects, 1,109 global symbol observations, 301 actual ar listings/index reads, 561 object nm reads, 48 actual C compiles, 814 searched orders checked with independent BFS distance and actual linker (889 native ld runs across unique observed orders; 275 closed/590 unresolved with successful partial link/24 duplicate errors), 865 linked nm reads, 47 response-file ld runs, one out-of-profile group probe. 33 changed ready orders, 26 protected providers restored, total selected inversion distance 64. Additional 59 public CLI calls and actual unsupported ELF/archive controls, digest/refusal/boundary checks. 18 fully reproducible synthetic examples include source and binaries. Native-linked objects were not executed. No real software packages, final link, alternate platform, actual performance, or unsupported ELF variants validated.

MIT License. No affiliation with GNU or GCC.
