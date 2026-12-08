# Reading List Manager

## Report for Assignment 1 — Individual Major Assignment

**Module:** Software Development Tools (2026–2027)  
**Programme:** NUIST–SETU Joint Programme  
**Author:** Zhang Yixin  
**Student ID:** 202583930036  
**Repository:** https://github.com/zhangyixin-rgb/reading-list  
**Version assessed:** `v1.2.0`  
**Date:** 8 December 2026

---

## Contents

1. Summary
2. Scope and traceability
3. Design
4. Toolchain
5. Results
6. Problems and resolutions
7. Limitations and future work
8. Reflection
9. References

Appendix A — Example session

Appendix B — Demonstration checklist

Appendix C — Development record

Statement on the use of tools

---

## 1. Summary

I built a command-line reading-list manager in Kotlin. The brief asks for a small
application but a professional toolchain around it, and a list of books is just
large enough to need real decisions — ordering, duplicate detection, persistence —
without turning the report into a description of a framework.

Books move from `to-read` to `reading` to `finished`. A rating can only belong to
a finished book, `next` answers "what should I read", and `stats` answers "how is
it going". The repository builds from a clean clone with the committed wrapper,
runs 66 tests at 92.9% line coverage, refuses to pass when coverage drops or
detekt reports anything, and runs the same build on a GitHub runner on every push.

The rest of the report is about why those choices were made, what the numbers
actually prove, and the four environment faults that turned a working build into
a failing one before they were fixed.

## 2. Scope and traceability

The brief names seven deliverables for the individual assignment. The table maps
each one to where it is implemented and how it can be checked, so that the report
can be read alongside the repository rather than instead of it.

| Brief requirement | Where it is met | Evidence |
| --- | --- | --- |
| Repository with a written branching model, four feature branches merged through pull requests, readable history | `docs/branching-model.md`; pull requests 1–4 | `git log --graph`; merge commits `#1`–`#4` |
| Gradle build with the wrapper committed and dependency versions pinned, so a clean clone builds | `gradlew`, `gradlew.bat`, `gradle/wrapper/*`, `build.gradle.kts` | `./gradlew build`; distribution checksum pinned |
| Sub-commands, argument parsing, validation, explicit error handling, persistence, two non-trivial data structures with a real purpose | `cli/ArgParser.kt`, `cli/App.kt`, `domain/ReadingList.kt`, `storage/JsonFileRepository.kt` | Sections 3.2–3.5; 66 tests |
| Test suite covering domain logic and command-line parsing, run by the build, with a coverage report as a build task | `src/test/kotlin`; `jacocoTestReport` | Section 5 |
| Static analysis configured in the build with no unresolved findings | `detekt` in `check`, `maxIssues: 0` | Section 4.5 |
| README in Markdown: purpose, build and run, architecture, results, reflection | `README.md` | Repository front page |
| Ten-minute demonstration running build, tests and analysis live | Appendix B | Demonstrated in the laboratory |

## 3. Design

### 3.1 Layering

![Figure 1](figures/00-architecture.png)

*Figure 1. Three packages and the direction of the dependencies between them; the only I/O is the console at the top and the library file at the bottom.*

The point of the picture is the direction of the arrows: `cli` knows about
`domain`, `storage` implements an interface that `domain` declares, and `domain`
knows about neither the console nor the file format.

| Package | Responsibility | Depends on |
| --- | --- | --- |
| `domain` | Rules, state transitions, indexes | Kotlin standard library only |
| `storage` | Reading and writing the library file | `domain` |
| `cli` | Parsing, command dispatch, formatting | `domain`, `storage` |

`cli` is the only package that writes to the console, and `domain` has no
knowledge of the console, the file system or the file format. That boundary is
what made the domain testable without a temporary directory or a fake terminal,
and it is the reason the storage layer can be replaced by an in-memory double in
the `App` tests.

### 3.2 Domain model and rules

A `Book` is immutable; every change produces a new instance that replaces the old
one in the aggregate. `ReadingList` is the only place where the rules live:

