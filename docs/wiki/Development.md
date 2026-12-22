# Development

How to work on the theme: setting up a clone, the Composer scripts, and the checks a pull request runs. The issue-to-merge path (an issue, a branch linked to it, a pull request to `master` with a test plan) is in the [contributing guide](https://github.com/UAMS-Web/medicine-uams/blob/master/CONTRIBUTING.md).

Written against v1.0.2, without the `functions.php` file, its test and its mutation path that v1.0.2 still carries and `master` removes for the next release.

## Setting up

1. Clone the repository and install the development dependencies with `composer install`. Nothing in `require` is installed into the theme at run time: every package is a development dependency (Pest, Brain Monkey, PHPStan with the WordPress extension and stubs, Rector and Pint).
2. Run `composer test` to confirm the suite passes.

The suite needs no WordPress install and no database: WordPress functions are mocked with Brain Monkey.

The spell check is the one Node tool: run `npm ci` once, then `npm run spell`. It needs Node 22.18 or later, and a word it flags is reworded before it is added to a dictionary.

## Composer scripts

| Script | What it runs |
| --- | --- |
| `composer test` | The Pest unit suite in `tests/Unit/` |
| `composer mutate` | Pest mutation testing over `thinstrip.php`, naming its test file |
| `composer stan` | PHPStan, configured in `phpstan.neon.dist` |
| `composer test:pint` | Pint in check mode; `composer pint` applies the formatting |
| `composer test:refactor` | Rector's gating profile as a dry run; `composer refactor` applies it |
| `composer test:refactor:sweep` | Rector's sweep profile as a dry run; `composer refactor:sweep` applies it, and its diff is reviewed by hand |

**Note:** `composer mutate` names the test files on purpose. The unit bootstrap loads Patchwork, and a mutation child that scans `tests/Unit` for tests dies and is scored as a kill.

## Tests

| Test file | What it pins |
| --- | --- |
| `tests/Unit/ThinstripTest.php` | The header markup `thinstrip.php` prints |

Before changing code that has no test, add one that captures what it does now; the contributing guide describes the order.

## Checks on a pull request

The `CI` workflow calls the shared job chain in [`UAMS-Web/uams-ci-workflows`](https://github.com/UAMS-Web/uams-ci-workflows) at a release tag. The chain's jobs include Pest, mutation testing on the changed files, PHPStan, Pint, Rector, a PHP 8.2 parse of every shipped PHP file, Composer validation, the download-archive check and the checks on the synced agent files. The workflow adds one job of its own, `Spell check`, which runs `npm run spell`. This repository's own `CI` job passes only when the whole chain and the spell check succeeded, and it is the check `master` requires, together with `Attribution footer` and `Closing keywords` on the pull request body.

A full mutation run also runs weekly on a schedule.

Three more workflows run beside `CI`, and `master` requires none of them:

| Workflow | When it runs | What it does |
| --- | --- | --- |
| `Assign author` | A pull request opens or merges | Assigns the pull request, and at the merge the issues it closes, to its author |
| `Check commit session links` | A pull request opens or gets a push | Fails when a commit message carries a trailer linking to a tool session |
| `Check issue types` | Weekly, and by hand | Fails, listing the numbers, when an open issue has no issue type |

Each one is an unedited copy of a template in `.claude/skills/`, and the chain's `Synced files` job fails when a copy differs.

## What ships

`.gitattributes` keeps the GitHub download to `style.css`, `thinstrip.php` and `screenshot.png`. A new file the theme runs needs its own `-export-ignore` line in the same change, or it is missing from the download; the download-archive check reports any file that ships and should not.

## The wiki

These pages live in `docs/wiki/` and are published by the `Publish wiki` workflow on each published release, and by hand. Each publish replaces the whole wiki with the folder, so a page edited in the browser is lost at the next publish.
