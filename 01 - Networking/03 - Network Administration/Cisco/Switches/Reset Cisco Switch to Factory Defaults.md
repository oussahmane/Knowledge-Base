# Reset Cisco Switch to Factory Defaults

## 1. Connect to the switch

```
ls /dev/ttyUSB*
sudo dmesg | tail -30
sudo picocom -b 9600 /dev/ttyUSB0
```

## 2. Enter privileged EXEC mode

```
Switch> enable
```

## 3. Erase startup configuration

```
Switch# erase startup-config
```

Press `Enter` to confirm.

## 4. Check flash filesystem

```
Switch# dir flash:
```

## 5. Delete VLAN database

```
Switch# delete flash:vlan.dat
```

- Press `Enter` at `Delete filename [vlan.dat]?`
    
- Press `Enter` at `[confirm]`.
    
- If `No such file or directory` appears, the file does not exist.
    

## 6. Reload the switch

```
Switch# reload
```

When prompted:

```
System configuration has been modified. Save? [yes/no]:
```

Answer:

```
no
```

Press `Enter` to confirm reload.

## 7. Skip initial configuration dialog

```
Would you like to enter the initial configuration dialog? [yes/no]: no
```

## 8. Verify factory reset

```
Switch> enable
Switch# show vlan brief
Switch# show startup-config
Switch# show running-config
```

**Expected result:**

- VLAN 1: default.
    
- VLANs 1002–1005: reserved.
    
- All custom VLANs removed.
    
- Startup configuration erased.