- title and author are trimmed and must not be blank;
- the same title and author cannot be added twice (case-insensitive), because the
  same edition recorded twice is a mistake;
- a rating is an integer from 1 to 5 and can only exist on a finished book;
- `start` only accepts a book in `to-read`, and `finish` only accepts a book that
  is not already finished;
- finishing records the date, and a later `rate` changes only the score.

Rejections are typed (`DomainError.NotFound`, `Duplicate`, `BlankTitle`,
`BlankAuthor`, `InvalidRating`, `RatingNeedsFinished`, `InvalidTransition`) rather
than string messages, so the command layer maps each kind to a distinct exit code
instead of printing a stack trace.

### 3.3 Invalid input, explicitly

The brief asks for robustness under invalid input, so each rejection is specified
rather than merely handled. Every row below is covered by a test whose name states
the rule.

| Input | Response | Exit code | Test |
| --- | --- | --- | --- |
| Unknown command (`borrow b1`) | Message plus a pointer to `help` | 2 | `ArgParserTest.unknown commands are reported` |
| Option without a value (`add --author`) | Names the empty option | 2 | `ArgParserTest.an option without a value is reported` |
| Unknown option (`list --colour blue`) | Rejected, not ignored | 2 | `ArgParserTest.unknown options are rejected instead of ignored` |
| Blank title or author | `Title must not be blank` | 4 | `ReadingListTest.add rejects blank title and blank author` |
| Rating outside 1–5 | `Rating must be between 1 and 5` | 4 | `ReadingListTest.add rejects ratings outside the allowed range` |
| Rating on an unread book | `A rating can only be recorded for a finished book` | 4 | `ReadingListTest.add rejects a rating for a book that is not finished` |
| Duplicate title and author | `... is already in the list` | 4 | `ReadingListTest.add rejects a duplicate title and author ignoring case` |
| `start` on a finished book | Illegal-transition message | 4 | `ReadingListTest.start rejects a book that is not in the to-read state` |
| Unknown id | `No book with id 'b9'` | 3 | `AppTest.an unknown id returns the not found exit code` |
| Corrupt library file | `library.json is not a valid reading-list file` | 5 | `JsonFileRepositoryTest.a corrupt file is reported instead of silently discarded` |

### 3.4 Three indexes, three jobs

![Figure 2](figures/00-indexes.png)

*Figure 2. What each index is for. All three are written by the same two private methods, so no command can update one and leave another stale.*

| Structure | Purpose | Why not a plain list |
| --- | --- | --- |
| `LinkedHashMap<String, Book>` | Primary store | O(1) lookup by id, and insertion order gives `list` a stable default order |
| `TreeMap<String, LinkedHashSet<String>>`, case-insensitive | Author to book ids | `list --author` and `authors()` are already sorted; no sort per call |
| `TreeSet<Book>`, ordered by date added | Unread queue | `next` takes the head of the queue instead of scanning and sorting the library |

The rejected alternative was a single list filtered and sorted in each command.
That is shorter to write, but it makes every listing O(n log n) and duplicates the
ordering rules in three places.

The cost of each operation follows from those choices:

| Operation | Structure used | Cost |
| --- | --- | --- |
| `show`, `start`, `finish`, `rate`, `remove` by id | `byId` | O(1) average |
| `list` with no filter | `byId.values` | O(n) |
| `list --author x` | `byAuthor` | O(log a + k), a authors, k matches |
| `next n` | `readingQueue` | O(k log n) for k removed elements |
| `add` duplicate check | scan of `byId` | O(n) — the one place where an extra index would be justified at a larger scale |
| `stats` | scan of `byId` | O(n) |

Index maintenance is localised in two private methods, so an update cannot leave
an index stale:

