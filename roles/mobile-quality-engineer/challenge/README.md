# Challenge: Bible Study Notebook App E2E Tests

## Table of Contents

- [Overview](#overview)
- [The Scenario](#the-scenario)
- [Project Setup](#project-setup)
  - [Emulator](#emulator)
  - [Running Tests](#running-tests)
  - [Project Structure](#project-structure)
- [Tasks To Complete](#tasks-to-complete)
- [Submitting Your Assessment](#submitting-your-assessment)

## Overview

End-to-end tests for the Bible Study Notebook Android app, written with [Maestro](https://maestro.dev).

### The Scenario

You have inherited an end-to-end mobile testing framework for a new app. A few tests are broken and coverage needs to be added for newer app features. There are also opportunities for additional testing capabilities. You should spend no more than 4 hours on this challenge.

### Project Setup

- **Java 17 or newer.** Check with `java -version`.
- **An Android emulator,** from Android Studio's Device Manager, with `adb` on your PATH. Check with `adb devices`.
- **[Maestro CLI](https://docs.maestro.dev/maestro-cli/how-to-install-maestro-cli)**

  ```sh
  curl -Ls "https://get.maestro.mobile.dev" | bash
  ```

  Then open a new terminal and check with `maestro --version`. See the [Maestro installation docs](https://docs.maestro.dev) for other options.
- **Maestro Studio** (optional, but useful for finding elements). This is a desktop app; download the installer from [maestro.dev](https://maestro.dev/).

### Emulator

1. Start the emulator and wait for the home screen.
2. The app's APK is already at `app/bible-study-notebook.apk`.
3. Install it:

   ```sh
   ./scripts/install-app.sh
   ```

### Running tests

```sh
./scripts/run-tests.sh                                       # every test
./scripts/run-tests.sh maestro --include-tags smoke          # the smoke set
./scripts/run-tests.sh maestro/tests/topics                  # one folder
./scripts/run-tests.sh maestro/tests/topics/rename_topic.yaml   # one test
```

The script calls `maestro test` and writes:

- `reports/junit.xml`, a JUnit report of the run
- `reports/debug/`, Maestro's logs, plus screenshots of any failures

You can also call Maestro directly, for example `maestro test maestro/tests/topics/rename_topic.yaml`.

### Project structure

```text
app/                  Put the APK here (not committed)
maestro/
  config.yaml         Which flows run
  tests/              Test flows, by feature
  subflows/           Reusable steps
reports/              Run output (not committed)
scripts/
  install-app.sh      Installs the APK on the emulator
  run-tests.sh        Runs Maestro and writes reports
```

## The Challenge

### Tasks To Complete

1. Fix the suite (~45 min): repair broken and flaky tests, explain each cause, and recognize one failure that’s a real app bug.
2. Add 2-3 tests (~60 min): based on the app’s functionality, choose the features you would prioritize. Follow the repo’s established patterns.
3. Build something new (~45–60 min): add a new capability, such as data-driven tests, a flakiness checker, or testing a device-specific capability such as accessibility, dark mode, or auto-rotate.
4. Report (~20–30 min):
   - Your reasoning for prioritizing the features you chose in Task 2
   - Bug reports for problems found in the tests or in the app
   - How you would plan to execute this suite in CI
   - Do not use AI to generate this report, it should be your writing

### Submitting Your Assessment

Thank you for taking the time to complete the Mobile Quality Engineer Interview Take Home Assessment.

How to Submit Your Work

1. Start your own private repository from the challenge repo template.
2. Commit your work on top of that first commit. Please keep it private and don't open pull requests against it.
3. Once completed, share the private GitHub repository with @tiffanywilson, @lucasstorti, @jeffikus.
4. Reply to your Take Home Assessment email to confirm your submission, including the GitHub repo link. We'll reply to confirm we've received your submission within a week and give you an anticipated timeline for review.

Note: At BibleProject, we value thoughtfulness and creativity. We see the value in AI tooling and don’t mind you using them to generate code for this assignment. If you choose to do so, please include with your submission details on what tools and models you used and how you chose to utilize them. Keep in mind that you should understand the changes you've made and be able to answer questions about the system. We do ask that any writing, such as your report, is done by you.
