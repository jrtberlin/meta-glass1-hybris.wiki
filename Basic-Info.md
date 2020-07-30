# Props

```
[bluetooth.enable_timeout_ms]: [10000]
[com.ti.omap_enhancement]: [true]
[ro.board.platform]: [omap4]
[ro.boot.carrier]: [wifi-only]
[ro.boot.console]: [ttyO2]
[ro.build.id]: [XRH35]
[ro.build.product]: [glass-1]
[ro.build.version.glass]: [XE24]
[ro.build.version.release]: [4.4.4]
[ro.build.version.sdk]: [19]
[ro.hardware]: [omap4430]
[ro.product.board]: [glass_1]
[ro.product.brand]: [Google]
[ro.product.cpu.abi2]: [armeabi]
[ro.product.cpu.abi]: [armeabi-v7a]
[ro.product.device]: [glass-1]
[ro.product.manufacturer]: [Google]
[ro.product.model]: [Glass 1]
[ro.product.name]: [glass_1]
[ro.product.processor]: [omap4430]
[wlan.driver.vendor]: [bcm]
```

# Partitions
* `boot -> /dev/block/mmcblk0p7`
* `bootconfig -> /dev/block/mmcblk0p4`
* `bootloader -> /dev/block/mmcblk0p2` 
* `cache -> /dev/block/mmcblk0p9` 
* `fpga -> /dev/block/mmcblk0p3`
* `misc -> /dev/block/mmcblk0p5`
* `recovery -> /dev/block/mmcblk0p6`
* `system -> /dev/block/mmcblk0p8`
* `userdata -> /dev/block/mmcblk0p10`
* `xloader -> /dev/block/mmcblk0p1`

# Boot Config

* bootsize = 0x55e000
* pagesize = 0x800
* kerneladdr = 0x80008000
* ramdiskaddr = 0x81000000
* secondaddr = 0x80f00000
* tagsaddr = 0x80000100
* cmdline = console=ttyO2,115200n8 vmalloc=500M androidboot.console=ttyO2 androidboot.carrier=wifi-only product_type=w cpuidle_sysfs_switch mem=1024M

# Sensors
## device 1: sensor00fn11
* input: /dev/input/event3
* type: Synaptics touchpad with T1320A Synaptics controller

## device 2: twl6030_pwrbutton
* input: /dev/input/event0
* type: power Button

## device 3: gpio-keys
* input:     /dev/input/event5

## device 4: Notle Headset Jack
* input: /dev/input/event4

## device 5 & 6: ltr506_ps & ltr506_als
* input dev5: /dev/input/event2
* input dev6: /dev/input/event1
* type: Proximity/ambient light  sensor (LiteON LTR-506ALS)

## InvenSense MPU-9150, Gyro + Accelerometer + Compass
* MPU-6050: 3-axis gyroscope, 3-axis accelerometer + Digital Motion Processor (DMP)
* AK8975: 3-axis digital compass