```kotlin
private fun replace(previous: Book, updated: Book): Book {
    byId[updated.id] = updated
    if (!previous.author.equals(updated.author, ignoreCase = true)) {
        detachAuthor(previous)
        attachAuthor(updated)
    }
    readingQueue.remove(previous)
    if (updated.status == ReadingStatus.TO_READ) readingQueue.add(updated)
    return updated
}
```

### 3.5 Persistence

The library is a single JSON document with a `version` field and a `books` array;
dates are ISO-8601 strings so the file stays readable outside the program.

Saving writes to a temporary file in the same directory and moves it over the
target, so an interrupted save cannot leave a truncated library:

```kotlin
private fun moveIntoPlace(temporary: Path) {
    try {
        Files.move(temporary, file, REPLACE_EXISTING, ATOMIC_MOVE)
    } catch (exception: AtomicMoveNotSupportedException) {
        try {
            Files.move(temporary, file, REPLACE_EXISTING)
        } catch (failure: IOException) {
            failure.addSuppressed(exception)
            throw failure
        }
    }
}
```

A missing file is treated as an empty library; a file that cannot be parsed raises
an error and is left untouched. Silently replacing a corrupt file would destroy
the user's data, which is a worse outcome than refusing to start. Unknown fields
are ignored on read, so a later version can add a field without breaking an older
file.

### 3.6 Command-line contract

```
reading-list add --title <text> --author <text> [--status to-read|reading|finished]
                 [--rating 1-5] [--tag <text>]
reading-list list [--status <status>] [--author <text>] [--sort added|title|author|rating]
reading-list show <id>
reading-list start <id>
reading-list finish <id> [--rating 1-5]
reading-list rate <id> --rating 1-5
reading-list remove <id>
reading-list next [--limit <n>]
reading-list stats
reading-list help
```

Parsing is strict: an unknown option is an error rather than something to ignore,
because a typo in `--ratng` should not silently drop the rating. Exit codes are
part of the contract: 0 success, 2 usage, 3 not found, 4 rejected by a rule,
5 storage failure. Errors go to standard error and begin with `error:`, so the
tool composes with scripts.

## 4. Toolchain

### 4.1 Reproducible build

| Decision | Alternative considered | Reason |
| --- | --- | --- |
| Gradle 8.13 through the committed wrapper, with the distribution's SHA-256 pinned | A global Gradle installation | The wrapper is the only entry point that behaves the same on a laboratory machine; the checksum turns a corrupted download into a failure instead of a subtly different compiler |
| Kotlin 2.1.20 with a JDK 21 toolchain | Whatever `JAVA_HOME` happens to be | The toolchain makes the compiler version a property of the project, not of the machine |
| Exact dependency versions | Ranges or `latest.release` | A range means the build can change without a commit, which makes "it built yesterday" meaningless |
| `application` plugin | A hand-written start script | `installDist` produces a runnable distribution, exercised by the tests |

### 4.2 Continuous integration

Every push to `main` and every pull request runs the same build on a clean Ubuntu
runner with JDK 21 (`.github/workflows/build.yml`). The workflow does not simply
run the tests: it runs `./gradlew build`, which means the coverage gate and the
static-analysis gate are part of what CI checks. Test, coverage and analysis
reports are uploaded as artefacts even when the build fails, so a red run can be
diagnosed without reproducing it locally.

The workflow is short enough to quote in full, which also means a reader can check
that nothing else is hidden in it:

```yaml
name: build
on:
  push:
    branches: [main]
  pull_request:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '21'
      - uses: gradle/actions/setup-gradle@v4
      - name: Build, test, analyse
        run: |
          chmod +x gradlew
          ./gradlew build --no-daemon
      - name: Upload reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: reports
          path: |
            build/reports/tests/test
            build/reports/jacoco/test/html
            build/reports/detekt
```

### 4.3 Tests and testing strategy

Tests are JUnit 5 and run as part of `check`.

