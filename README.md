# usb_ulpi_fs_serial

A bridge from a full-speed USB controller's D+/D- signals to a ULPI PHY (TI TUSB1210) through the
PHY's 6-pin FS/LS serial mode (ULPI 1.1 section 3.10). Device role (`Host = 0`, for OpenTitan's
usbdev) or host role (`Host = 1`, a host controller's root port). `DropTxEcho = 1` hides the
echo of the controller's own transmit from its receive inputs, for a controller that listens as
soon as it stops driving (such as SpinalHDL's UsbOhci); usbdev doesn't need it.

- RTL: `hw/ip/usb_ulpi_fs_serial/rtl/`, FuseSoC core `lowrisc:ip:usb_ulpi_fs_serial`
  (depends on Pavona's prim library).
- Test: `hw/ip/usb_ulpi_fs_serial/dv/run.sh` runs the testbench against a TUSB1210 model in both
  roles with Verilator. It needs a Pavona checkout at `../pavona`, its Python venv, and the
  Verilator from Pavona's Bazel build.

Note on `DropTxEcho`: with nothing attached the line idles at SE0, so the echo's SE0 is seen from
the start of a transmit and the blanking ends at the echoed end of packet's SE0. The controller
then sees the echo's last J bit before the line is SE0 again. This is harmless: with no device,
no reply is coming.

Started in Wren (github.com/mdhayter/wren, a Pavona top for the Genesys 2) and moved here so that
Wren and other designs can vendor it. `main` is only appended to, and each commit a design pins
gets an annotated `pin-<date>` tag, so a pinned commit stays fetchable.
