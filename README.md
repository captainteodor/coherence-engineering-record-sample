# Coherence: engineering record sample

**A 3.5-million-line private codebase where every change carries its full reasoning, its proof and an independent review: available for non-exclusive licensing to AI labs under NDA. Contact: teodor@coherence-solutions.com**

This repository holds **no source code**. It is a small, verifiable sample of what the full codebase and its history contain.

## What Coherence is

A platform for regulated organisations: it connects what they say (laws, policies, contracts, promises to customers), what they do (processes, systems, controls) and what they record (logs, data), and shows where these disagree. It is used for compliance, risk and change planning.

## The codebase in numbers

Measured with [scc](https://github.com/boyter/scc) 4.1.0 and [jscpd](https://github.com/kucherenko/jscpd) 5.4.3 on a clean snapshot of `main` (1 December 2026). Vendored code, build output and datasets are excluded.

| Language | Files | Code lines |
|---|---:|---:|
| Python | 7,169 | 1,588,801 |
| TypeScript | 4,475 | 1,092,498 |
| JSON (fixtures, goldens, lockfiles; not authored) | 379 | 638,332 |
| JavaScript | 302 | 56,032 |
| HTML, Sass, CSS | 343 | 49,058 |
| Shell, SQL, YAML, other | 330 | 46,711 |
| **Total** | **12,998** | **3,471,432** |

- **Tests:** about 1.8 million physical lines, roughly half the codebase. They span unit, graph, rendered-UI and browser tests.
- **Duplication:** 7.7% (jscpd, 50-token minimum).
- **History:** 10,932 non-merge commits since March 2026, on one branch.
- **Stack:** Python services; an Angular front end; a NestJS gateway; Neo4j and Postgres; Docker.

## What is rare: recent changes are complete worked examples

The last 200 commit messages have a median of about 12,000 characters (half fall between about 9,000 and 17,000). Across the full history of about 11,000 commits the median is about 2,800, as the method matured. Each recent message states:

1. **The defect or requirement:** what was observed, where, and on which commit.
2. **The ruling:** the decision taken and who took it, with the options weighed where there were options.
3. **The change:** file by file.
4. **The proof:**
   - new tests that failed on the old code first (*red first*);
   - *swaps*: deliberately planted faults, each shown to turn its test red;
   - a census of every existing test the change could affect, all run.
5. **An independent blind review:** its findings, and how each was resolved or explicitly left open.
6. **What is left:** the known limits, stated plainly.

Two complete messages are in [`samples/commits/`](samples/commits/), with the stat line and the first 30 lines of each diff.

## The system describes itself

**7,337 machine-readable entries** describe the system's own routes, verbs, invariants, flags, transitions and data stores. Each entry is tied to the commit that last witnessed it (`witness_commit`). Many also carry:
- an executable oracle: a named test that proves the entry's claim (`oracle_ref`, on 879 entries);
- its obligations (`deontics`, on 2,165 entries);
- the hook that measures its coverage (`coverage_hook`, on 2,959 entries).

Fifteen entries are in [`samples/self-ontology/`](samples/self-ontology/).

## The full asset

- **The code:** the full codebase and tests, with build and run instructions.
- **The history:** the complete history with every reasoned commit message, and the per-change plans and reviews linked to them.
- **Terms:** non-exclusive licence, under NDA. Contact teodor@coherence-solutions.com.
