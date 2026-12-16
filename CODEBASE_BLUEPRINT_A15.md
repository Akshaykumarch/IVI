# CODEBASE BLUEPRINT — Akshay `lc_ivi` Android 15 AAOS on SA6155P (ICB-LC)

This document is both an **architecture spec (Part A)** and a **generative, file-by-file spec (Part B)**.
An engineer or an AI agent can create the complete `lc_ivi` codebase by executing **Part C** against the
existing Snapdragon Auto Gen3 Android 15 BSP at
`\\10.159.52.184\sambashare\AOSP15\snapdragon-auto-gen3-la` (Linux path `/home/kpit/AOSP15/snapdragon-auto-gen3-la`).

| Item | Value |
|---|---|
| Brand / vendor dir | `akshay` |
| Board layer (vendor tree) | `device/akshay/icb_lc` (inherits `device/qcom/sm6150_au`) |
| Board layer (system tree) | `device/akshay/icbssi_lc` (inherits `device/qcom/qssi_au`) |
| Product | `lc_ivi` (vendor), `lc_ivi_s` (QSSI), `_g` = GAS variants, `emu_lc_ivi_car` (x86_64 AVD) |
| Hardware | ICB-LC carrier, see [ICB_LC_Hardware_Design.md](ICB_LC_Hardware_Design.md) |
| Reference | Honda 23M tree (`device/honda/23m`, `device/alpine/*`) — used as a **pattern**, no Honda code is reused |

---

# PART A — Architecture

## A.1 Layering

```mermaid
flowchart TB
  subgraph QC["Qualcomm (unchanged)"]
    V0["apps_vendor: device/qcom/sm6150_au"]
    S0["apps_qssi: device/qcom/qssi_au"]
  end
  subgraph BOARD["Board layer — akshay (new)"]
    V1["device/akshay/icb_lc\n(BoardConfig, DT, HAL packages, manifest)"]
    S1["device/akshay/icbssi_lc\n(framework manifest, system packages)"]
  end
  subgraph COMMON["Product-common — akshay (new, identical copy in both trees)"]
    C["device/akshay/common\ncommon.mk + products/*.mk + overlay + sepolicy"]
    CQ["device/akshay/qssi_common\n(system-side apps)"]
    CV["device/akshay/vendor_common\n(vendor-side HALs)"]
    GAS["device/akshay/gas/arm64 | non_gas/arm64"]
  end
  subgraph PROD["Products"]
    P1["lc_ivi, lc_ivi_g  (vendor lunch)"]
    P2["lc_ivi_s, lc_ivi_s_g (QSSI lunch)"]
    P3["emu_lc_ivi_car (QSSI tree, x86_64)"]
  end
  HAL["vendor/akshay/{hardware/interfaces, apps, services, sepolicy}"]
  V0 --> V1 --> P1; S0 --> S1 --> P2
  C --> P1; C --> P2; CV --> P1; CQ --> P2; GAS --> P1; GAS --> P2; CQ --> P3
  HAL --> CV; HAL --> CQ
```

Rules copied from the Honda tree:
* Each layer **prepends** `PRODUCT_PACKAGE_OVERLAYS` so the most specific wins (product > common > board > qcom).
* `products/*.mk` are pulled by a wildcard `-include`; one feature per file ⇒ feature trimming = delete a file.
* `_g` adds `vendor/google/arm64/products/gms.mk` **only**; everything else is identical.
* Vendor and QSSI products never include each other's `products/` directories.

## A.2 Two-tree build (QSSI + vendor), 6155 flavor

| Step | Tree | Command | Output |
|---|---|---|---|
| 1 | `apps_qssi/LINUX/android` | `lunch lc_ivi_s_g-userdebug; ./build.sh -j$N dist --qssi_only; make custom_images` | `out/target/product/qssi_au/{system,system_ext,product}.img`, `product_persist.img`, `log.img`, `otadata.img`, `misc.img` |
| 2 | `apps_vendor/LINUX/android` | `lunch lc_ivi_g-userdebug; ./build.sh -j$N dist --target_only` | `out/target/product/sm6150_au/{vendor,vendor_boot,boot,dtbo,vbmeta,...}.img` |
| 3 | vendor | `python vendor/qcom/opensource/core-utils/build/build_image_standalone.py --image super --qssi_build_path ../../../apps_qssi/LINUX/android --target_build_path . --merged_build_path . --target_lunch sm6150_au --skip_qiifa` | `super.img` |
| 4 | `common/build` | `python2 build.py --flavors=6155` | meta build, `contents.xml` |
| 5 | root | `PCAT -FLATTEN -BUILD contents.xml -MEMORYTYPE UFS -FLAVOR 6155 -OUT Builds/<name>` | flat UFS image for QFIL |
| 6 | vendor | `ota_from_target_files` (see script in B.9) | `ota.zip` |

Firmware consumed: `boot_6155`, `tz_6155`, `aop_6155`, `adsp_6155`, `cdsp_6155`, `btfm_rome` (QCA6574AU), `wlan_rome`, `tz_apps`, `common/core_qupv3fw`.

## A.3 Lunch combos
| Combo | Tree | Purpose |
|---|---|---|
| `lc_ivi-userdebug` / `-user` | vendor | Non-GAS vendor image |
| `lc_ivi_g-userdebug` / `-user` | vendor | GAS vendor image (same as above today; placeholder for GAS vendor bits) |
| `lc_ivi_s-userdebug` / `-user` | QSSI | Non-GAS system (AOSP Car apps) |
| `lc_ivi_s_g-userdebug` / `-user` | QSSI | GAS system (`gms.mk`) |
| `emu_lc_ivi_car-userdebug` | QSSI | x86_64 AVD for app teams |

## A.4 Partition & image layout
* Virtual A/B + dynamic partitions + VABC gz (inherited from `sm6150_au.mk`).
* `super`: system, system_ext, product, vendor, vendor_dlkm, system_dlkm, odm (optional).
* Custom images (QSSI, `PRODUCT_CUSTOM_IMAGE_MAKEFILES`): `product_persist` (1 GiB, `/mnt/product/persist`), `log` (400 MiB), `otadata` (1 GiB — Honda uses 5 GiB; cut for cost), **no** `carmodel`.
* userdata = rest of 64 GB UFS.

## A.5 Android components per feature
| Feature | System side (QSSI) | Vendor side |
|---|---|---|
| Launcher/UI | `CarLauncher`, `CarSystemUI`, `CarSettings`, `CarPermissionController` (from `packages/apps/Car`, `packages/services/Car/car_product`) | — |
| Media / BT phone | `CarMediaApp`, `CarDialer`, `CarMessenger` (`unbundled/packages/apps/Car`) | BT HAL (QCA), `audio.primary.sm6150`, `android.hardware.automotive.audiocontrol-service.akshay` |
| Radio | `CarRadioApp` | `android.hardware.broadcastradio-service.akshay` (TEF6686 I²C) |
| HVAC / vehicle | `LcHvac` (vendor/akshay/apps), `CarSettings` vehicle pages | `android.hardware.automotive.vehicle@V3-akshay-service` (AIDL VHAL + SocketCAN) |
| Cluster | `LcCluster` (ClusterHomeService client) on display 2 | display mapping overlay |
| Rear camera | `EvsApp` / `CarEvsService` | `android.hardware.automotive.evs-akshay` (V4L2 ADV7280) |
| Navigation | Google Maps (GAS) | GNSS HAL (`android.hardware.gnss-service.akshay`, NMEA on `/dev/ttyHS1`) |
| AA / CarPlay | `AndroidAutoReceiver` (Google, GAS) / `LcCarPlayService` (your iAP2 stack) | USB host, MFi CP I²C |
| Wi-Fi / hotspot | `CarSettings` | `wpa_supplicant`, `hostapd`, QCA driver |
| OTA | `CarSystemUpdater` + `update_engine` | A/B, `otadata` |
| Power | `CarPowerManagementService` | `android.hardware.automotive.vehicle` power props from MCU, `akshay,power-mcu` driver |

