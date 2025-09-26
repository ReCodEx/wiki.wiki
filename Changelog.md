This change log tracks the releases on our [pilot server](https://recodex.mff.cuni.cz/). Since ReCodEx is composed of many components, we also provide a table of component versions that work together in stable releases.

The [sis-web-app](https://github.com/ReCodEx/SIS-ext-webapp) and [sis-core](https://github.com/ReCodEx/SIS-ext-core) are modules of the SIS-CodEx extension that are used for data integration with [CUNI](https://cuni.cz/) [SIS](https://is.cuni.cz/studium/index.php). Non-CUNI users (i.e., practically everyone) may simply ignore these modules.

| Date | [web-app](https://github.com/ReCodEx/web-app/releases) | [core-api](https://github.com/ReCodEx/api/releases) | [worker](https://github.com/ReCodEx/worker/releases) | [broker](https://github.com/ReCodEx/broker/releases) | [monitor](https://github.com/ReCodEx/monitor/releases) | [cleaner](https://github.com/ReCodEx/cleaner/releases) | [sis-web-app](https://github.com/ReCodEx/SIS-ext-webapp) | [sis-core](https://github.com/ReCodEx/SIS-ext-core) |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 26.9.2025   |  v2.**18**.0 |  v2.**18**.0 |  v1.9.1      |  v1.4.0  |  v1.2.0      |  v1.3.0      | **v1.0.0** | **v1.0.0** |
| 20.7.2025   |  v2.17.0     |  v2.17.0     |  v1.9.**1**  |  v1.4.0  |  v1.**2.0**  |  v1.**3**.0  | v0.1.0     | v0.1.0     |
| 9.6.2025    |  v2.**17**.0 |  v2.**17.0** |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | v0.1.0     | v0.1.0     |
| 16.4.2025   |  v2.**16.0** |  v2.16.**1** |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | v0.1.0     | v0.1.0     |
| 1.4.2025    |  v2.15.**2** |  v2.**16**.0 |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | v0.1.0     | v0.1.0     |
| 18.2.2025   |  v2.15.1     |  v2.15.0     |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | **v0.1.0** | **v0.1.0** |
| 14.2.2025   |  v2.15.**1** |  v2.15.0     |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | ---        | ---        |
| 13.2.2025   |  v2.**15**.0 |  v2.**15**.0 |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | ---        | ---        |

## 26.9.2025**
- SIS integration has been moved into an extension (removed from UI, deprecated in core-api).
- SIS integration release 1.0: Now handling user data synchronization, joining groups (students), creating/binding groups from/to SIS events (teachers), and external attributes management (system admins).
- Additional improvements in API endpoint annotations and parameter verifications.
- Webapp updated for Nodejs 22.x.

## 20.7.2025
- Adding support for RHEL10-compatible builds.
- **!! Monitor and Cleaner will support only el10 packages now !!** (user previous versions for el9)
- Monitor and Cleaner were converted to modern Python .toml configuration (build and deployment).
 
## 9.6.2025
- Improving visualization of locked (and unlocked) students during exams, adding translated IPs.
- Adding swagger (OpenAPI) specification (now available at [https://recodex.github.io/api/](https://recodex.github.io/api/))
- Fixing visualization problems (displaying unauthorized content to users) and typos in the UI.
- Adding PySpark into standard runtime environments.

## 16.4.2025
- Updating user invitation and creation forms to check for user name duplicates (forcing the user to check and verify users with the same name).
- Fixing async email validation so the user invitation and creation form properly show an early warning when an email is already taken.
- Adding info about plagiarism checks (for assignment solutions) even when no similar solutions were detected.
- Improving the behavior of text snippets in code reviews.
- Improving the behavior of the fetch-abort and its visualization during page transitions.
- Sorting tables remember the selected sorting column in the local storage.
- Fixing UUID validation for IDs in path parameters
- Major code cleanup in core module (fixing deprecated warnings).

## 1.4.2025
- Fixing the rendering issue that was slowing down transitions between pages.
- API changed the endpoint specification and parameter verification system.
- Tools for generating OpenAPI specification added.

## 18.2.2025
- SIS-CodEx extension released (enables synchronization of user profile with SIS)

## 14.2.2025
- Fixing bugs.
- Downgrading React to 18 (19 not bundling properly).

## 13.2.2025
- Adding support for ReCodEx 3rd-party extensions.
- Adding support for additional external IDs.
- Fixing appearance for narrow screens and sidebar handling.
- Adding snippets for smarter copy-pasting (parts of) review comments.
- Various UI/UX improvements.


# Older Versions

* [[Changelog 2024]]
* [[Changelog 2023]]
* [[Changelog 2022]]
* [[Changelog 2021]]
* [[Changelog 2020]]
* [[Changelog 2019]]
* [[Changelog 2018]]
