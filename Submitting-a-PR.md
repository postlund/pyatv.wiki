# Checklist

* Fork this repository
* Make changes and push to fork
  * Make sure that tests, linting, etc. pass by running `tox` locally
  * Update documentation if needed
  * PR cannot be merged if any check in `tox` fails
* Open a new PR
  * If you are fixing a bug, please reference it with "Fixes #<number>." in commit message or pull request message to connect them
* Await review comments
* Fix potential comments
* Wait for PR being merged

# Known Issues

There are currently two known issues with GitHub Actions:

* The "Upload coverage to Codecov" sometimes fails due to connection timeout. Re-run jobs until step succeeds. See https://github.com/codecov/codecov-action/issues/37 for details.

* pytest sometimes fails with an "internal error". Reason is still unknown, restart jobs until it succeeds.