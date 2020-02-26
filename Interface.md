This page covers toptics regarding the public interface provided to developers using `pyatv`.

# All Interfaces

The external interface is documented in the [user documentation](https://postlund.github.io/pyatv//development/api_reference/) (no need do duplicate it here). Everything else should be considered private, with some exceptions listed under [Known Issues](#known-issues).

In general these interfaces shall not be altered in such a way that it breaks conformity with released versions of `pyatv`. It is however OK to change an interface on `master` that has not yet been released as part of the development cycle.

If a breaking change must be made:
* Create issue describing the breaking change, add the `breaking change` label
* Update the [Migration](https://postlund.github.io/pyatv/support/migration/) page
* Make sure this change is clearly marked in `CHANGES.md` (responsibility of @postlund)

## Known Issues

Here are known issues regarding the public interface:

* No typing is available in the interface and some interfaces might be missing ([#249](https://github.com/postlund/pyatv/issues/249))
* The `convert.py` module is borderline public/internal ([#469](https://github.com/postlund/pyatv/issues/469))

# Modifying the Interface

TBBD

## Adding a new Interface

TBD

## Changing Existing Interface

TBD