---

# PART B — File-by-file generative spec

Notation: `<<VENDOR>>` = `apps_vendor/LINUX/android`, `<<QSSI>>` = `apps_qssi/LINUX/android`.
Files under `device/akshay/common`, `device/akshay/gas`, `device/akshay/non_gas` are **identical in both trees** (single git repo, mounted twice via manifest, exactly like `device/honda/23m`).

## B.1 Vendor tree — board layer `device/akshay/icb_lc/`

### `<<VENDOR>>/device/akshay/icb_lc/AndroidProducts.mk`
```make
PRODUCT_MAKEFILES := \
	$(LOCAL_DIR)/icb_lc.mk
COMMON_LUNCH_CHOICES := \
	icb_lc-userdebug \
	icb_lc-user
```

### `<<VENDOR>>/device/akshay/icb_lc/BoardConfig.mk`
```make
-include device/qcom/sm6150_au/BoardConfig.mk
-include device/akshay/icb_lc/BoardConfigVendor.mk
```

### `<<VENDOR>>/device/akshay/icb_lc/BoardConfigVendor.mk`
```make
# ICB-LC board-specific board config (vendor tree)
TARGET_BOARD_ODM_NAME := akshay

# Device tree: akshay/sa6155p-icb-lc.dts (see kernel section B.8)
BOARD_DTB_CFG := akshay
BOARD_KERNEL_CMDLINE += androidboot.hardware=icb_lc

# Sepolicy
BOARD_SEPOLICY_DIRS += device/akshay/icb_lc/sepolicy
BOARD_SEPOLICY_DIRS += vendor/akshay/sepolicy/vendor

# AVB: OEM key (replace test key from sm6150_au.mk before production)
BOARD_AVB_KEY_PATH := device/akshay/icb_lc/security/avb_rsa4096.pem
BOARD_AVB_ALGORITHM := SHA256_RSA4096
BOARD_AVB_ROLLBACK_INDEX := $(PLATFORM_SECURITY_PATCH_TIMESTAMP)

# Recovery / fstab
TARGET_RECOVERY_FSTAB := device/akshay/icb_lc/rootdir/fstab.icb_lc

# EVS early camera
BOARD_VENDOR_RAMDISK_KERNEL_MODULES += $(KERNEL_MODULES_OUT)/adv7180.ko
```

### `<<VENDOR>>/device/akshay/icb_lc/icb_lc.mk`
```make
# ICB-LC: SA6155P carrier board — vendor-side board product
PRODUCT_COPY_FILES += \
    device/akshay/common/etc/permissions/platform_akshay.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/platform_akshay.xml

TARGET_SUPPORTS_OMX_SERVICE := false
TARGET_BOOT_HEADER_VERSION ?= 4
BOARD_SHIPPING_API_LEVEL ?= 35
SHIPPING_API_LEVEL := $(BOARD_SHIPPING_API_LEVEL)
PRODUCT_SHIPPING_API_LEVEL := $(SHIPPING_API_LEVEL)
DEVICE_SUPPORTS_64_BIT_APPS_ONLY := true

# WLAN/BT chip on ICB-LC (QCA6574AU, SDIO) — must precede sm6150_au.mk
TARGET_WLAN_CHIP := qca6574au

# Base: Qualcomm SA6155 automotive
$(call inherit-product, device/qcom/sm6150_au/sm6150_au.mk)

PRODUCT_NAME := icb_lc
PRODUCT_DEVICE := sm6150_au
PRODUCT_MANUFACTURER := Akshay
TARGET_BASE_PRODUCT := sm6150_au

# VINTF
DEVICE_MANIFEST_FILE += device/akshay/icb_lc/device-manifest/manifest.xml
DEVICE_MATRIX_FILE   += device/qcom/common/compatibility_matrix.xml
DEVICE_FRAMEWORK_MANIFEST_FILE += device/akshay/icb_lc/device-manifest/framework_manifest.xml
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE += vendor/qcom/opensource/core-utils/vendor_framework_compatibility_matrix.xml

# GKI kernel + board config fragment
ODM_PREBUILT_GKI_KERNEL ?= 1
ODM_KERNEL_CONFIG_FRAG := akshay/akshay_icb_lc.config

$(call inherit-product, $(SRC_TARGET_DIR)/product/virtual_ab_ota/launch_with_vendor_ramdisk.mk)

# Board packages (HALs)
-include device/akshay/icb_lc/device_packages.mk

# init / props
PRODUCT_COPY_FILES += \
    device/akshay/icb_lc/rootdir/init.icb_lc.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.icb_lc.rc \
    device/akshay/icb_lc/rootdir/ueventd.icb_lc.rc:$(TARGET_COPY_OUT_VENDOR)/etc/ueventd.rc \
    device/akshay/icb_lc/rootdir/fstab.icb_lc:$(TARGET_COPY_OUT_VENDOR_RAMDISK)/first_stage_ramdisk/fstab.icb_lc \
    device/akshay/icb_lc/config/display_settings.xml:$(TARGET_COPY_OUT_VENDOR)/etc/display_settings.xml \
    device/akshay/icb_lc/config/gt9271.idc:$(TARGET_COPY_OUT_VENDOR)/usr/idc/gt9271.idc

TARGET_ODM_PROP += device/akshay/icb_lc/odm.prop
PRODUCT_VENDOR_PROPERTIES += \
    ro.hardware.vulkan=adreno \
    ro.hardware.egl=adreno \
    persist.vendor.can.ifname=can0 \
    persist.vendor.can.bitrate=500000 \
    persist.vendor.can.dbitrate=2000000 \
    ro.vendor.gnss.tty=/dev/ttyHS1 \
    ro.vendor.tuner.i2c=/dev/i2c-5

# Debug policy (user builds): same mechanism as alpine
ifeq ($(TARGET_BUILD_VARIANT),user)
ODM_ENABLE_REPACK_DEBUG_BOOTIMAGE := true
endif

ODM_QSSI_RELPATH := ../../../apps_qssi/LINUX/android
```

