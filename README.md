# OSlang

# CSE 341 Project — Handoff Document

> **Purpose of this document.** This is a context-transfer note for the next AI assistant (Claude, ChatGPT, etc.) that the student works with on this project. It captures what has been decided, why, and what remains open. The student is also keeping an AI Usage Journal (per course requirement §6 of the handout) — *this document is not a replacement for that journal*; it is a working spec for continued design conversations.

---

## 1. Course Context

- **Course:** CSE 341 — Concepts of Programming Languages, Gebze Technical University, Spring 2026
- **Textbook framing:** Sebesta, *Concepts of Programming Languages* (12th ed.), Chapters 1–7
- **Project type:** Design and implement a small domain-specific language (DSL) with a working interpreter
- **Team:** Pair (partner already chosen). Pair declaration form due Mon 4 May 2026.
- **Two-part structure:**
  - **Part 1** — Design spec (Sebesta Ch. 1–5 sections) + working lexer & parser. Due Fri **8 May 2026, 23:59**. Followed by in-class written exam Thu **14 May 2026, 08:30**.
  - **Part 2** — Full spec (Ch. 1–7) + type checker + interpreter. Due Fri **22 May 2026, 23:59**. Followed by in-class written exam Thu **28 May 2026, 08:30**.
- **Critical:** Each part is followed by a **personalized written exam** with questions tailored to the student's own submission. The exam carries substantial weight — design choices must be defensible by the student in their own voice. AI-generated rationale that the student cannot defend is treated as a failure of the exam *and* drags down the artifact grade.
- **AI usage:** Mandatory and graded. The AI Usage Journal (D4) requires ≥10 substantive entries across the project (4 by 8 May, 6 more by 22 May), each with prompt/response, what was accepted/rejected, and reflection. Three mandatory experiments (E1/E2/E3) are required — see handout §6.

The student has **two PDFs** from the course that should be re-attached when starting any new chat: `CSE341_Project_Handout.pdf` (full requirements, rubric, deliverable specs) and `CSE341_Submission_Guide.pdf` (file-naming, Teams upload procedure). These are authoritative — this handoff document is a *working summary*, not a substitute.

---

## 2. Domain Chosen: Operating-Systems DSL

### 2.1 Working name

**OSlang** (placeholder). Final name to be locked in when D1 §4.1 (Language Overview) is written. Candidates the student may consider: *KernelScript*, *ProcLang*, *MiniOS*, *Gantt*, *Concurra*, *TickLang*. The name does not affect any design decision.

### 2.2 What the language does

A DSL for declaring **processes**, **semaphores**, and **schedulers**, then simulating their execution under a chosen scheduling policy. The interpreter acts as a deterministic OS simulator. It does *not* run real concurrent threads — it interleaves processes step-by-step under interpreter control, which makes execution reproducible and inspectable.

### 2.3 Why this domain (the defensible motivation)

OS abstractions (process states, ready queues, semaphores, context switches) are *invisible at runtime* in real systems. Textbooks teach them with prose, pseudocode, and hand-drawn timing diagrams. Existing teaching tools are either heavyweight kernels (xv6, PintOS, Nachos) requiring weeks of setup, or industrial verification languages (TLA+, Promela) far beyond an undergraduate course.

This DSL fills the gap: a **small declarative language where OS concepts are first-class syntax, not buried in C structs**. The student is taking an OS course concurrently with CSE 341, so the DSL doubles as a tool for verifying their own understanding of OS concepts — a real personal motivation, not a fabricated one.

This motivation should be the answer to the exam question *"why a DSL for this domain instead of a library?"* — see §7 below for the full argument.

### 2.4 What this DSL is NOT (hard scope limits)

These exclusions must be stated explicitly in D1 §4.1 to prevent scope creep:

- **No real concurrency.** The interpreter is single-threaded. Concurrency is *simulated* by interleaving.
- **No memory management.** No malloc, no virtual memory, no pages, no heap. Process "code" is an AST, not machine code.
- **No file system, I/O devices, or networking.**
- **No deadlock detection or formal verification.** A program *can* deadlock (the trace will show all processes blocked forever) but the language does not *prove* deadlock-freedom.
- **Single CPU.** Exactly one process running at a time.
- **Bounded.** Max ~10 processes per system, finite simulation time.

Stating these limits in D1 is itself a design decision (Sebesta §1.3 — readability/writability/reliability trade-offs).

### 2.5 Stretch goal — NOT in initial scope

A `verify { invariant: ... }` block that lets users state assertions ("at most one process holds `mutex` at any tick") and the interpreter checks them across the trace. This was discussed and *deliberately deferred*. It can be added in Part 2 if Part 1 finishes ahead of schedule. **Do not add this to D1.**

---

## 3. Concerns Already Discussed and Resolved

The student raised two real concerns about the OS DSL choice, which were resolved in conversation. The next AI should not re-open these unless the student explicitly asks. Brief summary so the reasoning is preserved:

