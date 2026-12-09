# livox-wire

The Livox SDK2 wire format for the Mid-360 lidar as a Rust crate: packet parsing (`wire`), pcap replay (`pcap`), and
the point/IMU frame pipeline (`pipeline`). Both directions of the protocol are implemented, so the same definitions serve
a host-side driver and a simulated device.

```toml
livox-wire = "0.1"
```

`nix flake check` builds it and runs its tests and clippy.
