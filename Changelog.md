This change log tracks the releases on our [pilot server](https://recodex.mff.cuni.cz/). Since ReCodEx is composed of many components, we also provide a table of component versions that work together in stable releases.

| Date | [web-app](https://github.com/ReCodEx/web-app/releases) | [core-api](https://github.com/ReCodEx/api/releases) | [worker](https://github.com/ReCodEx/worker/releases) | [broker](https://github.com/ReCodEx/broker/releases) | [monitor](https://github.com/ReCodEx/monitor/releases) | [cleaner](https://github.com/ReCodEx/cleaner/releases) |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|
| 7.8.2023    |  v2.7.0  |  v2.7.0  |  v1.7.4  |  v1.4.0  |  v1.0.1  |  v1.2.0  |
| 23.4.2023   |  v2.6.0  |  v2.6.0  |  v1.7.4  |  v1.4.0  |  v1.0.1  |  v1.2.0  |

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
