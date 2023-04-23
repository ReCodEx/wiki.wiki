This change log tracks the releases on our [pilot server](https://recodex.mff.cuni.cz/). Since ReCodEx is composed of many components, we also provide a table of component versions that work together in stable releases.

| Date | [web-app](https://github.com/ReCodEx/web-app/releases) | [core-api](https://github.com/ReCodEx/api/releases) | [worker](https://github.com/ReCodEx/worker/releases) | [broker](https://github.com/ReCodEx/broker/releases) | [monitor](https://github.com/ReCodEx/monitor/releases) | [cleaner](https://github.com/ReCodEx/cleaner/releases) |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|
| 23.4.2023   |  v2.6.0  |  v2.6.0  |  v1.7.4  |  v1.4.0  |  v1.0.1  |  v1.2.0  |


## 23.4.2023
Interface for plagiarism detection and visualization added. The interface uses 3rd party comparator (the sources need to be downloaded via API and similarities uploaded back by a detection tool). Currently, an ecosystem of [solution downloader](https://github.com/ReCodEx/utils/tree/master/solution-downloader) and [detection manager](https://github.com/ReCodEx/utils/tree/master/plagiarisms) tools from [ReCodEx utils](https://github.com/ReCodEx/utils), which are both implemented on top of [ReCodEx CLI](https://github.com/ReCodEx/cli) is implemented and being tested. The code comparator (comparatrix) invoked by the detection manager is not published yet.


# Older Versions

* [[Changelog 2022]]
* [[Changelog 2021]]
* [[Changelog 2020]]
* [[Changelog 2019]]
* [[Changelog 2018]]
