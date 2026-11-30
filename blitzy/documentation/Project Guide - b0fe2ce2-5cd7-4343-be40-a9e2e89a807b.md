# 1. Executive Summary

This guide records what `Welocme.js` delivers, what was exercised to prove it, and what remains open.

## 1.1 Project Overview

`Welocme.js` is a single Python source file at the repository root — Python inside a `.js`-named file, which is the required spelling and extension. Run by the Python interpreter it writes `Welcome to Blitzy` to standard output and exits 0: no imports, arguments, configuration, dependency, service, endpoint or interface.

Its user is a developer who clones the repository and runs one command; it works from a bare checkout with nothing to install.

## 1.2 Completion Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Completion — 77% Complete
    "Completed Work (8.5h)" : 8.5
    "Remaining Work (2.5h)" : 2.5
```

| Metric | Hours |
|--------|-------|
| Total Hours | 11.0 |
| Completed Hours (Baseline: Human with agentic-assist) | 8.5 |
| Remaining Hours | 2.5 |

Completion = 8.5 ÷ 11.0 = **77%** over the 22 requirements in scope: 20 complete, 2 partial — Python-3 minor coverage (3.12.3 and 3.13.18 agree; a third minor untested) and cross-platform portability (Linux proven, no non-Linux platform exercised).

## 1.3 Key Accomplishments

- Greeting delivered: `python Welocme.js` writes exactly `Welcome to Blitzy` — 18 bytes, empty stderr, exit 0 (`Welocme.js:1`).
- Source is the statement alone: no shebang, docstring, comment, import or second output (27 bytes).
- Byte-identical output on CPython 3.12.3 and 3.13.18, to a file, a pipe and a merged stream.
- Zero setup: a directory holding only the file runs it, with no manifest or install step.
- Nothing external read: 16 argument forms, closed stdin and stripped environments all give 18 bytes.
- Location independent: absolute, relative, symlinked, spaced and read-only paths behave identically.
- Deterministic: five sequential and ten simultaneous runs collapse to one output hash.
- No side effects: no write-opens, sockets or subprocesses; the tree is byte-identical afterwards.

## 1.4 Critical Unresolved Issues

Four items remain open against those 22 requirements: three gaps totalling 2.5 hours and one scope decision. None blocks running the script today.

| Issue | Impact | Owner | ETA |
|-------|--------|-------|-----|
| Cross-platform terminator never exercised: Windows and macOS not run | A Windows consumer sees CRLF rather than the verified LF, so the portability claim rests on Linux evidence | Project owner | 1.5h |
| A third Python 3 minor never exercised (only 3.12.3 and 3.13.18) | Compatibility beyond the two verified minors is unproven | Project owner | 0.5h |
| File- and socket-free execution evidenced by Python audit hooks, not a kernel trace (no tracer on the host) | Confirmatory gap only: zero write-opens and zero socket events, with a working negative control | Project owner | 0.5h |
| No automated regression gate: no test framework, linter or pipeline in the tree | A later edit to the literal or the path fails silently until someone runs the command by hand | Product owner | Decision, no delivery hours (outside this work's scope) |

## 1.5 Access Issues

| System/Resource | Type of Access | Issue Description | Resolution Status | Owner |
|-----------------|----------------|-------------------|-------------------|-------|
| Kernel syscall tracing (`strace`/`ltrace`/`bpftrace`) | Host tooling | No tracer is installed, so file and socket activity cannot be observed at kernel level | Worked around — audit hooks recorded zero write-opens and zero socket/subprocess events, validated by a control that fires three | Project owner |
| Network-namespace isolation (`unshare -n`) | Host capability (`CAP_SYS_ADMIN`) | Namespace creation is refused, so a network-less invocation cannot be staged | Worked around — network independence evidenced through audit hooks with a working negative control | Project owner |
| The system's bare `python3.14` interpreter (3.14.4) | Interpreter binary | Every start writes a `distutils-precedence.pth` traceback to stderr for *any* Python program, which would falsify the empty-stderr check | Excluded by design — all runs use `python`/`python3` (3.13.18) and `python3.12` (3.12.3) | Project owner |
| Continuous integration | Repository service | No pipeline is configured for this repository, so no automated gate result exists for the delivered commit | Open — accepted as a scope decision recorded in 1.4 | Product owner |

## 1.6 Recommended Next Steps

1. [High] Run the Section 9 acceptance command on every platform you support and record each terminator (1.5h).
2. [Medium] Decide how future edits are gated: pin the interpreter and run the acceptance check per change.
3. [Medium] Keep the file name and the `python Welocme.js` invocation as fixed; a rename is breaking.
4. [Low] Run the same command on a third Python 3 minor, such as 3.11 (0.5h).
5. [Low] Close the file-and-socket claim with a kernel trace where a tracer exists (0.5h).

# 2. Project Hours Breakdown

Hours are scoped to the requirements this work was set and to the path to production for them. The script has no deployment host, packaging target or pipeline in scope, so the acceptance run *is* the definition of done; the residual work is confirming the portability and compatibility claims on the environments you intend to ship to.

## 2.1 Completed Work Detail

| Component | Hours | Description |
|-----------|-------|-------------|
| Greeting source and deliverable shape | 1.0 | The single statement `print("Welcome to Blitzy")` in `Welocme.js` at the repository root, its exact literal, its ASCII/LF byte shape (27 bytes, one trailing newline) and the absence of a shebang or executable bit. Covers the language, output and naming requirements. |
| Static compliance and scope verification | 2.0 | Value-by-value comparison of the code and the tree against the requirement set (128 specification statements), element counts, 21 declined-artefact probes across manifests, test suites, CI, containers, environment templates, documentation and lint/type configuration, comment/docstring and TODO sweeps, and a compile-only syntax gate. |
| Runtime acceptance and cross-minor output fidelity | 2.0 | The documented acceptance command exercised byte-for-byte on CPython 3.12.3 and 3.13.18: 18 bytes on stdout, empty stderr, exit 0, plus byte shape through a pipe, a merged stream, `/dev/null`, a full device and a terminal. |
| Execution-context, isolation, repetition and concurrency matrices | 2.5 | Sixteen argument forms, five stdin forms, eleven environment forms including the supplied `Test1`, eleven path and working-directory forms, isolated and optimised interpreter modes, five sequential and ten concurrent runs, and a clean-room copy of the file run on its own. |
| Side-effect and integration-absence verification | 1.0 | Python audit-hook harnesses recording write-mode opens, socket and subprocess events, validated by a negative control, plus tree-delta checks after every run and confirmation that the pre-existing `README.md` is byte-unchanged. |
| **Total** | **8.5** | Matches Completed Hours in 1.2. |

## 2.2 Remaining Work Detail

| Category | Hours | Priority |
|----------|-------|----------|
| Non-Linux platform acceptance — run the greeting on a Windows text-mode console and on macOS, and record the CRLF rendering as the sanctioned difference (portability requirement, verified only on Linux) | 1.5 | Medium |
| Third Python 3 minor acceptance — run the documented command on a third minor such as 3.11 and record it beside 3.12.3 and 3.13.18 (cross-minor stability requirement, two minors verified) | 0.5 | Low |
| Kernel-level syscall confirmation — repeat one run under a tracer on a host that has one, replacing audit-hook evidence with kernel evidence for the zero file-and-socket claim | 0.5 | Low |
| **Total** | **2.5** | Matches Remaining Hours in 1.2 and the remaining slice in Section 7. |

These three items are the whole of what is outstanding. Every other requirement is delivered and verified; the absent manifest, test suite, linter and pipeline are deliberate scope decisions rather than unpaid work, and no dependency, service, migration or environment variable is needed to run the script.

# 3. Test Results

The rubric is the documented acceptance run itself: the scope ships no test framework, so every case below is a CPython process invocation (or a byte-level inspection of its output), compared against an independently constructed `Welcome to Blitzy\n` reference.

| Area / Category | Framework | Tests | Passed | Failed | Coverage | What This Proves |
|-----------------|-----------|-------|--------|--------|----------|------------------|
| Acceptance output, stderr and exit status | CPython 3.12.3 / 3.13.18 process invocation (no framework configured) | 111 | 111 | 0 | n/a — no coverage tool configured | The documented command prints exactly the greeting, writes nothing to stderr and exits 0 |
| Output byte shape across destinations (file, pipe, merged stream, `/dev/null`, full device, terminal) | Same | 21 | 21 | 0 | n/a | One LF terminator and no CR in every destination; the only differences come from the terminal driver and a full device, which affect any Python program |
| Argument independence (16 forms, `--help`, `-h`, `--version`, empty, unknown, 100 KB, 50 args) | Same | 29 | 29 | 0 | n/a | No argument is read, so no usage text, error path or status change exists |
| Stdin and environment independence, including the supplied `Test1` | Same | 28 | 28 | 0 | n/a | Nothing is read from stdin or the environment; output is identical with variables set, empty, unset or the environment stripped |
| Path, working directory and zero-setup | Same | 22 | 22 | 0 | n/a | The file runs from a directory holding nothing else, and from relative, absolute, symlinked, spaced and non-ASCII paths |
| Isolated and interpreter-mode execution (`-I`, `-S`, `-B`, `-OO`, `-u`, `-E`, `-s`) | Same | 12 | 12 | 0 | n/a | No site-packages, environment or user configuration is needed to produce the greeting |
| Repetition, concurrency and side-effect freedom | Same | 24 | 24 | 0 | n/a | Output is deterministic under repetition and parallel runs, and the tree is byte-identical afterwards |
| Requirement coverage of the scoped set | Static mapping to file bytes, commit and runtime observation | 22 | 22 | 0 | 22/22 requirements | Every requirement in scope is traceable to delivered code and an observed behaviour |

391 cases were executed in total across the verification runs and an independent re-run: 389 passed, 0 failed, and 2 were blocked — network-namespace isolation is unavailable on the host, so network independence was established through audit hooks with a working negative control instead. Rows count the cases that exercised each area in the pass that covered it most deeply; passes overlapped, so the rows sum to fewer than the total.

**Not Covered**

- **Windows and macOS are untested.** The greeting and its terminator were proven on Linux only. Before release, run the Section 9 acceptance command on each platform you support and confirm 18 bytes, empty stderr and exit 0 — on Windows, expect the text-mode console to render CRLF.
- **A third Python 3 minor is untested.** Only 3.12.3 and 3.13.18 were run; the host's 3.14 interpreter is unusable because it writes a `distutils-precedence.pth` traceback to stderr for any Python program, so it was excluded rather than counted as a stderr failure of this script.
- **No kernel-level trace exists.** Absence of file writes and socket activity rests on Python audit hooks plus a negative control, not on `strace`, because no tracer is installed.
- **Nothing re-runs on change.** No test framework, linter or pipeline is configured, so a later edit to the literal or the file path is caught only by repeating the acceptance command by hand.

# 4. Runtime Validation & UI Verification

- ✅ Acceptance run on CPython 3.13.18 (`python`, `python3`): 18 bytes on stdout, 0 bytes on stderr, exit status 0.
- ✅ The same command on CPython 3.12.3 (`python3.12`): byte-identical output, so both minors agree exactly.
- ✅ Zero-setup clean room holding only `Welocme.js`: same 18 bytes, and the directory gains no other file.
- ✅ Absolute path from a foreign directory, a symlinked path, spaced and non-ASCII directory names, a read-only directory and a deleted working directory: all identical.
- ✅ Sixteen argument forms, closed, 1 MB and FIFO-held stdin, and an environment set, empty, unset or fully stripped: all identical, with the supplied variable's value never echoed.
- ✅ Isolated mode (`python -I`, `python -S`) and optimised modes: identical output; the process needs no site-packages or user configuration.
- ✅ Five sequential and ten simultaneous runs: one output hash, no interleaving, no hang (about 16 ms per run).
- ⚠ `./Welocme.js` without naming the interpreter: exit 126 — expected, since the file carries no shebang and no executable bit by design.
- ⚠ Writing to a full device or into an early-closed pipe: exit 120 with interpreter stderr, reproduced verbatim by a `python -c` control, so it is CPython's behaviour rather than the script's.
- ❌ Never exercised at runtime: any non-Linux platform, a third Python 3 minor, and kernel-level tracing. No UI, service, endpoint or external integration exists to drive — the program's only observable I/O is the 18 bytes on stdout, and audit hooks confirmed zero write-opens and zero socket or subprocess events.

# 5. Compliance & Quality Review

Compliance is assessed against the requirement set this work was given and the engineering benchmarks that apply to a single-file program: functional completeness, code shape, dependency and environment hygiene, byte-level output standards, repository hygiene, scope discipline, security posture and readability.

## 5.1 Compliance Matrix

| Deliverable | Benchmark | Status | Progress |
|-------------|-----------|--------|----------|
| Greeting source `Welocme.js` | Functional completeness — Python source that prints the required line | ✅ Pass | 100% |
| Statement shape and simplicity | Code-quality standard — one statement, no abstraction, no forbidden construct | ✅ Pass | 100% |
| Output and exit behaviour | Behavioural acceptance — exact literal, one newline, empty stderr, exit 0 | ✅ Pass | 100% |
| Zero-dependency setup | Dependency and environment hygiene — no manifest, import, install step or environment value | ✅ Pass | 100% |
| File byte hygiene | Encoding and line-ending standard — ASCII, LF, one trailing newline, no BOM, no trailing whitespace | ✅ Pass | 100% |
| Repository hygiene | Pre-existing content left exactly as it was | ✅ Pass | 100% (`README.md` blob unchanged) |
| Scope discipline | Declined artefacts absent — no test suite, pipeline, container, environment template, docs tree or lint configuration | ✅ Pass | 100% |
| Python 3 compatibility | Cross-minor stability | ⚠ Partial | 80% — two minors verified, a third not run |
| Platform portability | Same text and one terminator on any platform | ⚠ Partial | 65% — Linux proven, no non-Linux platform exercised |
| Security posture | No secrets, no input surface, no dangerous sink | ✅ Pass | 100% |
| Readability | One statement, verifiable without tracing control flow | ✅ Pass | 100% |
| Regression protection | Automated verification of the behaviour | ⚠ Gap — accepted by scope | 0% — verified manually, nothing re-runs on change |

## 5.2 AAP & Rule Divergences and Gaps

**No divergences from the Agent Action Plan or user rules were identified.** The basis for that conclusion, item by item:

- **No user rules exist for this work.** No rule set was issued with the request, so nothing about naming, required components or additional files could be contravened, and no rule-driven change is owed.
- **The naming and invocation are prescribed, not shortcuts.** The misspelled `Welocme` spelling, the `.js` extension over Python contents, the absent shebang and the absent executable bit are each required by the specification; no corrected-name variant, `.py` twin or in-file note exists, because adding one would itself be the departure.
- **Every absent artefact is deliberately declined.** No manifest, lock file, test suite, pipeline, container definition, environment template, documentation tree or lint/format/type configuration exists anywhere in the tree. Adding any of them would exceed the scope rather than complete it.
- **The two size figures agree with the specification from both directions.** The source is 27 bytes — the 26-character statement plus one trailing LF — and the acceptance measure is 18 bytes on stdout, the greeting plus its terminator. Both are what was asked for; trimming the literal to change a file size would break the required output.
- **The accepted non-failures are documented and untouched.** An unwritable stdout produces an interpreter error and a non-zero status, and Windows text-mode redirection renders CRLF. A defensive handler or a buffered write would have broken the one-statement rule, so neither was added, which is the required behaviour rather than an omission.

Nothing in this project departed from what was agreed, so no waiver or human decision is needed to close a divergence. What remains open is verification coverage, recorded in 1.4 and priced in 2.2.

# 6. Risk Assessment

| Risk | Category | Severity | Probability | Mitigation | Status |
|------|----------|----------|-------------|------------|--------|
| Nothing re-runs the behaviour automatically: a later edit to the greeting literal or the path is silent until someone runs the command by hand | Technical | Medium | Medium | Pin an interpreter and run the three-line acceptance check from Section 9 wherever changes are reviewed | Open |
| A Windows or macOS consumer sees a different terminator (CRLF in text mode) than the LF that was verified | Technical | Low | Medium if shipped there | Run the acceptance command on each target platform before release (2.2) | Open |
| A "correction" of the misspelled name, or a `.py` twin, breaks the documented path and anything scripted against it | Technical | Low | Medium | Treat the file name and the `python Welocme.js` invocation as fixed; a rename is a breaking change | Open |
| Extension-keyed tooling (linters, runners, bundlers) skips or miscategorises a Python file named `.js` | Integration | Medium | Medium | Always name the interpreter explicitly; never rely on the suffix to select a runtime | Open |
| `./Welocme.js` is attempted directly and fails with exit 126 | Operational | Low | High | Document the invocation (Section 9) and keep the executable bit off, as the scope requires | Accepted |
| A full device or an early-closing reader yields exit 120 with interpreter stderr, which a naive gate reads as a failure | Operational | Low | Medium | Do not terminate a pipeline with this command; treat a non-zero exit as environmental and re-run | Accepted |
| An unrelated interpreter with a broken `.pth` file pollutes stderr for any Python program, misattributing noise to this script | Operational | Low | Medium | Pin the interpreter version used by any gate; use `python`/`python3` 3.13.18 or `python3.12` | Open |
| A third Python 3 minor or a non-Linux platform behaves differently in a way the two verified environments cannot reveal | Technical | Low | Low | Run the documented acceptance command on each environment you intend to support (2.2) | Open |

No security risk is carried forward: the program reads no argument, stdin, file or environment value, imports nothing, holds no secret and writes one compile-time constant to stdout, so there is no attacker-reachable surface. If a future change introduces input, this assessment must be repeated.

# 7. Visual Project Status

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'pie1': '#5B39F3', 'pie2': '#FFFFFF', 'pieStrokeColor': '#B23AF2', 'pieOuterStrokeColor': '#B23AF2'}}}%%
pie title Project Hours Breakdown
    "Completed Work (8.5h)" : 8.5
    "Remaining Work (2.5h)" : 2.5
```

