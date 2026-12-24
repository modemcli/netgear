# netgear unlock and carrier aggregation research
# Netgear MR7400 ADB Enablement

Open ADB and Modem port use this CWE files which leak from internet:
https://mega.nz/file/bGwghKoL#_lChYfQRm9jcDHKF0G7vxAh8YP3Ve-gYh5uB_F1rG-U

Research on why ADB can be enabled from rootfs files:
## File Placement

Add the ADB helper script to:

/usr/sbin/mr7400-enable-adb

Set its permissions to '0755'.

Add a startup hook to:

/etc/rc.local

The hook starts the helper in the background after the normal boot services and stock USB setup have completed:

/bin/sh /usr/sbin/mr7400-enable-adb >/tmp/mr7400-adb-enable.log 2>&1 &

No separate 'adbd' binary is required. The helper uses the existing ADB daemon and FunctionFS endpoints already present in the firmware:

/dev/usb-ffs/adb/ep1
/dev/usb-ffs/adb/ep2
/sys/kernel/config/usb_gadget/g1/functions/ffs.adb

## Implementation Principle

Stock firmware starts USB with the composition file:

/sbin/usb/compositions/netgear

That composition exposes the normal Netgear USB device as '0x0846:0x68E1' and does not bind the ADB FunctionFS function.

After boot, the helper:

1. Waits for the stock USB gadget, 'ffs.adb', ADB endpoints, and root 'adbd' to become ready.
2. Verifies that the USB identity is the expected stock '0x0846:0x68E1' and that the composition contains 'MHS68E1'.
3. Copies '/sbin/usb/compositions/netgear' to a temporary directory.
4. Changes exactly one line in the temporary copy:

run_68E1 $udcname &

to:

run_configfs $udcname &

5. Unbinds the existing USB gadget, runs the modified composition, and binds it again. The device then appears as:

0x0846:0x68E2

with 'configs/c.1/f4' pointing to 'ffs.adb', making the root ADB interface available.

6. If the switch fails or times out, it runs the original composition again and restores the stock '0x0846:0x68E1' USB identity.

The original composition file is left unchanged; the modified composition exists only temporarily at runtime. Because the helper remains installed and is started again from '/etc/rc.local', this process repeats on every boot, returning to stock early USB first and enabling ADB again after the system is up.
