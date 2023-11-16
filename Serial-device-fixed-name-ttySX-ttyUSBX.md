# USB device
### check device info
Get **ID_PATH**=`platform-xhci-hcd.0.auto-usb-0:1:1.0`
```
$ udevadm info /dev/ttyUSB0
P: /devices/platform/amba/ff9d0000.usb0/fe200000.dwc3/xhci-hcd.0.auto/usb1/1-1/1-1:1.0/ttyUSB0/tty/ttyUSB0
N: ttyUSB0
L: 0
S: serial/by-path/platform-xhci-hcd.0.auto-usb-0:1:1.0-port0
S: serial/by-id/usb-FTDI_USB_HS_SERIAL_CONVERTER_FT4261DU-if00-port0
E: DEVPATH=/devices/platform/amba/ff9d0000.usb0/fe200000.dwc3/xhci-hcd.0.auto/usb1/1-1/1-1:1.0/ttyUSB0/tty/ttyUSB0
E: DEVNAME=/dev/ttyUSB0
E: MAJOR=188
E: MINOR=0
E: SUBSYSTEM=tty
E: USEC_INITIALIZED=11511476
E: ID_PATH=platform-xhci-hcd.0.auto-usb-0:1:1.0
E: ID_PATH_TAG=platform-xhci-hcd_0_auto-usb-0_1_1_0
E: ID_VENDOR=FTDI
E: ID_VENDOR_ENC=FTDI
E: ID_VENDOR_ID=0403
E: ID_MODEL=USB_HS_SERIAL_CONVERTER
E: ID_MODEL_ENC=USB\x20HS\x20SERIAL\x20CONVERTER
E: ID_MODEL_ID=6001
E: ID_REVISION=0400
E: ID_SERIAL=FTDI_USB_HS_SERIAL_CONVERTER_FT4261DU
E: ID_SERIAL_SHORT=FT4261DU
E: ID_TYPE=generic
E: ID_BUS=usb
E: ID_USB_INTERFACES=:ffffff:
E: ID_USB_INTERFACE_NUM=00
E: ID_USB_DRIVER=ftdi_sio
E: SYSTEMD_WANTS=obmc-console@ttyUSB0.service
E: DEVLINKS=/dev/serial/by-path/platform-xhci-hcd.0.auto-usb-0:1:1.0-port0 /dev/serial/by-id/usb-FTDI_USB_HS_SERIAL_CONVERTER_FT4261DU-if00-port0
```
### create usb-serial.rules
```
SUBSYSTEM=="tty", ENV{ID_PATH}=="platform-xhci-hcd.0.auto-usb-0:1:1.0" SYMLINK+="ttyEcho" ACTION=="add", TAG+="systemd", ENV{SYSTEMD_WANTS}="obmc-console@ttyEcho.service"
```
# UART device
* ttyS0 --> ttyEcho
* ttyS2 --> ttyEcho2
### Get device's iomem_base
```
$ cat /sys/class/tty/ttyS0/iomem_base
0x1E783000
$ cat /sys/class/tty/ttyS2/iomem_base
0x1E78E000
```
### uart-serial.rules
```
SUBSYSTEM=="tty", ATTRS{iomem_base}=="0x1E783000", SYMLINK+="ttyEcho", ACTION=="add", TAG+="systemd", ENV{SYSTEMD_WANTS}="obmc-console@ttyEcho"
SUBSYSTEM=="tty", ATTRS{iomem_base}=="0x1E78E000", SYMLINK+="ttyEcho2", ACTION=="add", TAG+="systemd", ENV{SYSTEMD_WANTS}="obmc-console@ttyEcho2"
```