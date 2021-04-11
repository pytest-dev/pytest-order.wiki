Follow these steps if you want to make a new pytest-order release:
- Create a `version-<VERSION>` branch from upstream/main (for example `version-1.2.3`). Note that this project follows semantic versioning.
- Update [CHANGELOG.md](https://github.com/pytest-dev/pytest-order/blob/main/CHANGELOG.md) and the version in [`__init__.py`](https://github.com/pytest-dev/pytest-order/blob/main/pytest_order/__init__.py).
- Push a branch with the changes.
- Once all builds pass, create a [new GitHub release](https://github.com/pytest-dev/pytest-order/releases/new). Select the created release branch and version tag that follows the naming schema `v<VERSION>`, e.g. `v1.2.3`. This will create a [PyPi release](https://pypi.org/project/pytest-order/) and the [release documentation](https://pytest-dev.github.io/pytest-order/stable/).
- Merge the changes back to the main branch and adapt the main branch version if needed (for example `1.3.dev0`).


