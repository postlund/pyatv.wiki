This pages intends to shed some light on the general architecture in `pyatv`. It is work-in-progress, feel free to make improvements or open an [issue](https://github.com/postlund/pyatv/issues/new?assignees=&labels=question&template=question-or-idea.md&title=) if you need clarifications.

# General Overview

A lot circles around the external interface in `pyatv`, which is defined in `interface.py`. This is the interface that a developer gets once connected to a device with `pyatv.connect`. The hierarchy is more or less:

```
pyatv.connect -> interface.AppleTV

  interface.AppleTV:

    def device_info(self) -> DeviceInfo
    def service(self) -> BaseService
    def remote_control(self) -> RemoteControl
    def metadata(self) -> Metadata
    def push_updater(self) -> PushUpdater
    def stream(self) -> Stream
    def power(self) -> Power
    def features(self) -> Features
```

The abstract interface `interface.AppleTV` is implemented by each protocol. DMAP implementation is in `pyatv/dmap/__init__.py` and MRP implementation in `pyatv/mrp/__init__.py`. Each protocol must implement all interfaces.

## Feature Availability

The [Features](Interface#features) interface is used to signal if interfaces are actually supported or features are available. A feature that is not supported by a device shall raise `exceptions.NotSupportedError` when called and `const.FeatureState.Unsupported` when calling `features.get_feature`.

## Code Tree

This listing is generated with `tree -P '*.py' pyatv -I '__pycache__|*_pb2.py'`:

```shell
pyatv
├── airplay
│   ├── auth.py
│   ├── __init__.py
│   ├── pairing.py
│   ├── player.py
│   └── srp.py
├── conf.py
├── const.py
├── convert.py
├── dmap
│   ├── daap.py
│   ├── __init__.py
│   ├── pairing.py
│   ├── parser.py
│   ├── tag_definitions.py
│   └── tags.py
├── exceptions.py
├── helpers.py
├── __init__.py
├── interface.py
├── __main__.py
├── mrp
│   ├── auth.py
│   ├── chacha20.py
│   ├── connection.py
│   ├── __init__.py
│   ├── messages.py
│   ├── pairing.py
│   ├── player_state.py
│   ├── protobuf
│   │   └── __init__.py
│   ├── protocol.py
│   ├── srp.py
│   ├── tlv8.py
│   └── variant.py
└── support
    ├── cache.py
    ├── device_info.py
    ├── __init__.py
    ├── net.py
    └── udns.py
```