**Remaining work by category** — the 2.5 hours above, split by the task that closes it:

| Category | Hours | Share of remaining |
|----------|-------|--------------------|
| Non-Linux platform acceptance | 1.5 | 60% |
| Third Python 3 minor acceptance | 0.5 | 20% |
| Kernel-level syscall confirmation | 0.5 | 20% |
| **Total** | **2.5** | **100%** |

**Priority distribution** — one Medium task (1.5h, 60%) and two Low tasks (1.0h, 40%); no High-priority work remains, because nothing outstanding blocks running the script.

# 8. Summary & Recommendations

The project delivered exactly what was asked for: a single Python source file at the repository root, `Welocme.js`, whose one statement prints `Welcome to Blitzy`. It was verified first-hand rather than assumed — the documented command produces 18 bytes on stdout, nothing on stderr and exit status 0, byte-identically on CPython 3.12.3 and 3.13.18, to a file, a pipe and a merged stream. The source is 27 bytes: the specified statement plus one trailing newline, with no shebang, docstring, comment, import, second output or blank line.

The behaviour holds under conditions a greeting script is likely to meet. Sixteen argument forms, closed, streamed and blocking stdin, and environments that are set, empty, unset or fully stripped all yield the same 18 bytes. So do a clean-room directory containing only the file, a foreign working directory, a symlink, spaced and non-ASCII paths, a read-only directory and isolated interpreter mode. Five sequential and ten simultaneous runs collapse to one output hash, and audit hooks recorded no file opened for writing, no socket and no subprocess, leaving the repository byte-identical.