### `<<VENDOR>>/device/akshay/icb_lc/device_packages.mk`
```make
# HAL services implemented/selected for ICB-LC
PRODUCT_PACKAGES += \
    android.hardware.automotive.vehicle@V3-akshay-service \
    android.hardware.automotive.audiocontrol-service.akshay \
    android.hardware.broadcastradio-service.akshay \
    android.hardware.automotive.evs-akshay \
    android.hardware.gnss-service.akshay \
    android.hardware.automotive.can@1.0-service \
    canhalctrl canhaldump canhalsend \
    android.hardware.power-service.qti \
    android.hardware.thermal-service.qti \
    akshay_pmcu_daemon \
    iproute2 ip \
    can-utils

# Audio
PRODUCT_PACKAGES += \
    audio.primary.sm6150 \
    audio.usb.default \
    audio.r_submix.default \
    audio.bluetooth.default
PRODUCT_COPY_FILES += \
    device/akshay/common/etc/audio/audio_policy_configuration.xml:$(TARGET_COPY_OUT_VENDOR)/etc/audio_policy_configuration.xml \
    device/akshay/common/etc/audio/car_audio_configuration.xml:$(TARGET_COPY_OUT_VENDOR)/etc/car_audio_configuration.xml \
    device/akshay/common/etc/audio/mixer_paths_icb_lc.xml:$(TARGET_COPY_OUT_VENDOR)/etc/mixer_paths.xml

# Features
PRODUCT_COPY_FILES += \
    frameworks/native/data/etc/android.hardware.type.automotive.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.type.automotive.xml \
    frameworks/native/data/etc/android.hardware.broadcastradio.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.broadcastradio.xml \
    frameworks/native/data/etc/android.hardware.location.gps.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.location.gps.xml \
    frameworks/native/data/etc/android.hardware.bluetooth.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.bluetooth.xml \
    frameworks/native/data/etc/android.hardware.bluetooth_le.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.bluetooth_le.xml \
    frameworks/native/data/etc/android.hardware.wifi.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.wifi.xml \
    frameworks/native/data/etc/android.hardware.wifi.direct.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.wifi.direct.xml \
    frameworks/native/data/etc/android.hardware.usb.host.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.usb.host.xml \
    frameworks/native/data/etc/android.hardware.touchscreen.multitouch.jazzhand.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.touchscreen.multitouch.jazzhand.xml \
    frameworks/native/data/etc/android.software.activities_on_secondary_displays.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.activities_on_secondary_displays.xml
```

### `<<VENDOR>>/device/akshay/icb_lc/device-manifest/manifest.xml`
```xml
<manifest version="2.0" type="device" target-level="202404">
    <hal format="aidl">
        <name>android.hardware.automotive.vehicle</name>
        <version>3</version>
        <fqname>IVehicle/default</fqname>
    </hal>
    <hal format="aidl">
        <name>android.hardware.automotive.audiocontrol</name>
        <version>4</version>
        <fqname>IAudioControl/default</fqname>
    </hal>
    <hal format="aidl">
        <name>android.hardware.broadcastradio</name>
        <version>2</version>
        <fqname>IBroadcastRadio/amfm</fqname>
    </hal>
    <hal format="aidl">
        <name>android.hardware.automotive.evs</name>
        <version>2</version>
        <fqname>IEvsEnumerator/hw/0</fqname>
    </hal>
    <hal format="aidl">
        <name>android.hardware.gnss</name>
        <version>4</version>
        <fqname>IGnss/default</fqname>
    </hal>
    <hal format="hidl">
        <name>android.hardware.automotive.can</name>
        <transport>hwbinder</transport>
        <fqname>@1.0::ICanController/socketcan</fqname>
    </hal>
</manifest>
```

### `<<VENDOR>>/device/akshay/icb_lc/device-manifest/framework_manifest.xml`
```xml
<manifest version="1.0" type="framework">
    <!-- framework-side HALs provided by vendor image: none for ICB-LC -->
</manifest>
```

### `<<VENDOR>>/device/akshay/icb_lc/rootdir/init.icb_lc.rc`
```
on early-init
    insmod /vendor/lib/modules/mcp251xfd.ko
    insmod /vendor/lib/modules/gpio-pca953x.ko

on boot
    # CAN-FD on SE6 (MCP2518FD)
    exec_background u:r:vendor_init:s0 root root -- /vendor/bin/ip link set can0 type can bitrate ${persist.vendor.can.bitrate} dbitrate ${persist.vendor.can.dbitrate} fd on restart-ms 100
    exec_background u:r:vendor_init:s0 root root -- /vendor/bin/ip link set can0 up
    # GNSS UART
    chown gps gps /dev/ttyHS1
    chmod 0660 /dev/ttyHS1
    # Tuner / codec / amp I2C (SE5)
    chown audioserver audio /dev/i2c-5
    chmod 0660 /dev/i2c-5
    # Touch idc
    setprop vendor.touch.panel gt9271

service vendor.pmcu /vendor/bin/akshay_pmcu_daemon
    class early_hal
    user system
    group system input
    capabilities SYS_BOOT

service vendor.vehicle-hal /vendor/bin/hw/android.hardware.automotive.vehicle@V3-akshay-service
    class early_hal
    user vehicle_network
    group system inet
```

### `<<VENDOR>>/device/akshay/icb_lc/rootdir/ueventd.icb_lc.rc`
```
/dev/ttyHS1               0660   gps        gps
/dev/i2c-5                0660   audioserver audio
/dev/spidev2.0            0660   system     system
/dev/video*               0660   system     camera
/dev/input/event*         0660   system     input
```

### `<<VENDOR>>/device/akshay/icb_lc/rootdir/fstab.icb_lc`
Copy `device/qcom/sm6150_au/default/sm6150au_fstab_metadata_f2fs/fstab_AB_dynamic_partition_variant.qti` and append:
```
/dev/block/bootdevice/by-name/product_persist  /mnt/product/persist  ext4  noatime,nosuid,nodev,barrier=1  wait,check,formattable
/dev/block/bootdevice/by-name/log              /mnt/log              ext4  noatime,nosuid,nodev,barrier=1  wait,check,formattable
/dev/block/bootdevice/by-name/otadata          /mnt/otadata          ext4  noatime,nosuid,nodev,barrier=1  wait,check,formattable
```

### `<<VENDOR>>/device/akshay/icb_lc/odm.prop`
```
ro.odm.board=icb_lc
ro.odm.board.rev=A
ro.odm.display.center=1920x720
ro.odm.display.cluster=1920x720
```

### `<<VENDOR>>/device/akshay/icb_lc/config/display_settings.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<display-settings>
    <config identifier="1" />
    <!-- Cluster display (DP0): system decorations off, no IME -->
    <display name="port:1" shouldShowSystemDecors="false" shouldShowIme="false" />
