# usb_ulpi_fs_serial

A bridge from a full-speed USB controller's D+/D- signals to a ULPI PHY (TI TUSB1210) through the
PHY's 6-pin FS/LS serial mode (ULPI 1.1 section 3.10). Device role (`Host = 0`, for OpenTitan's
usbdev) or host role (`Host = 1`, a host controller's root port).

- RTL: `hw/ip/usb_ulpi_fs_serial/rtl/`, FuseSoC core `lowrisc:ip:usb_ulpi_fs_serial`
  (depends on Pavona's prim library).
- Test: `hw/ip/usb_ulpi_fs_serial/dv/run.sh` runs the testbench against a TUSB1210 model in both
  roles with Verilator. It needs a Pavona checkout at `../pavona`, its Python venv, and the
  Verilator from Pavona's Bazel build.

Started in Wren (github.com/mdhayter/wren, a Pavona top for the Genesys 2) and moved here so that
Wren and other designs can vendor it. History is append-only: commits are never rewritten, so a
pinned commit stays valid.
