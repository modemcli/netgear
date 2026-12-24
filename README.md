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


## Carrier Aggregation in the 'rootfs/data/mr7400-sa-test' Package

The 'rootfs/data/mr7400-sa-test' package does not replace the cellular stack. It enables the modem’s extended carrier-aggregation capability and provides tools to select bands, preview the target aggregation, and verify the active carriers.

The main mechanism is a profile-swapping layer:

1. A compatible modem module is stored at:

/usr/share/mr7400-v20-profile/module.mbn

and copied to:

/data/mr7400-sa-test/profile/module.mbn

2. Before the modem starts, '/data/mr7400-sa-test/profile/start.sh' verifies the stock module and the replacement module, then bind-mounts the replacement over:

/firmware/image/modem_pr/so/1095_0_4.mbn

This makes the modem load the extended aggregation-capable module while keeping the original file untouched.

3. '/data/mr7400-sa-test/profile.lua' checks and restores the aggregation policy through 'mr7400-profile-preserve.so'. The validation covers the capability table and exact policy sizes, including the 'SRS' and 'FDD' profiles. If validation fails or the modem crashes, the recovery path restores the original startup flow and modem configuration.

4. Band selection is handled by 'band_guard.lua' and 'band_transport.lua'. They build LTE, NSA, and SA band masks and write them to the custom AT band profile slot '06' using:

AT!BAND=06,"LuCI Bands",<mask>

The SA presets in 'sa_core.lua' include combinations such as:

n41+n28
n41+n41
n41+n41+n1
n78+n78+n78
n78+n78+n1
n1+n78
n28+n78
n78+n78

5. After a band change, 'sa_core.lua' reads the active carrier list from QMI and checks whether the modem actually selected the requested carriers. If the result does not match, it rolls back to the previous band profile.

6. The web page and backend:

/usr/lib/lua/mr7400/carriers.lua
/www/luci-static/resources/view/mr7400/carriers.js

only display the live primary and secondary carriers, including band, bandwidth, MIMO layer count, MCS, and signal values. They do not force the network to schedule aggregation.

The important limitation is that this package enables the modem’s capability and provides the correct band configuration, but the actual number of PCC/SCC carriers and the active aggregation combination are still controlled by the base station. The code itself marks 'caFieldValidated' and 'rootCauseRepairProven' as false, so the implementation should be described as 'enabling and validating the aggregation configuration,' not as guaranteeing that carrier aggregation will always be active.


https://github.com/ling3101885821-jpg/netgear-mr-custom-firmware
https://github.com/ling3101885821-jpg/NETGEAR-MR7400-OpenWrt
