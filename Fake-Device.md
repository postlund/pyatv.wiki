Fake devices are used in the functional tests to verify that `pyatv` works as expected. It is however convenient to have a fake device that you can interact with using `atvremote`. The script `scripts/fake_device.py` is supposed to fill this gap until proper support is built into `pyatv` (see [#334](https://github.com/postlund/pyatv/issues/334) and [#518](https://github.com/postlund/pyatv/issues/518)).

Beware that command line flags and options might change at any time due to new features. This script is only meant as development aid.

# Features

This script currently only supports a basic `MRP` device with the following functionality:

* It is found when scanning
* Device reports idle state (nothing playing)
* Commands sent to it are mostly just logged to console

Feel free to improve this script!

# Example Usage

By default, the device will broadcast `127.0.0.1` as IP address in Zeroconf, so it is only usable on localhost. You can change this with `--local-ip`. It is also possible to enable debug logs with `--debug`.

Start the fake device:

```shell
$ ./scripts/fake_device.py 
Press ENTER to quit
```

Run `atvremote` from another terminal:

```shell
$ atvremote scan
Scan Results
========================================
       Name: FakeMRP
   Model/SW: Unknown Model tvOS 13.x build 17K499
    Address: 127.0.0.1
        MAC: 40:CB:C0:12:34:56
Identifiers:
 - 6D797FD3-3538-427E-A47B-A32FC6CF3A69
Services:
 - Protocol: MRP, Port: 32781, Credentials: None

$ atvremote -n FakeMRP playing
  Media type: Unknown
Device state: Idle
      Repeat: Off
     Shuffle: Off

$ atvremote -n FakeMRP --protocol mrp pair
Enter PIN on screen: 1111
Pairing seems to have succeeded, yey!
You may now use these credentials: e734ea6c2b6257de7...
```

A new fake device is created for each new connection. That means that any potential state a device has is lost once the connection is closed. This can be illustrated with `power_state`:

```shell
$ atvremote -n FakeMRP power_state
PowerState.On
$ atvremote -n FakeMRP turn_off
$ atvremote -n FakeMRP power_state
PowerState.On
```¨
If however all commands are issued during the same connection, it will work as intended:

```shell
$ atvremote -n FakeMRP power_state turn_off power_state turn_on power_state
PowerState.On
PowerState.Off
PowerState.On
```

Using the same state for all connections is a future improvement.