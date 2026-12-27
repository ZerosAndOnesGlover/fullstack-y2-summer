# Year 2 · Summer Break · Submissions

**Student:** Adebayo Glover **Track:** Full-Stack Engineer (Web, Mobile, and Desktop), Year 2 (Sophomore) **Break:** B3 · Summer Break 2: Mon 8 May – Fri 18 Aug 2028 · 15 weeks **Repository:** `fullstack-y2-summer`

This repository holds everything submitted for B3 that does not need a repo of its own: one answer sheet per graded or checked item, and the code written for each lab and checkpoint. Ticket and project code lives in its own repos (see **Repositories**).

---

## Modules

| Folder | Module | Weeks | Dates | Sheets |
|---|---|---|---|---|
| [`0. FS 130/`](0.%20FS%20130/README.md) | Spring Boot | `week0/` – `week3/` | Mon 8 May – Fri 2 Jun 2028 | 14 |
| [`1. FS 131/`](1.%20FS%20131/README.md) | Android Native: Java → Kotlin | `week0/` – `week4/` | Mon 5 Jun – Fri 7 Jul 2028 | 0 |

Each module folder has a README listing its topics week by week, and each `weekN/` folder has one listing that week's schedule and answer sheets. Weeks are numbered within each module: FS 130 has `week0/` to `week3/`, and FS 131 starts again at `week0/`. FS 132, FS 138 and FS 139 get their folders when they are written.

Every `weekN/` also has a `practice/` folder for lecture try-its and experiments. It is ignored by Git and never submitted, so anything meant for grading goes in `weekN/` itself.

---

## Repositories

| Repo | Holds |
|---|---|
| `applied-spring` | FS 130: T1–T4 |
| your FS 119 product's repo | FS 130: Project |
| `fs130-checkpoint` | FS 130: Checkpoint (the delivery is a pull request) |
| `applied-android` | FS 131: T1–T4 |

These are separate GitHub repos, cloned side by side in `4. Submissions/Repos/`. A repo that carries on across modules collects each module's tickets and project as further pull requests.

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

---

## Key dates

| Date | |
|---|---|
| Mon 8 May | FS 130 begins |
| Mon 29 May | Memorial Day (no classes) |
| Wed 31 May | FS 130 Checkpoint 09:00–10:30 |
| Fri 2 Jun | FS 130 ends: Project PR, `v1.1.0` of your product, demo (by 17:00) |
| Mon 5 Jun | FS 131 begins |
| Mon 19 Jun | Juneteenth (no classes) |
| Tue 4 Jul | Independence Day (no classes) |
| Wed 5 Jul | FS 131 Checkpoint 09:00–10:30 |
| Fri 7 Jul | FS 131 ends: Project PR, `v1.0.0` of your app, demo |