**AAP-scoped completion is 77%** — 8.5 hours of the 11.0 the work was scoped to. The remaining 2.5 hours do not touch the delivered code: they confirm claims the two verified environments cannot settle. The critical path to full sign-off is a single Medium task — running the acceptance command on each platform you intend to support and recording the terminator it produces (1.5h) — followed by two Low tasks: a third Python 3 minor (0.5h) and one kernel-level trace to replace audit-hook evidence (0.5h).

| Success metric | Target | Observed |
|----------------|--------|----------|
| Stdout of the documented command | `Welcome to Blitzy` + one LF (18 bytes) | 18 bytes, byte-identical to an independent reference |
| stderr | Empty | 0 bytes on every normal run, both minors |
| Exit status | 0 | 0 on every normal run, both minors |
| Dependencies to install | None | None — no manifest, import or install step |
| Side effects | None | No write-opens, sockets or subprocesses; tree unchanged |

**Production readiness: ready for the environment it was verified on.** The program is one builtin call writing a compile-time constant to stdout, with no dependency, build, configuration, secret, input surface, filesystem or network access, one exit path and ASCII/LF output with a single terminator. Two caveats belong in the release note rather than the code: the file must be invoked by naming the interpreter, so `./Welocme.js` and extension-keyed tooling will not run it; and because the scope ships no test framework or pipeline, the acceptance command in Section 9 is the only regression guard, so it should be run on every change and on every platform you ship to.