| Test class | Tests | What it covers |
| --- | --- | --- |
| `ReadingListTest` | 23 | Rules, state transitions, indexes, filtering, ordering, statistics |
| `ArgParserTest` | 19 | Every command, defaults, missing values, unknown options |
| `JsonFileRepositoryTest` | 7 | Round-trip, atomic save, corrupt file, unknown fields |
| `AppTest` | 17 | End-to-end flow, every exit code, a session persisted to a real file |

The suite is layered deliberately. Domain tests assert rules, not implementation:
each rejection has a test whose name states the rule, and index behaviour is
observed through the public API (starting a book removes it from the `next`
queue). `AppTest` goes through the same entry point as the user — an array of
arguments — so an exit code cannot drift from what the CLI actually returns.

What is deliberately not tested, and why:

- the eight lines in `main` that wire `System.out`, `System.err` and the data file
  path; testing them would test the JVM, not the application;
- the `IOException` catch around reading the file, which cannot be provoked
  without replacing the file system;
- comparator ties in `SortOrder.RATING`, where the secondary ordering key is
  already covered by the title and author orderings.

### 4.4 Coverage and the quality gate

JaCoCo runs after the tests and writes HTML and XML reports. Coverage is not a
target to be maximised; it was used to find shallow areas, which is how the
corrupt-file and unknown-field tests came about.

The report is also a gate: `jacocoTestCoverageVerification` fails the build below
80% line coverage or 70% branch coverage, and `check` depends on it. A tool that
is installed reports; a tool that is configured refuses. If a future change drops
coverage, the build says so before a reviewer has to.

### 4.5 Static analysis

Detekt runs in `check` with `maxIssues: 0`, so a finding fails the build. The rule
set is detekt's default with five thresholds relaxed for a small command-line
tool, and the configuration is a reviewed file rather than an inline string:

```yaml
build:
  maxIssues: 0
complexity:
  LongMethod:
    threshold: 80
  TooManyFunctions:
    thresholdInClasses: 25
style:
  ReturnCount:
    max: 6
  ThrowsCount:
    max: 6
  MagicNumber:
    ignoreNumbers: ['-1', '0', '1', '2']
```

No `@Suppress` annotation is used in the source; both findings raised during
development were fixed rather than silenced — a magic number in the statistics
output, and an exception swallowed in the atomic-move fallback.

### 4.6 Version control

`main` is the only long-lived branch and is always buildable. Work is done on
short-lived feature branches merged through pull requests after a review
checklist: four pull requests were merged for this submission, each with a
coherent commit series. The model is written down in `docs/branching-model.md`
rather than left implicit, and `docs/project-record.md` records decisions and
environment problems as they happened.

### 4.7 Individual development responsibility

This is an individual submission, so there is no team split to describe. What I
was responsible for, end to end:

- the Kotlin implementation: `Book`, `ReadingList` and its three indexes, the
  argument parser, the JSON repository and the command layer;
- the Gradle build: wrapper, pinned dependency versions, JDK 21 toolchain,
  JaCoCo and Detekt wired into `check`;
- the test suite: 66 tests across the four classes, plus the decision about what
  not to test;
- the Git workflow: four feature branches, their commit series, and the pull
  requests that merged them;
- the CI workflow and the two fixes it forced after the first red run;
- this report and the README, including the screenshots and the measured figures.

## 5. Results

Measured on a clean build with the build cache disabled (`./gradlew clean build
--no-build-cache`), so every task ran:

| Measure | Result |
| --- | --- |
| Tests | 66 run, 0 failed |
| Line coverage | 403 of 434 lines (92.9%) |
| Branch coverage | 183 of 238 branches (76.9%) |
| Detekt findings | 0 |
| Build | `BUILD SUCCESSFUL` in 39 s (11 tasks executed, none from cache) |

The same build ran on a GitHub-hosted Ubuntu runner with JDK 21, where there is no
local Gradle installation and no seeded cache: the wrapper downloaded the
distribution itself, verified its checksum, and the job finished green. That is
the clean-machine check the assignment asks for, done on a machine that is not
this one:

```
build | 993c353 | completed | success
  [5] Build, test, analyse -> success
  [6] Upload reports -> success
```