**Concern 1: "Couldn't this just be written in C?"**
Resolution: yes, but the C version using pthreads runs on the *real* kernel scheduler — the student cannot control quantum, cannot swap schedulers with one line, cannot inspect the trace tick-by-tick. To replicate the DSL's behavior in C, one would write a simulator in C — *which is exactly what the interpreter is*. The DSL is the readable surface for that simulator. The C-API alternative to the DSL is verbose and awkward. The "could be written in C" objection applies to every DSL ever made; what matters is whether DSL syntax pays for itself in clarity, and here it does.

**Concern 2: "Aren't I just copying the textbook?"**
Resolution: the textbook gives the *semantics of OS concepts* (what `wait` and `signal` do). It does not give: surface syntax, the EBNF grammar, the type system, scoping rules, parameter-passing modes, type-equivalence rules, error-handling strategy, or execution-model details (does `wait` cost a tick when it doesn't block?). All of these are original design decisions. The exam will test the student on choices the textbook does *not* make — for example "why does `wait` always cost one tick?" — and these are answerable only because the student decided them.

---

## 4. Design Decisions Made So Far

### 4.1 Domain: OS DSL — confirmed
### 4.2 Implementation language: pending — Java strongly recommended, C++ acceptable
Rationale for Java: tree-walking interpreter benefits enormously from class hierarchies (AST node types) and garbage collection. C++ adds complexity that doesn't earn points in the rubric. Decision must be made with the partner.

### 4.3 Surface syntax style: pending — Style A (C-family) recommended
Three styles were presented:
- **Style A** — C-family with curly braces and semicolons. *Recommended.* Familiar, easy to lex/parse, matches the implementation language's mental model.
- **Style B** — Python-family with indentation. **Rejected.** Indent/dedent token handling in the lexer is a real implementation cost not justified for this project.
- **Style C** — Pascal-family with `begin`/`end`. Acceptable; older-looking but easy to parse. Worth considering for differentiation from classmates.

Decision pending student/partner discussion.

### 4.4 Output style: tick-by-tick trace + Gantt summary
The interpreter, during `run`, prints a step-by-step trace (which process ran, what it did, semaphore changes, blocks/unblocks). After the run, `print trace` shows a Gantt-chart-style summary; `print final_state` shows final values. Plain text only — no graphics.

---

## 5. Decisions Still Open (in priority order)

These need to be settled before D1 can be written. The next AI should walk the student through these in roughly this order, because earlier decisions constrain later ones.

### 5.1 Implementation language (Java vs C++) — quick
### 5.2 Surface syntax style (A vs C) — quick
### 5.3 Statement terminator (semicolons vs newlines)
### 5.4 Assignment operator (`=` vs `:=`)
### 5.5 Type system (Sebesta Ch. 6) — *the meatiest section*
- Primitive types: definitely `int`, `bool`, `string`. Possibly `Priority` as a separate type? Decide.
- Structured type: must pick one. **Strong candidate: `Process` as a record** (with fields `name`, `priority`, `burst`, `state`, `code`). Alternative: `PCB` (process control block) as the explicit structured type.
- Is `Semaphore` a primitive or a structured type? Design choice.
- Strong typing: yes/no. Recommended: **yes** — every operator defined only on matching types, every semaphore reference must be to a declared `Semaphore`.
- Implicit coercion: probably none, or only int→float if floats are added. **Recommend: no coercion** for the simulator domain (predictability matters more than convenience).
- Type equivalence: **name equivalence recommended** — two `Process` declarations with the same fields are *not* equivalent unless declared with the same name. Justify in §4.8.

### 5.6 Scope, binding, lifetime (Sebesta Ch. 5)
- Scoping: **static (lexical) recommended** — process bodies see top-level semaphores; variables inside `repeat` blocks are local to the block.
- Bindings: types bound at declaration; process declarations bound before first `run`.
- Lifetime: top-level declarations have static lifetime; loop-local variables are stack-dynamic.

### 5.7 Expressions (Sebesta Ch. 7)
- Precedence table — to be written. Standard: unary − > * / > + − > comparison > && > ||.
- Associativity: left for all binary operators.
- Short-circuit: yes for `&&` and `||`.
- Operand evaluation order: **left-to-right, fully defined** — for predictability in a simulator.
- Assignment: **statement, not an expression** — no assignment-in-expression surprises.

### 5.8 Domain-specific constructs (this is where originality lives)
Confirmed as part of the language:
- `process X { priority: ..., burst: ..., code { ... } }` — process declaration
- `semaphore X = N` — semaphore declaration with initial value
- `wait(sem)` and `signal(sem)` — P and V operations
- `system X { processes: [...], scheduler: ... }` — system bundle
- `scheduler X { quantum: N }` — scheduler with parameters; or built-in scheduler names like `FCFS`, `RoundRobin`, `PriorityPreemptive`
- `run X for N ticks` — execute the system
- `print trace` / `print final_state` — output commands
- `repeat N times { ... }` — control flow inside process bodies
- Standard `if` / `while` inside process bodies

User-defined functions are required by the handout — need to decide their scope. Likely: helper functions usable inside `code` blocks, e.g. for computing priorities or shared logic.

### 5.9 Operational semantics (D1 §4.4) — for two non-trivial constructs
Required for Part 2. Strong candidates:
- `wait(sem)` and `signal(sem)` — semantics over the system state (running process, ready queue, blocked queues, semaphore values)
- `run S for N ticks` — the overall scheduling loop

Operational semantics is the recommended style (§3.5 in Sebesta). *Not* axiomatic — handout explicitly forbids it.

### 5.10 EBNF grammar — written *after* all the above is settled
### 5.11 Implementation architecture — module structure for lexer/parser/typechecker/interpreter

---

## 6. Roadmap to 8 May (Part 1)

11 days from the start of this conversation (3 May 2026). Suggested allocation, assuming a pair splitting work:

| Day | Activity | Owner |
|---|---|---|
| Mon 4 May | Submit pair declaration form. Lock down decisions §5.1–§5.4. Begin §5.5 (type system). | Both |
| Tue 5 May | Finish §5.5–§5.7 (type system, scoping, expressions). Sketch §5.8 (domain constructs in detail). | Both |
| Wed 6 May | Write the EBNF grammar (§5.10). Begin lexer implementation. Draft D1 §4.1, §4.2, §4.3. | Lexer owner: Partner A; D1 §4.1–4.3 writing: Partner B |
| Thu 7 May | Finish lexer. Begin parser. Draft D1 §4.6 (scoping). Write 3 parse-only example programs (D3). | Parser owner: Partner A; D1 §4.6 + D3 examples: Partner B |
| Fri 8 May AM | Finish parser to point of producing AST. Write 5 malformed programs and verify error messages (D3). Polish D1. Write D5 (½ page retrospective). Each partner writes their own D4 entries (4 minimum). | Both |
| Fri 8 May PM | Final review. Verify all files match naming convention. Submit by 23:59 on Microsoft Teams. | Both |

**Important:** AI Journal entries (D4) must be dated across the working period, not backfilled. Entries should be logged *as they happen*, ideally same-day. Backfilled journals receive zero per the handout.

**Buffer:** This schedule has very little slack. If anything slips, the parser is the most compressible part (a smaller grammar means a smaller parser). Do *not* try to expand the language — keep scope tight.

---

## 7. The Defensible Story for the Exam

This is what the student should be able to say in their own voice in Exam 1 (14 May). Bullet form, but each bullet is something they should be able to *expand on* for a minute when asked.

- **"Why this DSL?"** — OS abstractions are invisible at runtime; this DSL makes scheduling and synchronization observable, swappable, and reproducible. It's a teaching tool aimed at undergraduate OS courses, sitting between heavyweight teaching kernels and industrial verification languages. Personal motivation: I'm taking OS concurrently and built this partly to test my own understanding.
- **"Why a DSL instead of a C library?"** — A C library forces users to construct the system through verbose API calls; the DSL gives the domain its own grammar so a producer-consumer setup reads in 10 lines instead of 50. Same readability argument as SQL vs. raw B-tree code.
- **"Aren't you just copying the textbook?"** — The textbook gives semantics of OS concepts but says nothing about syntax, types, scoping, parameter passing, type equivalence, or error handling. Every one of those is my decision and I can justify each.
- **"What did you knowingly sacrifice?"** — Performance, real concurrency, memory realism, I/O, deadlock proofs. Reliability and observability were prioritized over realism (Sebesta §1.3).

---

## 8. Instructions for the Next AI Assistant

When the student arrives in a new chat with this document:

1. **Confirm you've read this whole document and the two course PDFs** before suggesting anything. Don't re-design what's settled.
2. **Pick up at §5 (Decisions Still Open)** in the order listed there. Don't skip ahead.
3. **The student is in a pair** — periodically remind them to sync with their partner on decisions, especially before locking implementation language and syntax style.
4. **Push back when warranted.** The student has shown they appreciate honest pushback (e.g., they raised the "isn't this too easy?" concern themselves). Don't flatter.
5. **Remind the student to log AI Journal entries.** Each substantive design conversation is a journal entry. The journal is a graded deliverable; missing it costs real points.
6. **Do not write D1 prose for the student to paste.** Per handout §6, design rationale must be in the student's own voice. You can help structure, sketch examples, and verify reasoning — but the prose in D1 §4.8 (Design Rationale) and the D4 reflection sections must be theirs. AI-generated rationale they cannot defend in the exam will be marked down.
7. **Do not invent classmate behavior, professor preferences, or grading details** beyond what's in the handout PDF. If the student asks "would the professor accept X?", the honest answer is "the handout says Y; if it's ambiguous, ask the instructor."
8. **The exam is the real test.** Every decision should be evaluated by: *can the student defend this on paper, by hand, in 90 minutes, against a question they haven't seen before?* If no, simplify until yes.

---

## 9. Files to Re-Attach in the Next Chat

- `CSE341_Project_Handout.pdf` — full course handout (authoritative)
- `CSE341_Submission_Guide.pdf` — submission/file-naming rules
- This document (`PROJECT_HANDOFF.md`)
- (Eventually) any drafts of D1, code, example programs as they accrue

---

*End of handoff document. Last updated: 3 May 2026.*