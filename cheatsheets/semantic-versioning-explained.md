Cheat sheet for the video [Semantic Versioning Explained: Why a Safe Update Still Breaks](https://www.youtube.com/watch?v=t6wx43lHBuA) · [read the full page](https://kuzscotech.github.io/kush-exe/semantic-versioning-explained/)

## What the three numbers promise

| Slot | Bump it when | Promise |
|---|---|---|
| MAJOR | You make incompatible API changes | Your code may break |
| MINOR | You add functionality in a backward compatible manner | Old code keeps working |
| PATCH | You make backward compatible bug fixes | Old code keeps working |

- The promise covers only a public API the maintainer has declared.
- Major version zero (0.y.z) is for initial development: anything may change at any time.

## What the caret allows in npm

| Range | Accepts | Stops before |
|---|---|---|
| ^1.2.3 | 1.2.3 and anything later | 2.0.0 |
| ^0.2.3 | 0.2.3 and anything later | 0.3.0 |
| ^0.0.3 | 0.0.3 only | 0.0.4 |

- The caret allows changes that do not modify the left-most non-zero number.
- Caret and tilde ranges are package-manager rules, not part of the SemVer spec.
- npm adds the caret by default: installing a package at 1.2.3 saves it as ^1.2.3, which allows minor upgrades.
- Setting save-prefix to ~ allows only patch upgrades.
- `--save-exact` saves the exact version.

## Habits before you update

- Commit your lockfile. package-lock.json records the exact dependency tree, so later installs are identical.
- A project lockfile would not protect someone running a tool fresh with npx, because lockfiles are not published with a package.
- Read the changelog, then run your tests, even for a patch. About one in five breaks in the npm study (21.9%) was not documented in an issue, pull request or changelog.
- Give your coding agent the same rule: no merge until tests pass, whatever the label says. Microsoft's advice is to require CI to pass on every dependency branch, so a patch gets the same checks as a major release.
- Treat a version number as a heads-up, not a guarantee.

## The case in the video

- April 25, 2020: is-promise 2.2.0, a minor release, was published at 15:03 UTC. The working fix, 2.2.2, came at 18:08 UTC, about 3 hours 5 minutes later.
- The function did not change. The package.json gained "type": "module" and a malformed "exports" field.
- The caret reached it through a chain: create-react-app 3.4.1, inquirer 7.0.4, run-async, then is-promise ^2.1.0.