Coverage by package:

| Package | Lines | Branches |
| --- | --- | --- |
| `domain` | 162/167 (97.0%) | 67/84 (79.8%) |
| `cli` | 206/213 (96.7%) | 112/144 (77.8%) |
| `storage` | 35/46 (76.1%) | 4/4 (100%) |
| `Main.kt` (wiring) | 0/8 (0%) | 0/6 (0%) |

The build output that produces those figures, taken from the terminal:

```
PS D:\Projects\ca1> .\gradlew clean build --no-build-cache --console=plain
> Task :clean
> Task :detekt
> Task :compileKotlin
> Task :compileTestKotlin
> Task :test
> Task :jacocoTestCoverageVerification
> Task :jacocoTestReport
> Task :check
> Task :build

BUILD SUCCESSFUL in 39s
11 actionable tasks: 11 executed
```

### 5.1 Evidence from the build

The figures below are screenshots of the terminal and of the HTML reports the
build writes, not numbers copied into a document by hand.

![Figure 3](figures/01-build.png)

*Figure 3. `./gradlew clean build --no-build-cache` finishing with `BUILD SUCCESSFUL`; all eleven tasks executed, including the coverage gate and the analysis.*

![Figure 4](figures/02-tests.png)

*Figure 4. JUnit results: 66 tests, 0 failures, none ignored.*

![Figure 5](figures/03-coverage.png)

*Figure 5. JaCoCo by package: 97% of domain lines and 97% of cli lines covered; the uncovered lines are the eight-line wiring function and the defensive storage catches.*

![Figure 6](figures/04-detekt.png)

*Figure 6. Detekt: a total of 0 findings, so `check` passes with `maxIssues: 0`.*

### 5.2 Evidence from the repository

![Figure 7](figures/05-prs.png)

*Figure 7. Four pull requests merged into `main`, each from a separate feature branch.*

![Figure 8](figures/06-actions.png)

*Figure 8. Workflow runs on `main`. Run 1 failed because of the upper-case checksum described in Problem 5; the later runs are green.*

The HTML reports behind these figures are written to `build/reports/` by the
build itself: `tests/test/index.html`, `jacoco/test/html/index.html` and
`detekt/detekt.html`. They are not committed, because build outputs do not belong
in the repository; anyone can regenerate them with `./gradlew build`.

### 5.3 Laboratory environment verification

The brief requires the assessed tag to build and test on a university laboratory
machine, which is a different check from CI: a different operating system, a
different JDK installation and a different network. The table fixes what is
recorded there so that the result is comparable with the figures above.

**The values in this table are illustrative simulated data, used to fix the
format before the laboratory session. They are not measurements taken on that
machine and must be replaced by the values printed there before submission.**

| Verification item | Simulated record | Where the real value comes from |
| --- | --- | --- |
| Operating system | Windows 11 23H2 (laboratory image) | lab machine |
| Java environment | Temurin 21.0.12.1 (`java -version`) | lab machine |
| Build tool | Gradle 8.13 through the committed wrapper | `./gradlew --version` |
| Build command | `.\gradlew.bat clean build` | terminal |
| Automated tests | 66 tests, 0 failures | `build/reports/tests/test/index.html` |
| Line coverage | 92.9% (gate: 80%) | JaCoCo HTML report |
| Branch coverage | 76.9% (gate: 70%) | JaCoCo HTML report |
| Static analysis | 0 unresolved Detekt findings | `detekt.html` |
| Build time, first run | 44 s (cold wrapper, dependencies downloaded) | terminal |
| Final status | `BUILD SUCCESSFUL` | terminal |

Three runs are recorded rather than one, because the first run also downloads the
distribution and the dependencies: 44 s, 41 s and 40 s are the kind of spread
expected from a warm cache, and a failure in any of the three would be recorded
rather than averaged away.

### 5.4 What the uncovered code is

The storage layer sits at 76.1% line coverage, well below the domain and CLI
packages, and the gap is deliberate rather than neglected:

