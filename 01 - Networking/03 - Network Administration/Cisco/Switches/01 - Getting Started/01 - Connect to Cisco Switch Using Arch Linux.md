# Connect to Cisco Switch Using Arch Linux

## 1. Objective

Establish a serial console connection between an Arch Linux computer and a Cisco switch to access its Command-Line Interface (CLI).

## 2. Requirements

- Arch Linux
    
- Cisco switch (e.g. Catalyst WS-C2960+48PST-L)
    
- USB-to-serial console cable
    
- Picocom (serial terminal emulator)
    

## 3. Install Required Package

Install Picocom using Pacman:

```
sudo pacman -S picocom
```

Verify installation:

```
picocom --version
```

## 4. Connect the Console Cable

1. Connect the RJ45 console end of the cable to the Cisco switch's CONSOLE port.
    
2. Connect the USB end to your Arch Linux computer.
    
3. Power on the Cisco switch.
    

## 5. Identify the USB Serial Device

List available USB serial devices:

```
ls /dev/ttyUSB*
```

Example output:

```
/dev/ttyUSB0
```

The device name may differ depending on your system and connected devices.

## 6. Verify USB Device Detection

Check recent kernel messages:

```
sudo dmesg | tail -30
```

Example output:

```
usbcore: registered new interface driver ftdi_sio
usbserial: USB Serial support registered for FTDI USB Serial Device
ftdi_sio 1-3:1.0: FTDI USB Serial Device converter detected
usb 1-3: Detected FT232R
usb 1-3: FTDI USB Serial Device converter now attached to ttyUSB0
```

This confirms that Linux detected the FTDI USB-to-serial adapter and attached it to `/dev/ttyUSB0`.

## 7. Connect Using Picocom

Start the serial console session:

```
sudo picocom -b 9600 /dev/ttyUSB0
```

Connection parameters:

|Parameter|Value|
|---|---|
|Device|`/dev/ttyUSB0`|
|Baud rate|9600|
|Data bits|8|
|Parity|None|
|Stop bits|1|
|Flow control|None|

Picocom's default serial settings use 8 data bits, no parity, 1 stop bit and no flow control.

## 8. Access the Cisco CLI

After connecting, press Enter.

Expected output:

```
Switch>
```

Enter privileged EXEC mode:

```
Switch> enable
Switch#
```

You can now execute Cisco IOS commands.

Example:

```
Switch# show version
Switch# show vlan brief
Switch# show running-config
```

## 9. Exit the Serial Session

Picocom uses `Ctrl+A` as its escape prefix.

To exit:

1. Press `Ctrl+A`.
    
2. Press `Ctrl+X`.
    

You should return to your Arch Linux terminal.

## 10. Troubleshooting

### Device not found

If `/dev/ttyUSB*` does not return a device:

```
lsusb
sudo dmesg | tail -30
```

Check the USB cable and reconnect it.

### Permission denied

Run Picocom with sudo:

```
sudo picocom -b 9600 /dev/ttyUSB0
```

### Blank terminal

- Press Enter several times.
    
- Verify that the cable is connected to the console port.
    
- Verify the baud rate is 9600.
    
- Check that the switch is powered on.
    

### Another application is using the serial port

Check which process is using the device:

```
sudo fuser -v /dev/ttyUSB0
```

Close the application using the port before reconnecting.

## 11. Quick Reference

|Command|Purpose|
|---|---|
|`sudo pacman -S picocom`|Install Picocom|
|`picocom --version`|Check Picocom version|
|`ls /dev/ttyUSB*`|Identify serial device|
|`lsusb`|List USB devices|
|`sudo dmesg|tail -30`|Check kernel detection messages|
|`sudo picocom -b 9600 /dev/ttyUSB0`|Connect to Cisco console|
|`sudo fuser -v /dev/ttyUSB0`|Check processes using serial port|

## 12. Related Notes

- [[02 - Cisco Switch Initial Setup]]
    
- [[03 - Reset Cisco Switch to Factory Defaults]]
    
- [[Show Commands Reference]]