# 9. Development Guide

## System prerequisites

- **Python 3** — CPython 3.12 or newer. Verified on 3.12.3 and 3.13.18.
- **A POSIX-style shell** for the verification commands below (bash is assumed). On Windows, use PowerShell or WSL and adjust the redirection syntax.
- Nothing else. There is no package to install, no virtual environment to create, no service, port or database to start, and no environment variable to set.

```bash
python --version          # Python 3.13.18 (or any Python 3)
python3.12 --version      # Python 3.12.3, the second verified minor
```

## Getting the code and installing dependencies

```bash
git clone <repository-url>
cd <repository-directory>
ls -l Welocme.js          # -rw-r--r-- ... 27 Welocme.js
```

There is no install step: no manifest, lock file or virtual environment exists, and the file imports nothing. Cloning — or simply copying `Welocme.js` — is the whole setup.

## Running the program

```bash
python Welocme.js
```

Expected output, exactly:

```text
Welcome to Blitzy
```

The interpreter must be named explicitly. `./Welocme.js` fails with `Permission denied` (exit 126) because the file has no shebang and no executable bit, and a JavaScript runtime rejects it with a `SyntaxError` — the contents are Python.

## Verifying the run byte for byte

```bash
mkdir -p ../welocme-check
python Welocme.js > ../welocme-check/out.log 2> ../welocme-check/err.log; echo "exit=$?"
od -c ../welocme-check/out.log
wc -c ../welocme-check/out.log ../welocme-check/err.log
```