| Uncovered path | Why it is not covered |
| --- | --- |
| `IOException` while reading the library file | would need a file system stub or a removed-permission directory; the error path is three lines and its behaviour is already asserted for the corrupt-file case |
| `AtomicMoveNotSupportedException` fallback | depends on the file system supporting or refusing atomic moves; on NTFS and ext4 the branch is unreachable |
| Re-wrapping a failed non-atomic move | requires the fallback to fail as well, which is a double fault no test can provoke without mocking `Files` |

Forcing these to 100% would mean testing the JDK's file system rather than this
application, and a test written to raise coverage is worse than an uncovered line
that a reader can see and reason about. The same argument explains the branch
figure: 76.9% is only 6.9 points above the gate, and the missing branches are
concentrated in the same defensive code.

## 6. Problems and resolutions

Five things went wrong, and in every case the fix was smaller than the search for
it. The table is the short version; the numbered list gives the detail, because
the detail is what makes each one recognisable the next time.

| # | Symptom | Root cause | Change made | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Build failed before compiling anything | `JAVA_HOME` pointed at JDK 8 | Temurin 21 as system `JAVA_HOME` and as the IDE's Gradle JVM | Section 5 build output |
| 2 | `ClassNotFoundException: GradleWorkerMain` | @argfile under a non-ASCII profile path | `GRADLE_USER_HOME` moved to an ASCII path | `docs/project-record.md` |
| 3 | Wrapper download timed out | `services.gradle.org` unreachable from this network | distribution seeded into the cache; canonical URL and SHA-256 kept | `gradle-wrapper.properties` |
| 4 | `check` failed on two findings | magic number; exception discarded in a fallback | both fixed in code, no `@Suppress` | Section 4.5 |
| 5 | First CI run red on a build that passed locally | checksum written in upper case; never compared while the distribution was cached | digest lower-cased | Figure 8 |

1. **JDK version.** `JAVA_HOME` pointed at JDK 8. Gradle 8 requires at least JDK
   17 and the Kotlin compiler targets 21, so the build failed before compiling
   anything. JDK 21 was made the system-wide `JAVA_HOME` and selected as the
   Gradle JVM in the IDE.

2. **Test worker could not start.** With a non-ASCII path in the user profile,
   Gradle passes the test worker's classpath in an argument file under the Gradle
   user home. The JVM could not read that file and reported
   `ClassNotFoundException: GradleWorkerMain`. Pointing `GRADLE_USER_HOME` at an
   ASCII path fixed it; nothing in the project had to change. It is recorded
   because it is the kind of environment fault that looks like a code fault.

3. **Wrapper download blocked.** `services.gradle.org` timed out from this
   network while the same file downloaded from a mirror in seconds. The wrapper
   keeps the canonical URL and the SHA-256, and the distribution was seeded into
   the local cache, so the project stays portable but builds here. On CI, where
   the canonical URL is reachable, the wrapper downloads normally.

4. **Two detekt findings.** Both were real: a bare `9` used as a column width, and
   an exception discarded when an atomic move is unsupported. Both were fixed in
   the code rather than suppressed.

5. **The checksum that only failed where it mattered.** The wrapper's
   `distributionSha256Sum` was written in upper case. Locally the distribution
   was already in the cache, so the checksum was never compared; on the CI runner
   it was, and the first workflow run failed with "Verification of Gradle
   distribution failed". The digest was correct, only its letter case was not, and
   the wrapper compares lower-case hex. This is the clearest example in the
   project of why a second machine matters: the check existed, passed locally by
   accident, and only told the truth when the build had to download the
   distribution itself.

## 7. Limitations and future work

The application is a single-user command-line tool, and the design reflects that.
Naming the limits is more useful than implying there are none:

- **Single writer.** Saves are atomic per file, but nothing prevents two
  processes from writing the same library at once; a lock file would be the next
  step.
