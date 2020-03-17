Here are some convenient commands in short form:

| Command | What
| ------- | ----
| pytest --disable-warnings --log-level=debug -k XXX | Run tests matching XXX
| black . | Re-format code with black
| ./scripts/protobuf.py --download generate | Update protobuf definitions
| ./scripts/build_doc.sh serve | Serve web server with documentation at [http://127.0.0.1:4000](http://127.0.0.1:4000)
| ./scripts/api.sh generate | Update generate API `documentation in docs/api`
| ./scripts/features.sh | Generate `pyatv.const.FeatureName` (you need to copy-paste it) and print next free index