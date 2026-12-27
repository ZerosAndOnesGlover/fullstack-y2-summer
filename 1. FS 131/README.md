# FS 131 · Android Native: Java → Kotlin

**Module:** FS 131 · Android Native: Java → Kotlin **Break:** B3 · Summer Break 2, Year 2 (Sophomore), Weeks 0–4 **Dates:** Mon 5 Jun – Fri 7 Jul 2028 **Credits:** 5 **Prerequisites:** FS 130, FS 120 **Source materials:** `1. FS 131 - Android Native - Java to Kotlin`

Every client of your APIs so far has been a browser or a test. **A phone forgives nothing a browser does:**

- the system kills your process when the user looks away
- rotation rebuilds your screen's objects
- the network drops in a lift
- the code that runs isn't the code you wrote

---

## Topics

| Week | Topic | Lectures |
|---|---|---|
| [0](week0/README.md) | The Platform, the Lifecycle, Views and Tests | L01 The Android Platform and Its Toolchain · L02 Activities, the Lifecycle and Process Death · L03 Views, Layouts and Resources · L04 Lists: `RecyclerView`, Adapters and `DiffUtil` · L05 Testing an Android App: the JVM, Robolectric and the Device |
| [1](week1/README.md) | Threads, the Network, `ViewModel` and Signing In | L06 The Main Thread, and Work Off It · L07 HTTP and JSON on Android: OkHttp and a Java 25 Client · L08 `ViewModel`, `LiveData` and a Repository · L09 Signing In: Tokens, Storage and the Keystore · L10 Fragments and Navigation, for the Apps You'll Inherit |
| [2](week2/README.md) | Kotlin, Coroutines and `StateFlow` | L11 Kotlin for Java Developers · L12 Kotlin in Depth: Generics, Delegation and Java Interop · L13 Coroutines: Structured Concurrency on Android · L14 Flow and `StateFlow` |
| [3](week3/README.md) | *(not written yet)* | L15 Jetpack Compose: Composition, State and Recomposition · L16 Compose: Layouts, Lists and Material 3 · L17 Compose Architecture: Navigation, Side Effects and UI Tests · L18 Offline First: Room and a Single Source of Truth · L19 Background Work and Shipping: WorkManager, R8 and Signing |
| [4](week4/README.md) | *(not written yet)* | — |

Each `weekN/` folder has its own README with that week's day-by-day schedule, its lectures and its answer sheets. Each also has a `practice/` folder for lecture try-its that is never submitted.

---

## Assessment

| Component | Weight | Items |
|---|---|---|
| **Tickets** | 45% | T1 *Applied* on Android: screens, the lifecycle and lists, in Java · T2 On the network: `:core`, sign-in and the contract's answers, in Java · T3 Kotlin: the app rewritten, on coroutines and Flow · T4 Compose and offline: the UI in Compose, Room, WorkManager |
| **Code Review** | 15% | The PR for T1–T4 and the Project, 10 points each |
| **Checkpoint** | 10% | A small Kotlin Android feature with tests, in 90 minutes, official documentation only (developer.android.com, kotlinlang.org, and the API reference of the libraries in the starter) |
| **Module Project + Demo** | 30% | Your FS 119 product's first native client: Kotlin and Compose, signed in, its main journey, readable offline, tested, a signed release, demoed on a device or an emulator |
| Labs 1–4 | 0% | Six ✅ CHECKPOINTs each, self-checked |

The gradebook and the answer sheets are created when the module is complete (`tools/make_sheets.py`).

---

## Repositories

| Repo | Holds |
|---|---|
| `applied-android` | T1–T4 |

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
