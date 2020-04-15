
# Setting up a New Environment

## Linux/macOS/*NIX

You can run the script `scripts/setup_dev_env.sh` to set up a complete development environment. It will make sure that everything works as expected by running `tox`, building documentation (with docker), etc.

```shell
$ ./scripts/setup_dev_env.sh
```

## Windows

There's no helper script for windows, but you can get started manually like this:

```shell
$ git clone https://github.com/postlund/pyatv.git
$ cd pyatv
$ python3 -m venv venv
$ source venv/Scripts/activate
$ python setup.py develop
$ pip install tox
$ pip install -r requirements_test.txt
$ tox
```

# Testing Changes

If you followed the instructions above, then `pyatv` will be installed as "develop". This means that you can keep doing updates without having to do `python setup.py install` between changes.

## Testing with tox

To test everything, just run `tox`:

```shell
$ tox
```

This will make sure that tests pass, you have followed coding guidelines (pylint, flake8, etc), verify protobuf messages and generate coverage data. You can run steps indiviually as well:

| What | Command |
| ---- | ------- |
| Unit tests | tox -e py{35,36,37,38}
| Code style | tox -e lint
| Generated Code | tox -e generated
| Documentation | tox -e docs

## Updating protobuf Definitions

If you have made changes to the protobuf messages in `pyatv/mrp/protobuf`, you can make sure everything is updated by running:

```shell
$ ./scripts/protobuf.py --download generate
```

See [[Protobuf]] for more details.

## Running Tests

Recommended way to run unit tests:

```shell
$ pytest --log-level=debug --disable-warnings
```

Warnings are disabled because of deprecated `loop` argument in lots of places. This flag will be lifted eventually. See [[Testing]] for details regarding tests.

## Re-formatting code

All python code is formatted using [black](https://github.com/psf/black), so you don't have to care about how the code looks. Just let black take care of it:

```shell
$ black .
All done! ✨ 🍰 ✨
77 files left unchanged.
```

Code formatting is checked by `tox`, so it's not possible to check in code if it doesn't comply with black.

## Documentation

**NB: This step currently requires docker and is only tested on Linux!**

To build the documentation, just run:

```shell
$ ./scripts/build_doc.sh build
```

You can also serve a local running web server that performs incremental updates by running:

```shell
$ ./scripts/build_doc.sh serve
```

Navigate to [http://localhost:4000](http://localhost:4000) to see the result.

The `lint` environment (`tox -e lint`) will do basic spell checking of the documentation (and code) using [codespell](https://github.com/codespell-project/codespell).