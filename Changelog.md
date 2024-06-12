This change log tracks the releases on our [pilot server](https://recodex.mff.cuni.cz/). Since ReCodEx is composed of many components, we also provide a table of component versions that work together in stable releases.

| Date | [web-app](https://github.com/ReCodEx/web-app/releases) | [core-api](https://github.com/ReCodEx/api/releases) | [worker](https://github.com/ReCodEx/worker/releases) | [broker](https://github.com/ReCodEx/broker/releases) | [monitor](https://github.com/ReCodEx/monitor/releases) | [cleaner](https://github.com/ReCodEx/cleaner/releases) |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|
| 12.6.2024   |  v2.11.1 |  v2.11.1 |  v1.8.0  |  v1.4.0  |  v1.1.1  |  v1.2.0  |
| 25.5.2024   |  v2.11.0 |  v2.11.0 |  v1.8.0  |  v1.4.0  |  v1.1.1  |  v1.2.0  |
| 31.12.2023  |  v2.10.0 |  v2.10.0 |  v1.8.0  |  v1.4.0  |  v1.1.1  |  v1.2.0  |
| 3.11.2023   |  v2.9.1  |  v2.9.1  |  v1.8.0  |  v1.4.0  |  v1.1.1  |  v1.2.0  |
| 7.10.2023   |  v2.9.0  |  v2.9.0  |  v1.8.0  |  v1.4.0  |  v1.1.1  |  v1.2.0  |
| 22.8.2023   |  v2.8.0  |  v2.8.0  |  v1.8.0  |  v1.4.0  |  v1.1.1  |  v1.2.0  |
| 7.8.2023    |  v2.7.0  |  v2.7.0  |  v1.7.4  |  v1.4.0  |  v1.0.1  |  v1.2.0  |
| 23.4.2023   |  v2.6.0  |  v2.6.0  |  v1.7.4  |  v1.4.0  |  v1.0.1  |  v1.2.0  |

## 12.6.2024
- Adding edit dialog for the description of reference solutions
- Implementing alternative view of output (judge) logs (modal window)
- Showing relative time always in numeric, avoiding misunderstandings with 'yesterday'
- Better error reporting for external authentication failures
- Fixing bugs and visibility issues related to ACLs.
- Refactoring, removing obsolete things, performance optimizations
- Adding PHP 8.3 to CI actions, upgrading CI to the latest LTS Ubuntu, fixing dependencies 

## 25.5.2024
- Adding exam flags to groups and assignment
- Implementing a secure mode for exams in groups (including user IP lock mode)
- Improving security (logs, support for audits)

## 31.12.2023
- Improving visualization of plagiarism similarities over multiple files and adjusting plagiarism-detection API.
- Improving submission failure reporting.
- Fixing minor issues with review comment forms.

## 3.11.2023
- Implementing submission lockout mode (in core-api configuration).
- Adjusting ACLs.
- Fixing bugs.

## 7.10.2023
- Redesigning status icon for assignment solutions.
- Adding notification action button to exercise-related pages.
- Enabling judge selection for Prolog environment.
- Adjusting token generation form and adding plagiarism and ref-solution scopes.
- Changing how the users:remove-inactive command should work (disabling users first).

## 22.8.2023
- Adding admins of exercises (associated maintainers who have the same privileges as the author) and allowing changing the author of an exercise.
- Adding archived states to exercises (similar but not directly related to archived groups), updating exercise visualization (archived exercises are not listed by default).
- Adding visibility property to reference solutions (private, public, promoted). Current solutions are migrated to be public, but new solutions will be private (breaking BC!).
- Minor ux improvements.
- Boost filesystem dependency removed from worker (replaced with `std::filesystem`).
- Monitor updated to be compatible with Python 3.11.

## 7.8.2023
- Updating yarn and composer packages (migration to React 18 and React Router 6, API switched to PHP 8.2).
- Enabling summary review comments and adding a comment thread to the solution source codes page.
- Many minor UI and UX improvements (especially visualization of assignment solutions and their lists).
- Fixing bugs and performance optimizations.
- Mail configuration (in `core-api` module) changed (**breaking BC**, see [`config.local.neon.example`](https://github.com/ReCodEx/api/pull/446/files#diff-b5c45a98882371543bdc7b738659a0874257eb85cd283430be124902179a13a3) change).

## 23.4.2023
Interface for plagiarism detection and visualization added. The interface uses 3rd party comparator (the sources need to be downloaded via API and similarities uploaded back by a detection tool). Currently, an ecosystem of [solution downloader](https://github.com/ReCodEx/utils/tree/master/solution-downloader) and [detection manager](https://github.com/ReCodEx/utils/tree/master/plagiarisms) tools from [ReCodEx utils](https://github.com/ReCodEx/utils), which are both implemented on top of [ReCodEx CLI](https://github.com/ReCodEx/cli) is implemented and being tested. The code comparator (comparatrix) invoked by the detection manager is not published yet.


# Older Versions

* [[Changelog 2022]]
* [[Changelog 2021]]
* [[Changelog 2020]]
* [[Changelog 2019]]
* [[Changelog 2018]]