</display-settings>
```

### `<<VENDOR>>/device/akshay/icb_lc/config/gt9271.idc`
```
touch.deviceType = touchScreen
touch.orientationAware = 1
# Bind center touch to DSI0 display port
touch.displayId = local:0
```

### `<<VENDOR>>/device/akshay/icb_lc/sepolicy/` (initial, extend from denials)
`file_contexts`
```
/vendor/bin/akshay_pmcu_daemon                                   u:object_r:akshay_pmcu_exec:s0
/vendor/bin/hw/android\.hardware\.automotive\.vehicle@V3-akshay-service  u:object_r:hal_vehicle_default_exec:s0
/vendor/bin/hw/android\.hardware\.broadcastradio-service\.akshay  u:object_r:hal_broadcastradio_default_exec:s0
/vendor/bin/hw/android\.hardware\.automotive\.evs-akshay          u:object_r:hal_evs_default_exec:s0
/vendor/bin/hw/android\.hardware\.gnss-service\.akshay            u:object_r:hal_gnss_default_exec:s0
/dev/spidev2\.0                                                   u:object_r:akshay_pmcu_device:s0
/dev/i2c-5                                                        u:object_r:akshay_tuner_device:s0
/dev/ttyHS1                                                       u:object_r:gnss_device:s0
```
`akshay_pmcu.te`
```
type akshay_pmcu, domain;
type akshay_pmcu_exec, exec_type, vendor_file_type, file_type;
type akshay_pmcu_device, dev_type;
init_daemon_domain(akshay_pmcu)
allow akshay_pmcu akshay_pmcu_device:chr_file rw_file_perms;
allow akshay_pmcu self:capability sys_boot;
binder_use(akshay_pmcu)
binder_call(akshay_pmcu, hal_vehicle_default)
```
`hal_vehicle_default.te`
```
allow hal_vehicle_default self:can_socket create_socket_perms;
allow hal_vehicle_default self:netlink_route_socket create_socket_perms_no_ioctl;
binder_call(hal_vehicle_default, akshay_pmcu)
```
`device.te`
```
type akshay_tuner_device, dev_type;
```
`hal_broadcastradio_default.te`
```
allow hal_broadcastradio_default akshay_tuner_device:chr_file rw_file_perms;
```

---

## B.2 Product-common `device/akshay/common/` (same content in both trees)

### `device/akshay/common/common.mk`
```make
##### Akshay common (both trees) #####
-include device/akshay/common/products/*.mk

PRODUCT_PACKAGE_OVERLAYS := device/akshay/common/overlay $(PRODUCT_PACKAGE_OVERLAYS)

SYSTEM_EXT_PUBLIC_SEPOLICY_DIRS  += device/akshay/common/sepolicy/public
SYSTEM_EXT_PRIVATE_SEPOLICY_DIRS += device/akshay/common/sepolicy/private
BOARD_SEPOLICY_DIRS              += device/akshay/common/sepolicy/vendor

PRODUCT_COPY_FILES += \
    device/akshay/common/etc/permissions/platform_akshay.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/permissions/platform_akshay.xml

PRODUCT_BRAND := Akshay
PRODUCT_MODEL := LC-IVI
PRODUCT_MANUFACTURER := Akshay
BUILD_HOSTNAME := Akshay
BUILD_USERNAME := Akshay
PRODUCT_CHARACTERISTICS := nosdcard,automotive

PRODUCT_SYSTEM_DEFAULT_PROPERTIES += \
    ro.car.recovery.restart_runtime.enabled=false
```

### `device/akshay/common/products/car.mk`
```make
# AAOS core (CarService, car HALs client libs, car_product defaults)
$(call inherit-product, packages/services/Car/car_product/build/car.mk)
PRODUCT_PACKAGES += \
    CarService \
    CarFrameworkPackageStubs \
    android.car \
    car-frameworks-service \
    libcar-framework-service-jni \
    CarShell
PRODUCT_SYSTEM_EXT_PROPERTIES += \
    android.car.systemuser.headless=true \
    android.car.user.per_user_data=true
```

### `device/akshay/common/products/display.mk`
```make
# Two displays: center (DSI0, display 0) + cluster (DP0, display 1)
PRODUCT_SYSTEM_PROPERTIES += \
    ro.surface_flinger.primary_display_orientation=ORIENTATION_0 \
    persist.sys.hwc.forced_display_ids=0,1
PRODUCT_PACKAGES += ClusterHomeService ClusterHomeSample
```

### `device/akshay/common/products/ota.mk`
```make
PRODUCT_PACKAGES += update_engine update_verifier update_engine_sideload CarSystemUpdater
AB_OTA_UPDATER := true
AB_OTA_PARTITIONS += boot system system_ext product vendor vendor_boot vendor_dlkm system_dlkm dtbo vbmeta vbmeta_system
```

### `device/akshay/common/products/power.mk`
```make
PRODUCT_PACKAGES += CarPowerPolicyD
PRODUCT_COPY_FILES += \
    device/akshay/common/etc/power_policy.xml:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/power_policy.xml
```

### `device/akshay/common/products/overlay.mk`
```make
# RRO packages built from device/akshay/common/rro/*
RRO_PRODUCT_PACKAGES += \
    CarServiceOverlayAkshay \
    CarSettingsOverlayAkshay \
    CarSystemUIOverlayAkshay \
    FrameworkResOverlayAkshay
```

### `device/akshay/common/overlay/packages/services/Car/service/res/values/config.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Occupant zones: driver (center display) only; cluster is a non-touch display of the driver zone -->
    <string-array name="config_occupant_zones" translatable="false">
        <item>occupantZoneId=0,occupantType=DRIVER,seatRow=1,seatSide=driver</item>
    </string-array>
    <string-array name="config_occupant_display_mapping" translatable="false">
        <item>displayPort=0,displayType=MAIN,occupantZoneId=0</item>
        <item>displayPort=1,displayType=INSTRUMENT_CLUSTER,occupantZoneId=0</item>
    </string-array>
    <!-- Dynamic audio routing with zones from car_audio_configuration.xml -->
    <bool name="audioUseDynamicRouting">true</bool>
    <bool name="audioUseCarVolumeGroupMuting">true</bool>
    <bool name="audioPersistMasterMuteState">false</bool>
    <!-- Rear camera via EVS -->
    <bool name="config_evsEnabled">true</bool>
    <string name="config_evsCameraService" translatable="false">com.akshay.car.evs/.EvsCameraService</string>
    <string name="config_evsRearviewCameraId" translatable="false">/dev/video0</string>
    <!-- Cluster -->
    <string name="config_clusterHomeActivity" translatable="false">com.akshay.car.cluster/.ClusterActivity</string>
    <!-- Vehicle HAL power: suspend-to-RAM supported (STR controlled by power MCU) -->
    <bool name="config_enablePassengerSupport">false</bool>
    <integer name="config_maxSuspendWaitDuration">5000</integer>
</resources>
```

### `device/akshay/common/etc/audio/car_audio_configuration.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<carAudioConfiguration version="3">
    <zones>
        <zone name="primary zone" isPrimary="true" occupantZoneId="0">
            <zoneConfigs>
                <zoneConfig name="primary zone config 0" isDefault="true">
                    <volumeGroups>
                        <group name="media">
                            <device address="bus0_media_out">
                                <context name="music"/><context name="announcement"/>
                            </device>
                        </group>
                        <group name="navigation">
                            <device address="bus1_navigation_out">
                                <context name="navigation"/><context name="voice_command"/>
                            </device>
                        </group>
                        <group name="call">
                            <device address="bus2_call_out">
                                <context name="call"/><context name="call_ring"/>
                            </device>
                        </group>
                        <group name="system">
                            <device address="bus3_system_out">
                                <context name="alarm"/><context name="notification"/><context name="system_sound"/>
                                <context name="emergency"/><context name="safety"/><context name="vehicle_status"/>
                            </device>
                        </group>
                    </volumeGroups>
                </zoneConfig>
            </zoneConfigs>
        </zone>
    </zones>
</carAudioConfiguration>
```

### `device/akshay/common/etc/audio/audio_policy_configuration.xml`
Start from `device/qcom/sm6150_au/media/audio_policy_configuration.xml`; in the `primary` module declare the four bus outputs (`bus0_media_out`, `bus1_navigation_out`, `bus2_call_out`, `bus3_system_out`, type `AUDIO_DEVICE_OUT_BUS`) routed to `TDM-0..3` mixPorts, plus `bus0_mic_in` (`AUDIO_DEVICE_IN_BUS`) and `fm_tuner_in` (`AUDIO_DEVICE_IN_FM_TUNER`) on MI2S capture. Keep USB/BT/r_submix modules.

### `device/akshay/common/etc/power_policy.xml`
```xml
<powerPolicy version="1.0">
    <policyGroups defaultPolicyGroup="default_group">
        <policyGroup id="default_group">
            <defaultPolicy state="WaitForVHAL" id="system_power_policy_initial_on"/>
            <defaultPolicy state="On" id="policy_on"/>
        </policyGroup>
    </policyGroups>
    <policies>
        <policy id="policy_on">
            <otherComponents behavior="on"/>
        </policy>
    </policies>
</powerPolicy>
```

### `device/akshay/common/etc/permissions/platform_akshay.xml`
```xml
<permissions>
    <assign-permission name="android.permission.CAR_POWER" uid="system" />
    <assign-permission name="android.permission.CAR_VENDOR_EXTENSION" uid="system" />
</permissions>
```

### `device/akshay/common/rro/CarServiceOverlayAkshay/` (`Android.bp` + `AndroidManifest.xml`)
```
runtime_resource_overlay {
    name: "CarServiceOverlayAkshay",
    resource_dirs: ["res"],
    product_specific: true,
}
```
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.akshay.car.service.overlay">
    <overlay android:targetPackage="com.android.car" android:isStatic="true" android:priority="10"/>
</manifest>
```
(Repeat pattern for `CarSettingsOverlayAkshay` → `com.android.car.settings`, `CarSystemUIOverlayAkshay` → `com.android.systemui`, `FrameworkResOverlayAkshay` → `android`; put branding colours/strings in `res/values`.)

### `device/akshay/common/sepolicy/{public,private,vendor}/` — start empty with `.gitkeep`, add rules from `audit2allow` during bring-up.

## B.3 GAS switch `device/akshay/gas/arm64/` and `device/akshay/non_gas/arm64/`
`gas/arm64/gas_arm64.mk`
```make
$(call inherit-product-if-exists, vendor/google/arm64/products/gms.mk)
PRODUCT_PACKAGE_OVERLAYS := device/akshay/gas/arm64/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_SYSTEM_EXT_PROPERTIES += ro.setupwizard.mode=OPTIONAL
```
`non_gas/arm64/non_gas_arm64.mk`
```make
PRODUCT_PACKAGE_OVERLAYS := device/akshay/non_gas/arm64/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_SYSTEM_EXT_PROPERTIES += ro.setupwizard.mode=DISABLED
# AOSP substitutes
PRODUCT_PACKAGES += LatinIME
```
`gas/x86_64/gas_x86_64.mk` — same as arm64 with `vendor/google/x86_64/products/gms.mk` (emulator).

## B.4 Vendor-common `device/akshay/vendor_common/`
`vendor_common.mk`
```make
-include device/akshay/vendor_common/products/*.mk
```
`products/vhal.mk`
```make
# AIDL VHAL (SocketCAN) — vendor/akshay/hardware/interfaces/automotive/vehicle
PRODUCT_PACKAGES += android.hardware.automotive.vehicle@V3-akshay-service
PRODUCT_COPY_FILES += \
    vendor/akshay/hardware/interfaces/automotive/vehicle/config/DefaultProperties.json:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/vhalconfig/DefaultProperties.json \
    vendor/akshay/hardware/interfaces/automotive/vehicle/config/CanMap.json:$(TARGET_COPY_OUT_VENDOR)/etc/automotive/vhalconfig/CanMap.json
```
`products/radio.mk`, `products/evs.mk`, `products/gnss.mk`, `products/audiocontrol.mk` — one `PRODUCT_PACKAGES += <hal>` line each (names as in `device_packages.mk`; keeping them here too lets you drop a HAL per product).

## B.5 Vendor products

### `<<VENDOR>>/device/akshay/lc_ivi/AndroidProducts.mk`
```make
PRODUCT_MAKEFILES := $(LOCAL_DIR)/lc_ivi.mk
COMMON_LUNCH_CHOICES := lc_ivi-userdebug lc_ivi-user
```
### `<<VENDOR>>/device/akshay/lc_ivi/BoardConfig.mk`
```make
-include device/akshay/icb_lc/BoardConfig.mk
```
### `<<VENDOR>>/device/akshay/lc_ivi/lc_ivi.mk`
```make
##### Define lc_ivi (vendor, non-GAS) #####
$(call inherit-product, device/akshay/icb_lc/icb_lc.mk)
include device/akshay/non_gas/arm64/non_gas_arm64.mk
include device/akshay/common/common.mk
include device/akshay/vendor_common/vendor_common.mk
-include device/akshay/lc_ivi/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES_VENDOR),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES_VENDOR)
endif
PRODUCT_PACKAGE_OVERLAYS := device/akshay/lc_ivi/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := lc_ivi
PRODUCT_ENFORCE_RRO_TARGETS :=
PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE := 34359738368
```
### `<<VENDOR>>/device/akshay/lc_ivi_g/lc_ivi_g.mk`
Identical to `lc_ivi.mk` with `non_gas_arm64.mk` → `device/akshay/gas/arm64/gas_arm64.mk`, `PRODUCT_NAME := lc_ivi_g`, overlay dir `lc_ivi_g/overlay`, `products/` dir `lc_ivi_g/products`; `AndroidProducts.mk`/`BoardConfig.mk` same pattern.

### `<<VENDOR>>/device/akshay/lc_ivi/products/README.md`
```
One feature per .mk. Vendor-side only (HALs, firmware, kernel modules). Do not add apps here.
```

## B.6 QSSI tree — board layer `device/akshay/icbssi_lc/`

### `<<QSSI>>/device/akshay/icbssi_lc/icbssi_lc.mk`
```make
# System-side board product (inherits Qualcomm QSSI automotive)
-include vendor/akshay/hardware/interfaces/automotive/sepolicy.mk
$(call inherit-product, device/qcom/qssi_au/qssi_au.mk)

PRODUCT_NAME := icbssi_lc
TARGET_BASE_PRODUCT := qssi_au
TARGET_SYSTEM_PROP := device/akshay/icbssi_lc/system.prop
TARGET_BOARD_ODM_NAME := akshay
PRODUCT_BUILD_PRODUCT_IMAGE := true

DEVICE_FRAMEWORK_MANIFEST_FILE := device/akshay/icbssi_lc/framework_manifest.xml
TARGET_FS_CONFIG_GEN := device/akshay/icbssi_lc/config.fs

-include device/akshay/icbssi_lc/system_packages.mk

ifneq ($(TARGET_BUILD_VARIANT),user)
PRODUCT_SYSTEM_PROPERTIES += persist.dbg.keep_debugfs_mounted=true
endif
PRODUCT_PACKAGES += ScriptExecutor
```
### `<<QSSI>>/device/akshay/icbssi_lc/AndroidProducts.mk`
```make
PRODUCT_MAKEFILES := $(LOCAL_DIR)/icbssi_lc.mk
COMMON_LUNCH_CHOICES := icbssi_lc-userdebug icbssi_lc-user
```
### `<<QSSI>>/device/akshay/icbssi_lc/BoardConfig.mk`
```make
-include device/qcom/qssi_au/BoardConfig.mk
```
### `<<QSSI>>/device/akshay/icbssi_lc/framework_manifest.xml`
```xml
<manifest version="1.0" type="framework">
    <hal format="aidl"><name>android.frameworks.automotive.display</name><version>2</version><fqname>ICarDisplayProxy/default</fqname></hal>
</manifest>
```
### `<<QSSI>>/device/akshay/icbssi_lc/system_packages.mk`
```make
# Remove phone/tablet packages not wanted on a head unit
PRODUCT_PACKAGES_REMOVE := Camera2 Gallery2 Music Calendar Email Browser2 QuickSearchBox
```
### `<<QSSI>>/device/akshay/icbssi_lc/system.prop`
```
ro.config.low_ram=false
ro.lockscreen.disable.default=true
```
### `<<QSSI>>/device/akshay/icbssi_lc/config.fs` — copy of `device/qcom/qssi_au/config.fs`.

## B.7 QSSI common and products

### `<<QSSI>>/device/akshay/qssi_common/qssi_common.mk`
```make
-include device/akshay/qssi_common/products/*.mk
PRODUCT_PACKAGE_OVERLAYS := device/akshay/qssi_common/overlay $(PRODUCT_PACKAGE_OVERLAYS)
```
### `qssi_common/products/*.mk` (one per feature)
| File | Content |
|---|---|
| `CarLauncher.mk` | `PRODUCT_PACKAGES += CarLauncher` |
| `CarSettings.mk` | `PRODUCT_PACKAGES += CarSettings CarSettingsIntelligence` |
| `CarSystemUI.mk` | `PRODUCT_PACKAGES += CarSystemUI` ; `PRODUCT_SYSTEM_EXT_PROPERTIES += persist.sys.car_systemui=true` |
| `CarDialer.mk` | `PRODUCT_PACKAGES += CarDialerApp` (from `unbundled/packages/apps/Car/Dialer`) |
| `CarMedia.mk` | `PRODUCT_PACKAGES += CarMediaApp LocalMediaPlayer` |
| `CarMessenger.mk` | `PRODUCT_PACKAGES += CarMessengerApp` |
| `CarRadio.mk` | `PRODUCT_PACKAGES += CarRadioApp` |
| `Hvac.mk` | `PRODUCT_PACKAGES += LcHvac` (vendor/akshay/apps/LcHvac) |
| `Cluster.mk` | `PRODUCT_PACKAGES += LcCluster ClusterHomeService` |
| `Evs.mk` | `PRODUCT_PACKAGES += LcEvsApp CarEvsCameraPreviewApp` |
| `SystemUpdater.mk` | `PRODUCT_PACKAGES += CarSystemUpdater` |
| `Bugreport.mk` | `PRODUCT_PACKAGES += BugReportApp` |
| `PermissionController.mk` | `PRODUCT_PACKAGES += CarPermissionController` |
| `bootanimation.mk` | `PRODUCT_COPY_FILES += device/akshay/qssi_common/products/bootanimation.zip:$(TARGET_COPY_OUT_PRODUCT)/media/bootanimation.zip` |
| `CustomImage.mk` | see below |
| `PreinstalledPackage.mk` | `PRODUCT_COPY_FILES += device/akshay/common/etc/preinstalled-packages-product-akshay.xml:$(TARGET_COPY_OUT_SYSTEM_EXT)/etc/sysconfig/preinstalled-packages-product-akshay.xml` |
| `fonts.mk` | optional brand fonts |

`CustomImage.mk`
```make
PRODUCT_CUSTOM_IMAGE_MAKEFILES := \
  device/akshay/common/images/product_persist.mk \
  device/akshay/common/images/log.mk \
  device/akshay/common/images/otadata.mk
```
`device/akshay/common/images/product_persist.mk` (others analogous: `log` 419430400 `/mnt/log`, `otadata` 1073741824 `/mnt/otadata`)
```make
CUSTOM_IMAGE_MOUNT_POINT := /mnt/product/persist
CUSTOM_IMAGE_PARTITION_SIZE := 1073741824
CUSTOM_IMAGE_FILE_SYSTEM_TYPE := ext4
CUSTOM_IMAGE_DICT_FILE := device/akshay/common/images/custom_image.dict
CUSTOM_IMAGE_SELINUX := true
CUSTOM_IMAGE_SUPPORT_VERITY := false
CUSTOM_IMAGE_COPY_FILES :=
```

### `<<QSSI>>/device/akshay/lc_ivi_s/lc_ivi_s.mk`
```make
##### Define lc_ivi_s (QSSI, non-GAS) #####
$(call inherit-product, device/akshay/icbssi_lc/icbssi_lc.mk)
include device/akshay/non_gas/arm64/non_gas_arm64.mk
include device/akshay/common/common.mk
include device/akshay/qssi_common/qssi_common.mk
include device/akshay/lc_ivi_s/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES)
endif
PRODUCT_PACKAGE_OVERLAYS := device/akshay/lc_ivi_s/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := lc_ivi_s
PRODUCT_ENFORCE_RRO_TARGETS :=
```
`AndroidProducts.mk` (`lc_ivi_s-userdebug lc_ivi_s-user`), `BoardConfig.mk` (`-include device/akshay/icbssi_lc/BoardConfig.mk`), `products/.gitkeep`.
`lc_ivi_s_g/` identical with `gas_arm64.mk` and `PRODUCT_NAME := lc_ivi_s_g`.

### `<<QSSI>>/device/akshay/emu_lc_ivi_car/`
Copy `device/honda/23m/emu_pf23_s34_g_car/*` as a template, replace `honda/23m` → `akshay`, `pf23_s34_g` → `lc_ivi`, `Honda` → `Akshay`; `emu_lc_ivi_car.mk`:
```make
include device/akshay/gas/x86_64/gas_x86_64.mk
include device/akshay/common/emulator/common.mk
include device/akshay/emu_lc_ivi_car/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES)
endif
PRODUCT_NAME := emu_lc_ivi_car
PRODUCT_DEVICE := $(PRODUCT_NAME)
PRODUCT_BRAND := Akshay
PRODUCT_MODEL := LC-IVI
PRODUCT_MANUFACTURER := $(PRODUCT_BRAND)
PRODUCT_SYSTEM_EXT_PROPERTIES += ro.setupwizard.mode=DISABLED
PRODUCT_SDK_ADDON_SYS_IMG_SOURCE_PROP := device/akshay/emu_lc_ivi_car/source.properties
```
`device/akshay/common/emulator/common.mk` inherits `device/generic/car/emulator/aosp_car_emulator.mk` + `$(SRC_TARGET_DIR)/product/aosp_x86_64.mk`, then `device/akshay/common/common.mk` and `device/akshay/qssi_common/qssi_common.mk`; `BoardConfig.mk` includes `device/generic/car/emulator/BoardConfig.mk`-equivalent (`device/generic/goldfish/board/BoardConfig.mk` x86_64) with `BOARD_EMULATOR_DYNAMIC_PARTITIONS_SIZE := 5368709120`.

## B.8 Vendor HAL / app / kernel repos `vendor/akshay/`

### `vendor/akshay/hardware/interfaces/automotive/vehicle/` — AIDL VHAL with SocketCAN
```
Android.bp
vhal.rc
vhal.xml                      (VINTF fragment, same content as manifest hal entry)
src/
  main.cpp                    (binder thread pool, registers IVehicle/default)
  CanVehicleHardware.{h,cpp}  (implements IVehicleHardware)
  CanBus.{h,cpp}              (SocketCAN raw + CAN-FD, epoll thread)
  CanMap.{h,cpp}              (JSON: CAN id/bit-offset/len/scale -> VehicleProperty)
  PmcuClient.{h,cpp}          (binder/AIDL to akshay_pmcu_daemon: power state, keys, ign)
config/
  DefaultProperties.json      (copy of hardware/interfaces/automotive/vehicle/aidl/impl/default_config/config/DefaultProperties.json, trimmed)
  CanMap.json
```
`Android.bp`
```
cc_binary {
    name: "android.hardware.automotive.vehicle@V3-akshay-service",
    vendor: true,
    relative_install_path: "hw",
    init_rc: ["vhal.rc"],
    vintf_fragments: ["vhal.xml"],
    srcs: ["src/*.cpp"],
    defaults: ["VehicleHalDefaults", "android-automotive-large-parcelable-defaults"],
    static_libs: [
        "DefaultVehicleHal",
        "VehicleHalUtils",
        "VehicleHalJsonConfigLoaderEnableTestProperties",
        "libjsoncpp",
    ],
    shared_libs: ["libbinder_ndk", "liblog", "libutils", "libbase"],
    cflags: ["-Wall", "-Werror"],
}
```
`CanMap.json` (example entries; real values come from the vehicle DBC)
```json
{
  "bitrate": 500000, "dbitrate": 2000000, "fd": true,
  "signals": [
    {"prop": "PERF_VEHICLE_SPEED", "canId": "0x1F4", "startBit": 0,  "length": 16, "scale": 0.01, "offset": 0, "unit": "m/s"},
    {"prop": "GEAR_SELECTION",     "canId": "0x1F8", "startBit": 0,  "length": 4,  "map": {"0":"NEUTRAL","1":"DRIVE","2":"REVERSE","3":"PARK"}},
    {"prop": "PARKING_BRAKE_ON",   "canId": "0x1F8", "startBit": 8,  "length": 1},
    {"prop": "HVAC_TEMPERATURE_SET","canId": "0x2A0","startBit": 0,  "length": 8,  "scale": 0.5, "offset": 16, "areaId": "SEAT_ROW_1_LEFT", "tx": true},
    {"prop": "HVAC_FAN_SPEED",     "canId": "0x2A0", "startBit": 8,  "length": 4,  "areaId": "SEAT_ROW_1_LEFT", "tx": true},
    {"prop": "HVAC_AC_ON",         "canId": "0x2A0", "startBit": 12, "length": 1,  "areaId": "SEAT_ROW_1_LEFT", "tx": true},
    {"prop": "NIGHT_MODE",         "canId": "0x3C0", "startBit": 0,  "length": 1},
    {"prop": "DOOR_OPEN",          "canId": "0x3C1", "startBit": 0,  "length": 4,  "areaBits": ["DOOR_ROW_1_LEFT","DOOR_ROW_1_RIGHT","DOOR_ROW_2_LEFT","DOOR_ROW_2_RIGHT"]}
  ],
  "pmcu": {"AP_POWER_STATE_REQ": true, "IGNITION_STATE": true, "HW_KEY_INPUT": true}
}
```
`CanVehicleHardware` behaviour: on start, load JSON → property store; `CanBus` thread decodes frames → `onPropertyChange`; `setValues()` for `tx:true` signals encodes & sends; power props from `PmcuClient`.

### `vendor/akshay/hardware/interfaces/automotive/{audiocontrol,broadcastradio,evs,gnss}/`
| HAL | Base to fork | Device glue |
|---|---|---|
| audiocontrol | `hardware/interfaces/automotive/audiocontrol/aidl/default` | ducking/focus → amp volume over I²C (`/dev/i2c-5`, TDA7802) |
| broadcastradio | `hardware/interfaces/broadcastradio/aidl/default` (virtual) → real tuner | TEF6686 I²C driver (`Tef6686.{h,cpp}`: tune/seek/RDS), audio via `fm_tuner_in` |
| evs | `hardware/interfaces/automotive/evs/aidl/impl/default` | V4L2 `/dev/video0` (ADV7280-M), display via `ICarDisplayProxy` |
| gnss | `hardware/interfaces/gnss/aidl/default` | NMEA parser on `/dev/ttyHS1` (u-blox), PPS optional |

Each: `Android.bp` (`cc_binary`, `vendor: true`, `vintf_fragments`), `*.rc`, `*.xml`.

### `vendor/akshay/pmcu/` — `akshay_pmcu_daemon` (SPI RPC to S32K144) + AIDL `com.akshay.pmcu.IPmcu` (ign state, keys, requestSuspend, kickWatchdog). Kernel side: `drivers/akshay/pmcu_spi.c` exposes `/dev/pmcu` (or use `spidev` first).

### `vendor/akshay/apps/`
| App | Purpose | Base |
|---|---|---|
| `LcHvac` | HVAC bar/overlay on center display using `CarHvacManager`/`CarPropertyManager` | `packages/apps/Car/Hvac` (reference) |
| `LcCluster` | Cluster UI (speed, gear, nav turn card, media) on display 1 via `ClusterHomeManager` | `packages/apps/Car/Cluster/ClusterHomeSample` |
| `LcEvsApp` | Rear-camera full-screen (`CarEvsManager`) | `packages/services/Car/cpp/evs/apps/default` |
| `LcCarPlayService` | iAP2/CarPlay (requires Apple MFi; placeholder project) | — |

### `vendor/akshay/sepolicy/{vendor,public,private}` + `vendor/akshay/hardware/interfaces/automotive/sepolicy.mk`
```make
SYSTEM_EXT_PUBLIC_SEPOLICY_DIRS  += vendor/akshay/sepolicy/public
SYSTEM_EXT_PRIVATE_SEPOLICY_DIRS += vendor/akshay/sepolicy/private
```

### Kernel: `kernel_platform/msm-kernel/arch/arm64/boot/dts/akshay/`
Files and content per [ICB_LC_Hardware_Design.md §9](ICB_LC_Hardware_Design.md). `Makefile`:
```make
dtbo-$(CONFIG_ARCH_SA6155P) += sa6155p-icb-lc-overlay.dtbo
sa6155p-icb-lc-overlay.dtbo-base := ../vendor/qcom/sa6155p.dtb
```
`BUILD.bazel` / `platform_map.bzl`: copy `dts/alpine/` versions, replace file names; register in `kernel_platform/msm-kernel/arch/arm64/boot/dts/Makefile` (`subdir-y += akshay`).
Config fragment `kernel_platform/msm-kernel/arch/arm64/configs/vendor/akshay/akshay_icb_lc.config` (content in hardware doc §9).

## B.9 Build script `A15_lc_ivi_build.sh` (root of share)
Copy `A15_full_build_v6.sh`, change only the manual block and flavor-specific values:
```bash
build_env="/home/kpit/AOSP15/snapdragon-auto-gen3-la"
qssi_lunch_combo="lc_ivi_s_g-userdebug"
vendor_lunch_combo="lc_ivi_g-userdebug"
cores="-j16"
vendor_output_dir="$build_env/apps_vendor/LINUX/android/out/target/product/sm6150_au"
# build_image_standalone.py ... --target_lunch sm6150_au
# python build.py --flavors=6155
# PCAT ... -FLAVOR 6155
# ota(): paths aop_6155/, tz_6155/, boot_6155/boot_images/QcomPkg/SDMPkg/6155/Bin/AU/RELEASE/xbl.elf, common/build/ufs/6155/bin/
folder_name="AKSHAY_UFS_${build_id}_${current_date}_${current_time}_${build_type}_${build_info}"
```
Remove `carmodel.img` copies (not used).

## B.10 Repo manifest `.repo/local_manifests/akshay.xml` (both trees)
```xml
<manifest>
  <remote name="akshay" fetch="ssh://git@git.akshay.local/ivi/" />
  <project name="device/akshay/common"       path="device/akshay/common"       remote="akshay" revision="main" />
  <project name="device/akshay/gas"          path="device/akshay/gas"          remote="akshay" revision="main" />
  <project name="device/akshay/non_gas"      path="device/akshay/non_gas"      remote="akshay" revision="main" />
  <project name="device/akshay/icb_lc"       path="device/akshay/icb_lc"       remote="akshay" revision="main" groups="vendor" />
  <project name="device/akshay/lc_ivi"       path="device/akshay/lc_ivi"       remote="akshay" revision="main" groups="vendor" />
  <project name="device/akshay/lc_ivi_g"     path="device/akshay/lc_ivi_g"     remote="akshay" revision="main" groups="vendor" />
  <project name="device/akshay/vendor_common" path="device/akshay/vendor_common" remote="akshay" revision="main" groups="vendor" />
  <project name="device/akshay/icbssi_lc"    path="device/akshay/icbssi_lc"    remote="akshay" revision="main" groups="qssi" />
  <project name="device/akshay/qssi_common"  path="device/akshay/qssi_common"  remote="akshay" revision="main" groups="qssi" />
  <project name="device/akshay/lc_ivi_s"     path="device/akshay/lc_ivi_s"     remote="akshay" revision="main" groups="qssi" />
  <project name="device/akshay/lc_ivi_s_g"   path="device/akshay/lc_ivi_s_g"   remote="akshay" revision="main" groups="qssi" />
  <project name="device/akshay/emu_lc_ivi_car" path="device/akshay/emu_lc_ivi_car" remote="akshay" revision="main" groups="qssi" />
  <project name="vendor/akshay/hardware"     path="vendor/akshay/hardware"     remote="akshay" revision="main" />
  <project name="vendor/akshay/apps"         path="vendor/akshay/apps"         remote="akshay" revision="main" />
  <project name="vendor/akshay/pmcu"         path="vendor/akshay/pmcu"         remote="akshay" revision="main" />
  <project name="vendor/akshay/sepolicy"     path="vendor/akshay/sepolicy"     remote="akshay" revision="main" />
  <project name="kernel/dts/akshay" path="apps_vendor/LINUX/android/kernel_platform/msm-kernel/arch/arm64/boot/dts/akshay" remote="akshay" revision="main" groups="vendor" />
</manifest>
```

---

# PART C — Generation procedure (for an engineer or agent)

## C.1 Order
1. Create repos/directories listed in B.10 (empty, with `.gitkeep`).
2. Write `device/akshay/common/**` (B.2), `gas/`, `non_gas/` (B.3) — shared by both trees.
3. Vendor tree: `icb_lc/` (B.1), `vendor_common/` (B.4), `lc_ivi/`, `lc_ivi_g/` (B.5).
4. QSSI tree: `icbssi_lc/` (B.6), `qssi_common/` (B.7), `lc_ivi_s/`, `lc_ivi_s_g/`, `emu_lc_ivi_car/`.
5. `vendor/akshay/**` HALs: start by **copying** the AOSP default implementations named in B.8, rename module names, add `-akshay` suffix, make them build, then add the device glue.
6. Kernel DT + config fragment (B.8) using the hardware doc §9.
7. Build script + local manifest (B.9, B.10).

## C.2 Placeholders to resolve before first build
| Placeholder | Where | Source |
|---|---|---|
| `*` GPIO numbers (MCU_IRQ, TP_INT, BT_EN, DP_HPD, …) | DTS pinctrl | SoM pin list + SA6155P pin assignment |
| `avb_rsa4096.pem` | `BoardConfigVendor.mk` | OEM HSM (never commit private key; use `BOARD_AVB_KEY_PATH` pointing to a signing server mount) |
| `CanMap.json` ids | VHAL | Vehicle DBC |
| `vendor/google/arm64/products/gms.mk` | `gas_arm64.mk` | Google GAS drop (after agreement); build is clean without it due to `inherit-product-if-exists` |
| Tuner/amp register tables | broadcastradio/audiocontrol HALs | NXP/ST datasheets |
| `bootanimation.zip`, RRO colours | qssi_common | Design team |

## C.3 Verification
```bash
# QSSI tree
cd apps_qssi/LINUX/android && . build/envsetup.sh
lunch lc_ivi_s-userdebug  && m -j nothing          # product graph resolves
lunch lc_ivi_s_g-userdebug && m -j nothing
lunch emu_lc_ivi_car-userdebug && m -j nothing
./build.sh -j16 dist --qssi_only && make custom_images

# Vendor tree
cd apps_vendor/LINUX/android && . build/envsetup.sh
lunch lc_ivi-userdebug && m -j nothing
m check-vintf-all                                   # device manifest vs framework matrix
./build.sh -j16 dist --target_only

# Merge + flash
bash A15_lc_ivi_build.sh                            # super, meta, PCAT, OTA

# On device
adb shell dumpsys car_service | head -50            # VHAL connected, occupant zones 0 with 2 displays
adb shell dumpsys SurfaceFlinger --displays         # 2 displays
adb shell cansend can0 1F4#1027                     # speed 42.0 -> dumpsys car_service shows PERF_VEHICLE_SPEED
adb shell dumpsys car_service --list-props PERF_VEHICLE_SPEED
adb shell ip -details link show can0                # CAN-FD up
adb shell cmd car_service inject-key 3              # HOME
adb shell getevent -l                               # touch gt9271
adb shell dumpsys media.audio_policy | grep bus     # 4 buses
adb shell cmd car_service set-property-value 0x11400400 1 # (example) test VHAL set path -> CAN tx
adb shell dmesg | grep -iE 'avc: denied' | wc -l    # 0 before user build

# Compliance subset
cts-tradefed run cts -m CtsCarTestCases
vts-tradefed run vts -m VtsHalAutomotiveVehicle_TargetTest
vts-tradefed run vts -m VtsHalBroadcastradioAidlTargetTest
```

## C.4 Definition of done (Phase A software)
* Both lunch combos build `dist` with zero local patches outside `device/akshay`, `vendor/akshay`, `dts/akshay`, `A15_lc_ivi_build.sh`.
* Boots to `CarLauncher` on display 0 and `LcCluster` on display 1 on the SA6155P SoM dev-kit (ADP-STAR or SoM carrier) **before** ICB-LC rev A arrives; CAN via USB-CAN adapter on the dev-kit.
* `lc_ivi_s_g` builds without GMS (warns only) and with GMS once the drop is present.
