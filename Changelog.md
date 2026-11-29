This change log tracks the releases on our [pilot server](https://recodex.mff.cuni.cz/). Since ReCodEx is composed of many components, we also provide a table of component versions that work together in stable releases.

The [sis-web-app](https://github.com/ReCodEx/SIS-ext-webapp) and [sis-core](https://github.com/ReCodEx/SIS-ext-core) are modules of the SIS-CodEx extension that are used for data integration with [CUNI](https://cuni.cz/) [SIS](https://is.cuni.cz/studium/index.php). Non-CUNI users (i.e., practically everyone) may simply ignore these modules.

| Date | [web-app](https://github.com/ReCodEx/web-app/releases) | [core-api](https://github.com/ReCodEx/api/releases) | [worker](https://github.com/ReCodEx/worker/releases) | [broker](https://github.com/ReCodEx/broker/releases) | [monitor](https://github.com/ReCodEx/monitor/releases) | [cleaner](https://github.com/ReCodEx/cleaner/releases) | [sis-web-app](https://github.com/ReCodEx/SIS-ext-webapp) | [sis-core](https://github.com/ReCodEx/SIS-ext-core) |
| --- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 29.11.2026  |  v2.**24**.0 |  v2.**24**.0 |  v2.0.0      |  v1.4.0  |  v1.3.0      |  v1.3.0      | v1.1.1     | v1.1.1     |
| 19.11.2026  |  v2.**23**.0 |  v2.23.0     |  v2.0.0      |  v1.4.0  |  v1.3.0      |  v1.3.0      | v1.1.**1** | v1.1.**1** |
| 9.10.2026   |  v2.22.0     |  v2.**23**.0 |  v**2.0.0**  |  v1.4.0  |  v1.3.0      |  v1.3.0      | v1.1.0     | v1.1.0     |
| 17.5.2026   |  v2.**22**.0 |  v2.**22**.0 |  v1.9.1      |  v1.4.0  |  v1.3.0      |  v1.3.0      | v1.1.0     | v1.1.0     |
| 20.3.2026   |  v2.**21**.0 |  v2.**21**.0 |  v1.9.1      |  v1.4.0  |  v1.3.0      |  v1.3.0      | v1.1.0     | v1.1.0     |
| 13.2.2026   |  v2.**20**.0 |  v2.**20**.0 |  v1.9.1      |  v1.4.0  |  v1.**3**.0  |  v1.3.0      | v1.**1**.0 | v1.**1**.0 |
| 14.12.2025  |  v2.**19**.0 |  v2.**19**.0 |  v1.9.1      |  v1.4.0  |  v1.2.0      |  v1.3.0      | v1.0.0     | v1.0.0     |
| 26.9.2025   |  v2.**18**.0 |  v2.**18**.0 |  v1.9.1      |  v1.4.0  |  v1.2.0      |  v1.3.0      | **v1.0.0** | **v1.0.0** |
| 20.7.2025   |  v2.17.0     |  v2.17.0     |  v1.9.**1**  |  v1.4.0  |  v1.**2.0**  |  v1.**3**.0  | v0.1.0     | v0.1.0     |
| 9.6.2025    |  v2.**17**.0 |  v2.**17.0** |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | v0.1.0     | v0.1.0     |
| 16.4.2025   |  v2.**16.0** |  v2.16.**1** |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | v0.1.0     | v0.1.0     |
| 1.4.2025    |  v2.15.**2** |  v2.**16**.0 |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | v0.1.0     | v0.1.0     |
| 18.2.2025   |  v2.15.1     |  v2.15.0     |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | **v0.1.0** | **v0.1.0** |
| 14.2.2025   |  v2.15.**1** |  v2.15.0     |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | ---        | ---        |
| 13.2.2025   |  v2.**15**.0 |  v2.**15**.0 |  v1.9.0      |  v1.4.0  |  v1.1.1      |  v1.2.0      | ---        | ---        |

## 29.11.2026
- Limiting the number of concurrent uploads so React won't get overwhelmed by simultaneous updates.
- Upgrading and fixing the Swagger generator and OpenAPI documentation.
- Updating email templates so the emails look less like spam.
- Fixing several bugs.
- Enforcing light mode on the entire application.

## 19.11.2026
- Fixing bugs and security issues.

## 9.10.2026
- The worker now supports two sandboxes (isolate v2 and new [ReCodEx Guardian](https://github.com/ReCodEx/guardian), which is our new default.
- Code API no longer specifies the sandbox in job config, but the worker has a new `sandbox` parameter in its config file.
- Core API module now supports PHP 8.5 (recommended); support for PHP 8.3 and older was dropped.

## 17.5.2026
- Extending exam lock from strict/regular to four types (restricted, accepted, reviewed, and visible).
- Restricting the number of solution files that can be displayed in solution detail and source code pages.
- Fixing OpenAPI (Swagger) generator and specification.
- Fixing bug in zip content retrieval and visualization.
- New way of generating the version file to properly report the API version.


## 20.3.2026
- Solving problems with a large amount of data (solutions, files) on various pages
- Optimizing ACL for faster data loading
- Fixing various UI issues (progress bar, shortcut keys...)
- Upgrading JWT lib (!!! new secret key must be at least 32 chars long !!!)

## 13.2.2026
- Adding a "logout from all sessions" button and short session option to login forms (so users can work more safely on public PCs).
- Adding syntax highlighting selection to source code dialogs.
- Various minor Ux improvements and bug-fixes.
- Adding an endpoint that looks up a user by an external id (simpler CLI scripts for filling users in groups).
- Handling possible race conditions in exam creation by a retry mechanism.
- Fixing swagger generator, some endpoint annotations, and generating new OAPI docs.
- Monitor component upgraded to work with websockets 14+.
- Sis-ext has a new admin interface for planting and archiving semestral groups.

## 14.12.2025
- Merging supplementary and attachment files into exercise files (attachment files are deprecated, old links work for now, but they will be removed in the future)
- Creating exercise file links as a replacement for attachment files (each link has a unique `key` and occurrences of `%%key%%` in the exercise/assignment texts are replaced with proper download links in the webapp)
- Enabling partial assignment sync from the exercise (texts and configuration can now be synced separately)
- Better editor for larger markdown text (assignment specification) and allowing fallback to simple <textarea>
- Various minor visual and ux improvements, enabling new C# projects in webapp forms, custom FAQ sites
- Adding cookie-based authentication to simplify ACL checking for in-browser file downloads
- Dependency upgrades for core and webapp modules, new Adminer version
- Webapp is dropping support of Node.js 20 (only 22+ is supported now)

### Important migration notes for v2.19:

Before continuing, please do not forget to perform database migration (`./bin/console migrations:migrate`) as usual.

**1. Please, update your configuration:**
In `<ReCodEx-core-api-root>/app/config/config.local.neon`, add a new parameter under `parameters` -> `accessManager` as follows:
```
    tokenCookieName: 'recodex_accessToken'
```
The value of the parameter needs to be combined as the key specified in your web-app `env.json` config under the `PERSISTENT_TOKENS_KEY_PREFIX` key (the default is `recodex`) and `_accessToken` suffix. This modification is necessary to enable cookie-based authentication, which is required for the proper download of the new exercise file attachments (implemented by the exercise file links mechanism) when restrictions on authenticated users are imposed by the links.

**2. Additional migration of the attachment files** into exercise files with appropriate links is necessary. This will not only update data in the database, but also copy necessary files in the file storage (from attachments to hash storage) as well.
Please note that **attachment files are now deprecated** and will be removed in future versions.

The following command was implemented to facilitate the file migration:
```
./bin/console exercises:convert-attachments
```
When executed without additional parameters, the command will assess the situation, but not perform any modifications. When ready, execute it with `--forReal` option, which will actually make the changes.
Important additional options you might want to provide:
- `--apiBase https://<your.recodex.domain>/api` -- This is important, especially if performing a test migration on a server, where the data from your production are copied, but the testing server has a different domain in the configuration. If the right API URL (that is used in attachment file links) is set in the ReCodEx core-api module configuration, this argument is not necessary.
- `--missingLog ~/rex-missing.csv` -- saves a CSV report with missing attachment files to the given file path, so it can be processed later (the users may be informed).
- `--invalidLog ~/rex-invalid.csv` -- saves a CSV report about invalid file links used in the exercise texts to the given file path, so it can be processed later (the users may be informed).
- `--notSyncedLog ~/rex-notsync.csv` -- saves a CSV report listing assignments that are not synchronized (and their exercises have attachment files) to the given file path, so it can be processed later (the users may be informed).
- Additionally, arguments `-v`, `-vv`, or `-vvv` can be used to increase the verbosity of the output (recommended at least for the trial run).


## 26.9.2025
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
