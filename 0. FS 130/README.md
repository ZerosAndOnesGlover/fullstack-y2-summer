# FS 130 · Spring Boot

**Module:** FS 130 · Spring Boot **Break:** B3 · Summer Break 2, Year 2 (Sophomore), Weeks 0–3 **Dates:** Mon 8 May – Fri 2 Jun 2028 **Credits:** 4 **Prerequisites:** FS 120 **Source materials:** `0. FS 130 - Spring Boot`

Spring Boot does everything you wrote by hand in FS 120, which is exactly why it's dangerous to learn first. A working Spring application is a few annotations. A broken one is a stack trace through forty framework classes.

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [0](week0/README.md) | The Container and Boot | L01 Inversion of Control, by Hand and by Spring · L02 The Spring Container in Depth · L03 Spring Boot: Starters, Auto-configuration and Configuration · L04 Testing a Spring Application |
| [1](week1/README.md) | The Web and the Database | L05 Spring MVC: Controllers, Binding and JSON · L06 Validation, Errors and HTTP Semantics · L07 Data Access with `JdbcClient`, and Transactions · L08 JPA and Hibernate · L09 Spring Data JPA: Repositories, Queries and Paging |
| [2](week2/README.md) | Ownership, Identity and the Real Database | L10 Who Owns the Schema: Flyway, and Validating Someone Else's · L11 Spring Security: The Filter Chain and Bearer Tokens · L12 Spring Security: Passwords, Sign-in, Sessions and CSRF · L13 Testcontainers and Integration Testing · L14 Production Readiness: Actuator, Observability and Shutdown |
| [3](week3/README.md) | Shipping It, and Proving It on Your Own | L15 Shipping Spring: Layered Jars, Images and AOT |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items | Answer sheets |
|---|---|---|---|
| Tickets | 45% | T1 (Applied on Spring Boot, in memory, 100 pts); T2 (The API on Spring MVC and JdbcClient, 100 pts); T3 (JPA, Spring Security and accounts, 100 pts); T4 (Production: Actuator, the image, CI and parity, 100 pts) | `week0/T1.md`, `week1/T2.md`, `week2/T3.md`, `week3/T4.md` |
| Code Review | 15% | CR T1 (PR for T1, 10 pts); CR T2 (PR for T2, 10 pts); CR T3 (PR for T3, 10 pts); CR T4 (PR for T4, 10 pts); CR Project (PR for the v1.1.0 release, 10 pts) | `week0/CR T1.md`, `week1/CR T2.md`, `week2/CR T3.md`, `week3/CR T4.md`, `week3/CR Project.md` |
| Checkpoint | 10% | Checkpoint (A room-booking service on Spring Boot, 90 minutes, 100 pts) | `week3/Checkpoint.md` |
| Module Project + Demo | 30% | Project (Your FS 119 product on Spring Boot, v1.1.0, and a demo, 100 pts) | `week3/Project.md` |
| Labs | 0% | Lab 1 (A container of your own, 6 pts); Lab 2 (The guestbook on Spring Boot, 6 pts); Lab 3 (The guestbook migrated, secured and contained, 6 pts) | `week0/Lab 1.md`, `week1/Lab 2.md`, `week2/Lab 3.md` |

Weights follow TRACK POLICIES §4; the gradebook is `2. Gradebook/Year2 Sophomore/1 Summer/FS 130.md`. Labs are formative and checked off per ✅ CHECKPOINT.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied-spring` | T1–T4 |
| your FS 119 product's repo | Project |
| `fs130-checkpoint` | Checkpoint (the delivery is a pull request) |

Each is its own GitHub repo, cloned in `4. Submissions/Repos/`; issues and pull requests are opened there, and the answer sheet links to them. Labs and checkpoints are committed here unless listed above.

---

## How each assessment is submitted

1. Ticket and project work follows the loop in TRACK POLICIES §5 in its own repo: a GitHub issue, a branch, a pull request, review, then a squash merge.
2. Lab and checkpoint code goes in the week folder (`labN/`, `checkpoint/`) unless the brief names a repo of its own.
3. The answer sheet's links are filled in (issue, pull request, deploy URL where the item is deployed, demo recording for projects), its checklist is ticked, and its frontmatter is set to `status: submitted`.
4. The sheet and any lab or checkpoint code are committed to `fullstack-y2-summer` and pushed.
5. After grading, the sheet's `score:` is filled in and its status set to `graded`; `python3 tools/gpa.py --sync --write`, run from `7. Track Registry/`, copies the score into the gradebook.

---

## What is ignored

- `.gitignore` at the repo root applies to every module: dependencies (`node_modules/`), build output (`dist/`, `build/`, `out/`, `target/`, `.gradle/`, `*.class`, `*.apk`, `*.aab`), editor and OS files (`.idea/`, `local.properties`, `.DS_Store`) and secrets (`.env`, `.env.*`; a `.env.example` is still committed).
- The rule `practice/` ignores every week's practice folder, so lecture try-its and experiments stay local. Anything meant for grading goes in `weekN/` itself.
- A folder that is a Git repository of its own (a Git exercise, a sandbox clone) is never committed here: it lives under `practice/` or is listed in `.gitignore` by the brief that creates it.