Expected: `exit=0`, a hex dump ending `y \n` at offset `0000022`, `18` bytes on stdout and `0` bytes on stderr. Confirm against an independently written reference:

```bash
printf 'Welcome to Blitzy\n' > ../welocme-check/expected.txt
cmp ../welocme-check/expected.txt ../welocme-check/out.log && echo IDENTICAL
```

## Checking syntax without executing

```bash
python -c "import ast; ast.parse(open('Welocme.js').read()); print('syntax OK')"
```

## Proving zero setup and path independence

```bash
mkdir -p ../welocme-check/cleanroom && cp Welocme.js ../welocme-check/cleanroom/
( cd ../welocme-check/cleanroom && python Welocme.js )     # a directory holding only the file
( cd / && python "$OLDPWD/Welocme.js" )                     # absolute path from a foreign directory
env -i "$(command -v python)" Welocme.js                    # environment stripped to nothing
```

Each of these prints the greeting and exits 0.

## Example usage

Capturing the line, counting it, or feeding it to another process all work without modification:

```bash
python Welocme.js | wc -c                 # 18
python Welocme.js | od -An -tx1           # 57 65 6c 63 6f 6d 65 20 74 6f 20 42 6c 69 74 7a 79 0a
python3.12 Welocme.js | od -c             # identical bytes on the second minor
```