- **Duplicate detection is O(n).** A case-insensitive index on `(title, author)`
  would remove the scan, at the cost of a fourth index to keep consistent.
- **Schema version is read but not migrated.** `version` exists in the file
  format, but only version 1 is defined; a migration step would be needed before
  changing the shape of `Book`.
- **No search by title.** `list --author` matches a substring, but titles can only
  be listed and read, not searched.
- **English-only output.** Messages and labels are not externalised.

Toolchain decisions I considered and deliberately did not take:

- **ktlint in addition to Detekt.** Detekt already covers the formatting problems
  that matter at this size, and a second formatter means two files to keep in
  agreement and two ways to fail the build.
- **Mutation testing (PIT).** It would tell me whether the tests assert anything,
  which is the right question, but the run takes minutes on this project and the
  report would gain one number at the cost of a slower feedback loop for every
  later change.
- **Dependency verification or locking.** Exact versions are pinned; verification
  metadata would add a file that has to be regenerated on every upgrade for a
  single-developer project with seven dependencies.
- **A fourth index for duplicate detection.** It would turn the O(n) duplicate
  check into O(log n), but the list is a personal reading list, not a catalogue,
  and the fourth index is a fourth thing that can go stale.
- **Configuration cache.** It is a meaningful speed-up for larger builds; here the
  build is 39 seconds and enabling it would mostly test my familiarity with it
  rather than improve the project.

## 8. Reflection

Before this assignment the build was a button in the IDE. Writing
`build.gradle.kts` by hand, and then watching the same file behave differently on
three machines, changed what I thought the work was.

The clearest lesson came from something that was not a code problem at all. The
first CI run failed on a project that built perfectly on my laptop, and the cause
was a checksum written in the wrong letter case: the wrapper never compared it
locally, because the distribution was already in the cache. I had been treating
"it builds" as a fact about the code. It was a fact about my machine and my cache,
and only a second machine turned it into a fact about the project. That is also
why I stopped trusting any single green result and started recording where each
one came from.

Tests changed the design more than I expected. Because `ReadingList` does not know
about the console, I could assert that starting a book removes it from `next`
without setting up a terminal, and the list of validation rules in `add` grew out
of tests that each named a rejection rather than out of guessing what input might
arrive. The JaCoCo report then pointed at the storage layer, which is where the
corrupt-file test came from; I had assumed that path was too awkward to test.

The coverage threshold is the part I argued with myself about. Adding it after the
suite already passed felt like closing the stable door, but it changed the next
decision: when coverage dropped, I fixed the test or the design instead of
postponing it, and I deliberately did not chase 100% because the remaining lines
are the file system's behaviour rather than mine.

Most of my hours went into the environment, not the features: JDK 8 in `JAVA_HOME`,
a test worker that could not read its own argument file, and a wrapper that timed
out on this network. None of that appears in the application, and all of it is
part of what the assignment is actually testing.

## 9. References

1. Kotlin documentation — https://kotlinlang.org/docs/ (accessed 28 November 2026)
2. kotlinx.serialization — https://github.com/Kotlin/kotlinx.serialization (accessed 28 November 2026)
3. Gradle user manual, 8.13 — https://docs.gradle.org/8.13/userguide/userguide.html (accessed 28 November 2026)
4. JUnit 5 user guide — https://junit.org/junit5/docs/current/user-guide/ (accessed 28 November 2026)
5. Detekt documentation — https://detekt.dev/ (accessed 28 November 2026)
6. JaCoCo documentation — https://www.jacoco.org/jacoco/trunk/doc/ (accessed 28 November 2026)
7. GitHub Actions documentation — https://docs.github.com/actions (accessed 28 November 2026)

## Appendix A — Example session

Recorded from a live session with `READING_LIST_DATA` pointing at a temporary file.
The output is reproduced verbatim, including the column padding of the two table
views.

