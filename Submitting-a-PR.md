# Checklist

* Fork this repository
* Make changes and push to fork
  * Make sure that tests, linting, etc. pass by running `tox` locally
  * New code shall have [typing hints](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)
  * Update documentation if needed
  * PR cannot be merged if any check in `tox` fails
* Open a new PR
  * If you are fixing a bug, please reference it with "Fixes #<number>." in commit message or pull request message to connect them
  * Prefix the commit message with a topic, see [topics](#topics)
* Await review comments
* Fix potential comments
* Wait for PR being merged

## Topics

To make it easier to see where a commit makes changes, add a prefix topic to the commit message. Here are a few topics that are used (suggest new if necessary):

| Topic | What/where you have changed |
| ----- | --------------------------- |
| mrp   | Something related to `MRP`, likely in `pyatv/mrp`.
| dmap  | Something related to `DMAP`, likely in  `pyatv/mrp`.
| airplay | Something related to `AirPlay`, likely in `pyatv/airplay`.
| docs | Documentation in `docs`.
| cq | Code Quality, e.g, clean ups, added documentation, refactoring.
| gha | GitHub Actions (`.github/workflows`).
| if | Interface related changes (e.g. `pyatv/interface.py`).
| scan | Scanning related code, likely `pyatv/__init__.py`.

Try so split changes over multiple commits if possible, to keep them small (e.g. one for adding interface, one for implementing `MRP`, one for `DMAP` and one for documentation).

Some examples of first lines in commit messages:

```
cq: Add typing hints to public interface
cq: Handle invalid credentials
cq: Remove need for ed25519
if: Add interface for device information
```

# Known Issues

There are currently two known issues with GitHub Actions:

* The "Upload coverage to Codecov" sometimes fails due to connection timeout. Re-run jobs until step succeeds. See https://github.com/codecov/codecov-action/issues/37 for details.

* pytest sometimes fails with an "internal error". Reason is still unknown, restart jobs until it succeeds.