## Troubleshooting

| Symptom | Cause | Resolution |
|---------|-------|------------|
| `Permission denied`, exit 126 when running `./Welocme.js` | No shebang and no executable bit, by design | Run `python Welocme.js` |
| `Exception ignored on flushing sys.stdout: OSError: [Errno 28] No space left on device`, exit 120 | The device stdout was redirected to is full | Write to a normal file or a terminal; this is the interpreter's own exit behaviour |
| `BrokenPipeError`, exit 120 | The reader closed the pipe immediately (for example `| head -0`) | Do not terminate a pipeline with this command |
| A traceback on stderr naming `distutils-precedence.pth` | The chosen interpreter is misconfigured and writes that traceback for *any* Python program | Use `python`/`python3` (3.13.18) or `python3.12` |
| The output shows `\r\n` | A terminal or Windows text mode translates the line ending on display | Verify bytes from a redirected file rather than a terminal |
| `SyntaxError` from `node` | The file is Python despite its `.js` name | Run it with the Python interpreter |
| Output is not the expected 18 bytes | The literal in the file changed | Inspect it with `od -c Welocme.js` and restore the single statement |

# 10. Appendices

## A. Command Reference

| Command | Purpose | Expected result |
|---------|---------|-----------------|
| `python Welocme.js` | Run the deliverable | `Welcome to Blitzy`, exit 0 |
| `python3.12 Welocme.js` | Run on the second verified minor | Byte-identical output, exit 0 |
| `python Welocme.js \| wc -c` | Count output bytes | `18` |
| `python Welocme.js \| od -c` | Inspect the output bytes | `Welcome to Blitzy\n` ending at offset `0000022` |
| `python Welocme.js > out.log 2> err.log; echo $?` | Capture both streams and the status | `0`, `18` bytes out, `0` bytes err |
| `cmp expected.txt out.log` | Byte-compare against a reference | No output on success (`IDENTICAL` when wrapped in `&& echo`) |
| `python -c "import ast; ast.parse(open('Welocme.js').read())"` | Syntax check without executing | Silence, exit 0 |
| `od -c Welocme.js` | Inspect the source bytes | `p r i n t ( " W e l o c o m e   t o   B l i t z y " ) \n` |
| `git ls-files` | List tracked files | `README.md` and `Welocme.js` |