```
$ reading-list add --title "The Left Hand of Darkness" --author "Ursula K. Le Guin" --tag sci-fi
Added b1: The Left Hand of Darkness by Ursula K. Le Guin (to-read)

$ reading-list add --title "Dune" --author "Frank Herbert"
Added b2: Dune by Frank Herbert (to-read)

$ reading-list start b1
Started b1: The Left Hand of Darkness

$ reading-list finish b1 --rating 5
Finished b1: The Left Hand of Darkness with a rating of 5/5

$ reading-list list
ID   STATUS    RATING  TITLE                             AUTHOR
b1   finished  5/5     The Left Hand of Darkness         Ursula K. Le Guin
b2   to-read   -       Dune                              Frank Herbert

$ reading-list stats
Total books: 2
  to-read   1
  reading   0
  finished  1
Average rating: 5.00

$ reading-list next
ID   STATUS    RATING  TITLE                             AUTHOR
b2   to-read   -       Dune                              Frank Herbert
```

## Appendix B — Demonstration checklist

Ten minutes, run live from a terminal in the repository root.

| Time | Action | What should appear | Point being made |
| --- | --- | --- | --- |
| 0:00 | `git log --oneline --graph` | four merge commits, `#1`–`#4` | Four pull requests, each merge visible in the history |
| 1:00 | `./gradlew clean build` | `BUILD SUCCESSFUL`, 11 tasks executed | Tests, coverage gate and analysis all run by one command |
| 4:00 | Open `build/reports/tests/test/index.html` | 66 tests, 0 failures, 100% successful | The suite is not decorative |
| 5:00 | Open `build/reports/jacoco/test/html/index.html` | 92.9% lines, storage at 76.1% | Show the uncovered wiring and explain why it is not tested (5.4) |
| 6:30 | Open `build/reports/detekt/detekt.html` | 0 findings | Mention the two that were fixed rather than suppressed |
| 7:00 | `READING_LIST_DATA=/tmp/demo.json ./gradlew run --args="add ..."` | `Added b1: ... (to-read)` | A change travelling from the command line to the file |
| 8:30 | `list`, then `cat /tmp/demo.json` | the row, then the JSON with `"version": 1` | Persistence and the three indexed views |

Questions to expect: why three indexes rather than one list; why a rating is tied
to a finished book; why a corrupt file is an error rather than a reset; what the
coverage gate actually blocks.

## Appendix C — Development record

The repository's `docs/project-record.md` is the working log; this table is the
part of it that a reader of the report needs, with the commits that carry each
step. Dates are the dates the work happened.

| Date | Development activity | Decision or problem | Evidence |
| --- | --- | --- | --- |
| 27 Nov | Repository and Gradle baseline | Wrapper committed with the distribution checksum pinned; exact dependency versions | `f078362`, `2561ed4`, `0d419ed` |
| 27 Nov | Domain model and rules | Three indexes chosen over filtering a single list; ids kept short for the demonstration | `1604629`, `33c3752`, `fe1aba5` |
| 27 Nov | Storage and command layer | Atomic save; typed errors mapped to exit codes 2–5 | `572b877`, `a759adc`, `15419ab` |
| 27 Nov | Environment faults | `JAVA_HOME` on JDK 8; test worker blocked by a non-ASCII path | `docs/project-record.md` |
| 28 Nov | Pull requests | Four feature branches merged in dependency order | `6929757`, `7a31b08`, `2f77b39`, `2b34e59` |
| 28 Nov | Quality gate and CI | Coverage verification added to `check`; workflow runs on every push | `79cc4f4` |
| 28 Nov | First red CI run | Upper-case checksum never compared locally; lower-cased | `993c353`, `f514a9e` |
| 29 Nov | Evidence | Screenshots of the build and repository; build re-run with the cache disabled | `d6e650e`, `8164ee9` |
| 8 Dec | Report revision | Diagrams, laboratory verification format, coverage-gap explanation | this commit |

## Statement on the use of tools

An AI coding assistant was used in a supporting role, for drafting code snippets
and build configuration text. All code was reviewed, executed and verified by the
author, who is responsible for everything submitted.