## B. Port Reference

None. The program binds no TCP or UDP port, starts no server, opens no socket and depends on no local service; audit hooks recorded zero socket and subprocess events. Nothing needs to be reserved when running or verifying it.

## C. Key File Locations

| Path | Role | Notes |
|------|------|-------|
| `Welocme.js` | The deliverable and the program's entry point | Repository root, 27 bytes, one line, 644 in the git index, Python source inside a `.js`-named file |
| `README.md` | Pre-existing repository read-me | 48 bytes, present before this work and left byte-identical; not part of the deliverable |

## D. Technology Versions

| Component | Version used | Notes |
|-----------|--------------|-------|
| CPython | 3.13.18 | Default `python` and `python3` on the verified host |
| CPython | 3.12.3 | Second verified minor; produces byte-identical output |
| Runtime dependencies | None | `print` is a builtin, so nothing is imported, pinned or installed |
| Build tooling | None | No build, bundler, transpiler or packaging step exists |

## E. Environment Variable Reference

The program reads no environment variable: there is no `os.environ` access, no `getenv` call and no configuration file. A variable named `Test1` was supplied with the project environment; it is never read, and its value appears nowhere in the code or in any captured output. Setting it, emptying it, unsetting it or stripping the entire environment leaves the output byte-identical.

## F. Developer Tools Guide

- **Choosing an interpreter.** `python`/`python3` and `python3.12` are the verified interpreters. An interpreter that writes a startup traceback to stderr — a broken `.pth` file in its site configuration — will pollute the stderr check for any Python program, so verify it with `python -c "print('control')"` before trusting a stderr measurement.
- **Byte inspection.** `od -c`, `od -An -tx1` and `wc -c` are the tools the acceptance evidence uses; `cmp` against a `printf`-constructed reference is the strongest check, because the reference is written independently of the program.
- **Static check.** `ast.parse` confirms the file is valid Python without executing it, which is useful where running code is undesirable.
- **Not present by design.** No linter, formatter, type checker, test runner or security scanner is configured; the acceptance command above is the whole gate.

## G. Glossary

| Term | Meaning here |
|------|--------------|
| CPython | The reference Python 3 interpreter; the only runtime that executes this file |
| stdout / stderr | The two output streams; the greeting goes to stdout, and stderr must stay empty |
| Exit status | The number the process returns to the shell; 0 means success |
| LF / CRLF | Line-feed (Unix) and carriage-return-plus-line-feed (Windows text mode) terminators |
| Byte-exact | Identical in every byte, length and terminator included |
| AST | Abstract syntax tree — the structure Python parses the source into; used here to prove one statement and zero imports |
| Audit hook | A Python mechanism that records events such as opening a file or creating a socket, used to show the program does neither |
| Isolated mode | `python -I`, which ignores environment variables and user site-packages |
