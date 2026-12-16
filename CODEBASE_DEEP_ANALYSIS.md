# AOSP15 Honda 23M IVI — Deep Codebase Analysis & Recreation Guide

> Purpose: this single document captures everything needed to **recreate the codebase structure on another system that has no access** to `\\10.159.52.184\sambashare\AOSP15`. It records (a) where the code comes from (repo manifests, branches, upstream tags), (b) the exact layering/inheritance model, (c) verbatim contents of every structural makefile that defines the product, (d) the kernel/device-tree pattern, (e) the full build/flash/OTA flow, and (f) a step-by-step recreation procedure with a checklist of what can and cannot be regenerated.
>
> Snapshot date: 2026-12-16. Source of truth: `\\10.159.52.184\sambashare\AOSP15` (build host path `/home/kpit/AOSP15`). Local mirror of `device/honda/23m` = `d:\Akshay\23m`.

---

## Table of contents

1. [Executive summary](#1-executive-summary)
2. [Top-level tree layout](#2-top-level-tree-layout)
3. [Repo manifests — the recipe for the tree](#3-repo-manifests--the-recipe-for-the-tree)
4. [Layered architecture](#4-layered-architecture)
5. [Layer 0 — Qualcomm base (`device/qcom`)](#5-layer-0--qualcomm-base-devicecom)
6. [Layer 1 — Tier-1 board (`device/alpine`)](#6-layer-1--tier-1-board-devicealpine)
7. [Layer 2 — OEM common (`device/honda/common`)](#7-layer-2--oem-common-devicehondacommon)
8. [Layer 3 — OEM program tree (`device/honda/23m`)](#8-layer-3--oem-program-tree-devicehonda23m)
9. [Product variant matrix](#9-product-variant-matrix)
10. [Package catalog (`qssi_common/products`)](#10-package-catalog-qssi_commonproducts)
11. [Mechanisms: overlays/RRO, sepolicy, custom images, properties](#11-mechanisms-overlaysrro-sepolicy-custom-images-properties)
12. [Emulator (x86_64 AVD) products](#12-emulator-x86_64-avd-products)
13. [Honda proprietary stack (`vendor/honda`)](#13-honda-proprietary-stack-vendorhonda)
14. [Kernel & device tree](#14-kernel--device-tree)
15. [Build, image, flash and OTA flow](#15-build-image-flash-and-ota-flow)
16. [Recreating the codebase on another system](#16-recreating-the-codebase-on-another-system)
17. [Appendix A — verbatim structural files](#appendix-a--verbatim-structural-files)
18. [Appendix B — SA6155P / SA8155P hardware facts from DT](#appendix-b--sa6155p--sa8155p-hardware-facts-from-dt)

---

## 1. Executive summary

| Item | Value |
|---|---|
| Android version | Android 15 (AOSP `aosp.lnx.15.3.r1-rel` via CodeLinaro), kernel 6.1 (`kernel.lnx.6.1.r31-rel`, GKI 2.0 prebuilt `boot-6.1`) |
| SoC family | Qualcomm Snapdragon Automotive Gen3: SA8155P (`msmnile_au`, 8155), SA6155P (`sm6150_au`, 6155), SA8195P (8195) |
| BSP release | `snapdragon-auto-la-3-7-1_hlos_dev_boot` (Qualcomm "LA.3.7.1"), branch `15-8155-s34-bsp-dev` |
| Tier-1 | Alps Alpine — board `icb8155` (vendor side) / `icbssi` (system side), kernel defconfig `alpine/alpine-auto-sa8155_defconfig` |
| OEM | Honda, program "23M", products `h_30a`, `h_3bh`, `h_3bh_v`, `pf23_s34` with `_g` (GAS) / `_s` (system/QSSI) suffixes |
| Build model | **Dual tree**: `apps_qssi` (system/QSSI, lunch `pf23_s34_s_g`) + `apps_vendor` (vendor, lunch `pf23_s34_g`), merged into `super.img` by `build_image_standalone.py`, then Qualcomm meta build (`common/build/build.py --flavors=8155`) and PCAT flat UFS image |
| Source control | Gerrit `https://gerrit-replica.honda-ivi.com/`, branches `15-8155-s34-dev`, `15-8155-s34-qssi-dev`, `15-8155-s34-vendor-dev`, `15-8155-s34-happi-dev`, `15-8155-s34-bsp-*-dev` |
| Key idea | Each layer only (1) inherits the layer below, (2) wildcard-includes `products/*.mk` (one package per file), (3) prepends its `overlay/` to `PRODUCT_PACKAGE_OVERLAYS`, (4) appends sepolicy dirs |

---

## 2. Top-level tree layout

```
AOSP15/                                   (= /home/kpit/AOSP15 on the build host)
├── .repo/                                repo metadata (manifests described in §3)
├── A15_full_build_v6.sh                  one-shot build orchestrator (§15)
├── unbundled/                            unbundled Car apps + prebuilt SDK/JDK
│   ├── packages/apps/Car/{BugReport,Dialer,Media,Messenger,libs}
│   └── prebuilts/{fullsdk-linux,jdk,ktlint,sdk}
└── snapdragon-auto-gen3-la/              Qualcomm BSP root ("build_env")
    ├── contents.xml                      PCAT/meta content description
    ├── about.html
    ├── common/build/                     meta build: build.py, fastboot_*.py, ufs/, emmc/, bin/, app/, lib/
    ├── apps_qssi/LINUX/android/          ANDROID TREE #1 — system/QSSI (lunch *_s*)
    ├── apps_qssi14/, apps_qssi15/        older/alternate QSSI trees (manifest path points to apps_qssi15; host symlinks apps_qssi)
    ├── apps_vendor/LINUX/android/        ANDROID TREE #2 — vendor (lunch pf23_s34_g etc.); contains kernel_platform/
    ├── apps_kernel/                      kernel artefacts
    ├── boot_6155/ boot_8155/ boot_8195/  XBL/UEFI (boot_images/QcomPkg/SDMPkg/855/Bin/AU/RELEASE/xbl.elf, xbl_config.elf)
    ├── tz_6155/ tz_8155/ tz_8195/        TrustZone (trustzone_images/build/ms/bin/YAQAANAA/{tz,hyp,cmnlib,cmnlib64,devcfg_auto,uefi_sec}.mbn)
    ├── tz_apps/                          QTEE apps (qtee_tas/build/ms/bin/YAQAANAA/keymint.mbn)
    ├── aop_6155/ aop_8155/ aop_8195/     Always-On Processor (aop_proc/build/ms/bin/AAAAANAZO/aop.mbn)
    ├── adsp_*/ cdsp_*/                   Hexagon DSP images (dspso.bin via common/build/bin/8155)
    ├── mpss_8155/                        modem (NON-HLOS.bin via common/build/ufs/8155/bin)
    ├── btfm_gen/ btfm_hsp/ btfm_hst/ btfm_rome/ btfm_rome_34/ btfw_hsp/   BT firmware (BTFM.bin)
    ├── wlan_gen/ wlan_hsp/ wlan_hst/ wlan_rome/                            WLAN firmware
    ├── npu/ video/ video_6155/           NPU & video firmware
    └── common/core_qupv3fw/sdm855/qupv3fw.elf
```

Each Android tree (`apps_qssi/LINUX/android`, `apps_vendor/LINUX/android`) is a normal AOSP root: `build/ device/ vendor/ frameworks/ packages/ hardware/ system/ kernel/ out/ build.sh snap_release.xml sync*.sh`. The vendor tree additionally holds `kernel_platform/` (msm-kernel 6.1 + Kleaf/Bazel), `shortcut-fe/`, `internal_config.proto`, `user_config.proto`.

`device/` subfolders in **both** trees: `alpine amlogic common generic google google_car honda linaro qcom sample`.
`vendor/` subfolders in **both** trees: `alpine google honda qcom widevine`.

---

## 3. Repo manifests — the recipe for the tree

### 3.1 Root manifest (`.repo/manifests/default.xml`)

```xml
<manifest>
  <remote fetch="https://gerrit-replica.honda-ivi.com/" name="gerrit" />
  <default remote="gerrit" revision="refs/heads" />

  <submanifest groups="qssi,emulator" name="qssi"      manifest-name="qssi.xml"      path="snapdragon-auto-gen3-la/apps_qssi15/LINUX/android" revision="15-8155-s34-dev" />
  <submanifest groups="vendor"        name="vendor"    manifest-name="vendor.xml"    path="snapdragon-auto-gen3-la/apps_vendor/LINUX/android" revision="15-8155-s34-dev" />
  <submanifest groups="unbundled"     name="unbundled" manifest-name="unbundled.xml" path="unbundled" revision="15-8155-s34-dev" inherit-default="true" />

  <project groups="vendor,emulator,qssi,unbundled" name="qualcomm/snapdragon-auto-la-3-7-1_hlos_dev_boot"
           path="snapdragon-auto-gen3-la" remote="gerrit"
           revision="39232fb21d33ca8d5553365c6cb03292f45f78b9" upstream="15-8155-s34-bsp-dev" />
</manifest>
```

→ The **non-HLOS firmware + meta build** (`snapdragon-auto-gen3-la` itself) is one git project; the two Android trees and `unbundled` are repo **submanifests**.

### 3.2 Include chains

```
qssi.xml                                   vendor.xml                                   unbundled.xml
├─ common.xml                              ├─ common.xml                                ├─ unbundled/ub-automotive-master-20241205.xml
│  ├─ common/core_happi.xml                │  └─ (same)                                 └─ unbundled/honda-customize.xml
│  └─ common/honda-appended-common.xml     ├─ vendor/vendor_qssi_clo.xml
├─ qssi/qssi_clo.xml        (AOSP/CLO)     ├─ vendor/vendor_qssi-boost-submodules.xml
├─ qssi/qssi-boost-submodules.xml          ├─ vendor/vendor_clo.xml
├─ qssi/qssi_bsp.xml        (QC BSP)       ├─ vendor/kernelplatform_clo.xml  (kernel 6.1 + Kleaf)
├─ qssi/qssi_core_happi.xml                ├─ vendor/vendor_qssi_bsp.xml
├─ qssi/qssi_happi.xml      (Alpine)       ├─ vendor/vendor_bsp.xml
├─ qssi/honda-customize-qssi.xml (AOSP forks) ├─ vendor/vendor_qssi_happi.xml
└─ qssi/honda-appended-qssi.xml (Honda)    ├─ vendor/vendor_happi.xml
                                           └─ vendor/honda-appended-vendor.xml
```

Naming: `clo` = CodeLinaro (public AOSP/QC opensource mirror), `bsp` = Qualcomm proprietary/CAF release, `happi` = Alps Alpine ("HAPPI" platform), `honda-customize` = **Honda forks of AOSP projects** (`remove-project` + re-add on Honda branch), `honda-appended` = **Honda-only projects**.

### 3.3 Upstream tags (needed to rebuild from public sources)

| Component | Upstream branch/tag (from manifests) | Public location |
|---|---|---|
| AOSP platform projects | `refs/heads/aosp.lnx.15.3.r1-rel` | CodeLinaro `https://git.codelinaro.org/clo/la/` |
| QSSI auto device | `device/qcom/qssi_au` @ `qcom-qssi-auto.lnx.15.0.r5-rel` | CLO |
| QSSI generic device | `device/qcom/qssi*` @ `qcom-sysintf.lnx.15.0.r18-rel` | CLO |
| QC sepolicy | `device/qcom/sepolicy` @ `auto-sepolicy-sysintf.lnx.15.0.r13-rel` | CLO |
| Kernel | `kernel/qcom` (msm-kernel) @ `kernel.lnx.6.1.r31-rel`; `kernel/common` @ `ks-kernel.lnx.3.0.r30-rel`; `kernel/build` @ `kernel.lnx.6.1.r31-rel` | CLO |
| ABL/UEFI | `abl/tianocore/edk2` @ `uefi.lnx.5.0.r32-rel` | CLO |
| QC audio HAL | `audio-hal.lnx.8.0.r107-rel`, `audio-android-hal.lnx.1.0.r46-rel` | CLO |
| QC CAN kernel | `vnw-can.lnx.2.1.r2-rel`; virtual PTP `vnw-virtptp.lnx.2.0.r7-rel`; GNSS sirf `gnss_sirf-kernel.lnx.1.0.r1-rel` | CLO |
| Unbundled Car apps | `ub-automotive-master-20241205` | AOSP `ub-automotive-master` |
| Alpine | `15-8155-s34-happi-dev` (`vendor/alpine/...`), widevine `14-8155-s34-happi-dev` | **private** |
| Honda | `15-8155-s34-dev`, `15-8155-s34-qssi-dev`, `15-8155-s34-vendor-dev` | **private** |
| Qualcomm proprietary (`vendor/qcom/proprietary`, firmware) | `15-8155-s34-bsp-*-dev` | **private / Qualcomm ChipCode** |

### 3.4 Honda-forked AOSP projects (`qssi/honda-customize-qssi.xml`)

These AOSP projects are replaced by Honda branches (`15-8155-s34-qssi-dev`): `build/make` (as `platform/build_repo`), `build/release`, `build/soong`, `cts`, `external/{abseil-cpp,mdnsresponder,libyuv,icu,cldr}`, `frameworks/{av,base,native,opt/telephony,opt/car/services,opt/vcard}`, `packages/apps/Car/{Launcher,LinkViewer,Notification,Settings,SystemUI,SystemUpdater,MessengerPrebuilt}`, `packages/apps/{DocumentsUI,Settings}`, `packages/modules/{DnsResolver,HealthFitness,IntentResolver,Wifi,Bluetooth,Connectivity,Permission}`, `packages/providers/{MediaProvider,ContactsProvider}`, `packages/services/{Car,Telecomm}`, `system/{core,netd,update_engine,timezone}`, `libcore`, `prebuilts/sdk`, `device/generic/{car,goldfish}`, `device/google/cuttlefish`.

> Implication for recreation: a **clean AAOS product does not need any of these forks**; use stock AOSP projects at `android-15.0.0_rX`.

### 3.5 Honda-only projects (`honda-appended-*.xml`) — complete list

Common (both trees, `honda-appended-common.xml`): `device/honda/23m`, `device/honda/common`, `vendor/honda/common`, `vendor/honda/apps/ExcludePackages`, `vendor/google` (GAS drop).

QSSI tree (`honda-appended-qssi.xml`):
- `vendor/honda/hardware/interfaces/automotive` (branch `15-8155-s34-dev`), `vendor/honda/hardware/emulator/{implements,interfaces}/automotive`
- `vendor/honda/apps/*` — Alexa, Am, AmTraffic, AmbientLight, AmbientLightSettings, Analytics, AndroidAuto, ApplicationAlter, AudioSourceCommon, BtAudio, BtSettings, CabinTalk, Camera, CameraSettings, CarPlay, CarUiLibOverlay, Clock, Compass, ConnectionsSettings, Dab, DefaultKeyboardStabilizer, DeveloperDebug, DevelopmentTools, DigitalOwnersManual, DisplaySettings, Dtv, EcoTrip, Fm, FrameworkResOverlay, GalaxyWallpaper, Home, HondaLink, HondaThemeApp, HvacControl, IdsSettings, InitialSetup, Internavi, LanguageSettings, Let, MapsSettings, MassageSeat, MediaCard, MeterCooperation, PermissionController, PersonalSettings, Phone, PlayAutoInstallStub, PowerFlow, PrivacySettings, RadioInterruption, ResourceOverlay, Settings, SetupWizard, Sfd, SiriusXm, SmartPhoneCooperation, SoundSettings, SoundVolume, SystemBoot, SystemError, SystemSettings, SystemUi, SystemUpdate, TelematicsControl, TemplatesHostOverlay, Unbundled, UsbAudioVideo, VehicleSettings, VendorInputMethodService, VoiceSettings, WakeUpWordDiag, WifiHotspot, WifiSettings, Etc, logr
- `vendor/honda/services/*` — BtSettingsService, CarPlayService, CarPlayWakeUpWordService, DiagService, DtvService, EVLinkageServices, HondaLinkService, IPodService, IapService, LetService, LinkManagerService, LocationService, LogRService, RadioService, ScreenShotService, SystemDaemonService, SystemUpdateService, TelematicsControlService, VehicleDaemonService, VenderExtentionService, VmsMediatorService, WifiSettingsService
- `vendor/honda/frameworks/*` — AutoCore, hsapi, hul, SystemMonitorService, libs/{SimpleStateMachine,StateMachineFw,WirelessCharger}
- `vendor/honda/providers/*` — AutomotiveSettings, CompanionDeviceProvider, ConnectionDeviceProvider, FavoritesProvider, SmartPhoneProvider, WhitelistProvider
- `vendor/honda/native/*` — emulator, ethernet, fcp, hslog, networkcommon, someip, tuner
- `vendor/honda/external/*` — alexa, alexa-auto-sdk, Analytics-oss, assistantsuggestion, boost, curl, ebtables, license-for-guava, maven/mirror, moshi, nghttp2, okio, openssl, opus, protobuf, sdl-java-suite, sqlite, threadpool, vsomeip, cts, product, libphonenumber, and **`platform-*` = Honda-patched copies of AOSP apps** (platform-frameworks-libs-systemui, platform-packages-apps-Car-{Dialer,Launcher,libs,Settings}, platform-packages-apps-Launcher3, platform-packages-apps-packageinstaller, platform-packages-providers-ContactsProvider, platform-packages-services-Car)
- `vendor/honda/hsapi-cts`, `vendor/honda/tools/fcp_config`
- `vendor/qcom/opensource/core-utils` re-pinned to `15-8155-s34-qssi-dev` with linkfiles → `build.sh`, `vendor/qcom/build/tasks/{QSSI_violators,QMAA_enforcement,vendor_prop_context_restriction}.mk`, `kernel/Android.mk`, `disregard/Android.mk`

Vendor tree (`honda-appended-vendor.xml`): `vendor/honda/apps/DevelopmentTools`, `vendor/honda/native/recovery`, `vendor/honda/apps/ResourceOverlay`, `vendor/honda/hardware/interfaces/automotive`, `vendor/qcom/opensource/core-utils` (vendor branch).

Unbundled (`unbundled/honda-customize.xml`): `packages/apps/Car/{Dialer,Media,BugReport,Messenger}` on `15-8155-s34-qssi-dev`.

---

## 4. Layered architecture

```mermaid
flowchart TB
  subgraph L0["Layer 0 — Qualcomm (device/qcom)"]
    Q_V["vendor tree: device/qcom/msmnile_au (8155) | sm6150_au (6155)\nBoardConfig.mk, <soc>.mk, fstab, manifest.xml, media_*.xml"]
    Q_S["qssi tree: device/qcom/qssi_au\nqssi_au.mk, BoardConfig.mk, config.fs"]
    Q_C["device/qcom/common, vendor-common, sepolicy, sepolicy_vndr\nvendor/qcom/opensource/core-utils (build.sh, build_image_standalone.py)"]
  end
  subgraph L1["Layer 1 — Tier-1 Alpine (device/alpine)"]
    A_V["device/alpine/icb8155 (vendor)\nicb8155.mk, BoardConfigVendor.mk, device_packages.mk,\ndevice-manifest/, fstab_config/, debugpolicy/, odm.prop, init.target.rc"]
    A_S["device/alpine/icbssi (qssi)\nicbssi.mk, system_packages.mk, product-files.mk,\nframework_manifest.xml, system.prop, config.fs"]
    A_C["device/alpine/common (common.mk, device-features/platform.xml)\ndevice/alpine/sepolicy (SEPolicy.mk)\nvendor/alpine/hardware/{interfaces,implements,libhardware}, vendor/alpine/kernel"]
  end
  subgraph L2["Layer 2 — OEM common (device/honda/common)"]
    H_C["common.mk, products/*.mk, overlay/, sepolicy/ (apps, frameworks, hardware, mapping, native, providers, services),\netc/permissions/platform_common.xml"]
  end
  subgraph L3["Layer 3 — OEM program (device/honda/23m)"]
    H3C["common/ (common.mk, products/, overlay/, sepolicy/, images/, etc/, fonts/, devkey/, gas/, non_gas/, emulator/)"]
    H3Q["qssi_common/ (~180 products/*.mk = Honda apps/services)"]
    H3V["vendor_common/ (recovery.mk, CTS mk, HsLog.mk)"]
    H3P["<product>{,_g,_s,_s_g}/ (AndroidProducts.mk, BoardConfig.mk, <product>.mk, products/, overlay/)"]
    H3E["emu_<product>_car/ (x86_64 AVD)"]
  end
  subgraph VH["Honda proprietary code (vendor/honda)"]
    V1["hardware/interfaces/automotive/* — AIDL HALs (com.honda.hardware.automotive.*)"]
    V2["services/* — Java system services (VehicleDaemonService, RadioService ...)"]
    V3["apps/* — ~70 apps (Home, SystemUi, Settings, Fm, HvacControl, CarPlay ...)"]
    V4["frameworks/{AutoCore,hsapi (com.honda.auto),hul,SystemMonitorService}"]
  end
  Q_V --> A_V --> H3P
  Q_S --> A_S --> H3P
  Q_C --> A_C
  A_C --> A_V
  A_C --> A_S
  H_C --> H3P
  H3C --> H3P
  H3Q --> H3P
  H3V --> H3P
  VH --> H3Q
```

### 4.1 Inheritance order inside a product makefile (canonical)

Every hardware product `.mk` in `device/honda/23m/<product>/` follows **exactly** this order (verbatim pattern):

```make
$(call inherit-product, device/alpine/icb8155/icb8155.mk)        # vendor products (or icbssi.mk for _s products)
include device/honda/23m/common/gas/arm64/gas_arm64.mk           # _g products only; non_gas/arm64/non_gas_arm64.mk otherwise
include device/honda/common/common.mk
include device/honda/23m/common/common.mk
include device/honda/23m/vendor_common/vendor_common.mk          # vendor products  (qssi_common/qssi_common.mk for _s products)
-include device/honda/23m/<product>/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES_VENDOR),)                          # RRO_PRODUCT_PACKAGES for _s products
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES_VENDOR)
endif
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/<product>/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := <product>
PRODUCT_ENFORCE_RRO_TARGETS :=
BOARD_SEPOLICY_DIRS += device/honda/common/sepolicy
PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE := 32212238336     # 30 GiB (h_30a: 4563386368)
```

Rules encoded by this order:
1. **Board/SoC first** (`inherit-product`), so later `:=` assignments override.
2. **GAS/non-GAS before common** so `PRODUCT_USE_GAS` is visible to common mks.
3. **Overlays are prepended** → most-specific overlay wins (product > 23m/common > honda/common > alpine).
4. `RRO_PRODUCT_PACKAGES(_VENDOR)` is an accumulator filled by `overlay.mk` files in every layer and flushed into `PRODUCT_PACKAGES` once, at the product level.
5. `PRODUCT_ENFORCE_RRO_TARGETS :=` (empty) keeps classic static overlays (Android-10 style) instead of auto-generated RROs.

---

## 5. Layer 0 — Qualcomm base (`device/qcom`)

### 5.1 Vendor side — `device/qcom/sm6150_au/sm6150_au.mk` (SA6155P) key settings

(`msmnile_au.mk` for SA8155P is structurally identical with `TARGET_BOARD_PLATFORM := msmnile`.)

```make
MSMSTEPPE = sm6150
TARGET_BOARD_PLATFORM := $(MSMSTEPPE)
TARGET_BOOTLOADER_BOARD_NAME := $(MSMSTEPPE)
TARGET_BOARD_TYPE := auto
TARGET_BOARD_SUFFIX := _au
DEVICE_SUPPORTS_64_BIT_APPS_ONLY := true
PRODUCT_OTA_ENFORCE_VINTF_KERNEL_REQUIREMENTS := false
ALLOW_MISSING_DEPENDENCIES := true
ENABLE_AB ?= true
ENABLE_VIRTUAL_AB := true            # + generic_ramdisk.mk, virtual_ab_ota/vabc_features.mk, compression gz
BOARD_AVB_ENABLE := true
TARGET_BOARD_AUTO := true
TARGET_USES_AOSP := true
TARGET_NO_TELEPHONY := true
ENABLE_HYP := false
ENABLE_AIDL_VHAL := true
ENABLE_AIDL_SENSOR := true
TARGET_CONSOLE_ENABLED ?= true
SYSTEMEXT_SEPARATE_PARTITION_ENABLE = true
TARGET_USES_QSSI := true
PRODUCT_ENFORCE_VINTF_MANIFEST := false
BOARD_HAVE_QCOM_FM := false
TARGET_USES_AOSP_FOR_WLAN := true
BOARD_HAS_QCOM_WLAN := true
ENABLE_CAR_POWER_MANAGER := true
SHIPPING_API_LEVEL := 34
PRODUCT_SHIPPING_API_LEVEL := 34
BOARD_SHIPPING_API_LEVEL := $(SHIPPING_API_LEVEL)
$(call inherit-product, $(SRC_TARGET_DIR)/product/userspace_reboot.mk)
$(call inherit-product, $(SRC_TARGET_DIR)/product/updatable_apex.mk)
TARGET_USES_RRO := true
PRODUCT_USE_DYNAMIC_PARTITIONS := true
PRODUCT_PACKAGES += fastbootd android.hardware.fastboot-service.example_recovery
TARGET_HIBERNATION_SECURE_ENABLE := true
RELAX_USES_LIBRARY_CHECK := true
BOARD_AVB_VBMETA_SYSTEM := system
BOARD_AVB_VBMETA_SYSTEM_KEY_PATH := external/avb/test/data/testkey_rsa2048.pem   # TEST KEY — must be replaced for production/GAS
BOARD_AVB_VBMETA_SYSTEM_ALGORITHM := SHA256_RSA2048
BOARD_AVB_*_ADD_HASHTREE_FOOTER_ARGS += --hash_algorithm sha256   # system, system_ext, vendor, system_dlkm, vendor_dlkm
# fstab: $(LOCAL_PATH)/default/sm6150au_fstab_metadata_f2fs/fstab_AB_dynamic_partition_variant.qti -> vendor_ramdisk/first_stage_ramdisk/fstab.default (+ emmc variant)
PRODUCT_BUILD_SYSTEM_IMAGE := false        # system images come from the QSSI tree
PRODUCT_BUILD_SYSTEM_EXT_IMAGE := false
PRODUCT_BUILD_PRODUCT_IMAGE := false
PRODUCT_BUILD_VENDOR_IMAGE := true
PRODUCT_BUILD_VENDOR_BOOT_IMAGE := true
PRODUCT_BUILD_VENDOR_DLKM_IMAGE := true
PRODUCT_BUILD_SYSTEM_DLKM_IMAGE := true
PRODUCT_BUILD_RAMDISK_IMAGE := true
PRODUCT_BUILD_USERDATA_IMAGE := true
```

`device/qcom/sm6150_au/` also contains: `BoardConfig.mk`, `AndroidBoard.mk`, `AndroidProducts.mk`, `fstab.qcom`, `fstab_AB_variant.qti`, `fstab_non_AB_variant.qti`, `recovery_*_variant.fstab`, `vold.fstab`, `manifest.xml`, `media_codecs*.xml`, `media_profiles.xml`, `display_settings.xml`, `input-port-associations.xml`, `gpio-keys.kl`, `synaptics_rmi4_i2c.kl`, `init.target.rc`, `init.qcom.modem_links.sh`, `init.qti.qseecomd.sh`, `hostapd.*`, `wpa_supplicant_*.conf`, `WCNSS_*`, `msm_irqbalance.conf`, `sm6150_au_features.xml`, `early_eth.mk`, `hiber*.sh`, `hsi2s_early_boot.sh`, `usf_*.sh`, `config.fs`, `seccomp/`, `sensors/`, `snd_soc_msm/`, `radio/`, `overlay/`, `media/`, `emmc/`, `default/`, `sm6150au_fstab_metadata_f2fs/`, `bike_bell.wav`, `egl.cfg`.

### 5.2 System side — `device/qcom/qssi_au`

`qssi_au.mk` is the AAOS system product (`PRODUCT_NAME := qssi_au`, inherits `car_generic_system`/`car.mk`, adds QC system-side value-adds). Alpine inherits it in `icbssi.mk`. `device/qcom/qssi_au/BoardConfig.mk` is included by **every Honda `_s` product BoardConfig**.

### 5.3 Build glue from `vendor/qcom/opensource/core-utils`

- `build.sh` (linkfile at tree root): `./build.sh -j8 dist --qssi_only` (QSSI tree) / `./build.sh -j8 dist --target_only` (vendor tree); runs QIIFA/QSSI checks.
- `build/build_image_standalone.py --image super --qssi_build_path <qssi> --target_build_path <vendor> --merged_build_path <vendor> --target_lunch msmnile_au --skip_qiifa [--output_ota]` → merged `super.img` (and OTA).
- `vendor_framework_compatibility_matrix.xml` — appended to `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE`.
- `device/qcom/common/generate_extra_images.mk` (linkfile `vendor/qcom/build/tasks/generate_extra_images.mk`), `device/qcom/vendor-common/MergeConfig.mk`.

---

## 6. Layer 1 — Tier-1 board (`device/alpine`)

### 6.1 `device/alpine/icb8155/` (vendor tree) — file list

`Android.mk, AndroidBoardVendor.mk, AndroidProducts.mk, BoardConfigVendor.mk, debugpolicy/ (apdp.mbn), debugpolicy.mk, device-manifest/ (manifest.xml, framework_manifest.xml), device_packages.mk, fstab_config/ (fstab_config.mk), icb8155.mk, icb8155_launch32.mk, init.bootkpi.rc, init.target.rc, odm.prop, overlay/, packages/ (resource-overlay/OverlayBoardConfig.mk), product-files/ (etc/config.fs), rootdir/, test/`

#### `icb8155.mk` (verbatim, trimmed comments)

```make
PRODUCT_COPY_FILES += device/alpine/common/device-features/platform.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/platform.xml
TARGET_SUPPORTS_OMX_SERVICE := false
TARGET_BOOT_HEADER_VERSION ?= 4
ifndef ODM_VF_API_LEVEL
BOARD_SHIPPING_API_LEVEL ?= 34
endif
ifdef BOARD_SHIPPING_API_LEVEL
SHIPPING_API_LEVEL := $(BOARD_SHIPPING_API_LEVEL)
else
ifndef ODM_VF_API_LEVEL
SHIPPING_API_LEVEL ?= 34
else
SHIPPING_API_LEVEL := $(ODM_VF_API_LEVEL)
endif
endif
DEVICE_SUPPORTS_64_BIT_APPS_ONLY := true
TARGET_WLAN_CHIP := qcn7605
$(call inherit-product, device/qcom/msmnile_au/msmnile_au.mk)
PRODUCT_NAME := icb8155
PRODUCT_MANUFACTURER := ALPSALPINE
TARGET_BASE_PRODUCT := msmnile_au
DEVICE_MANIFEST_FILE += device/alpine/icb8155/device-manifest/manifest.xml
DEVICE_MATRIX_FILE   += device/qcom/common/compatibility_matrix.xml
DEVICE_FRAMEWORK_MANIFEST_FILE += device/alpine/icb8155/device-manifest/framework_manifest.xml
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE += vendor/qcom/opensource/core-utils/vendor_framework_compatibility_matrix.xml
include device/alpine/common/common.mk
-include device/alpine/icb8155/packages/resource-overlay/OverlayBoardConfig.mk
ODM_PREBUILT_GKI_KERNEL ?= 1
ODM_KERNEL_CONFIG_FRAG := alpine/alpine_icb8155.config
$(call inherit-product, $(SRC_TARGET_DIR)/product/virtual_ab_ota/launch_with_vendor_ramdisk.mk)
PRODUCT_COPY_FILES += device/alpine/icb8155/init.bootkpi.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/init.vendor.bootkpi.rc
-include device/alpine/icb8155/device_packages.mk
-include vendor/alpine/kernel/alap-linux/vendor-kernel-module-package.mk
ifeq (, $(wildcard vendor/alpine/hardware/*/displayhub))
PRODUCT_PROPERTY_OVERRIDES += ro.odm.sys.displayhub=0
endif
PRODUCT_VENDOR_PROPERTIES += vendor.wv.oemcrypto.debug.enable_external_display_check=1
PRODUCT_VENDOR_PROPERTIES += graphics.gpu.profiler.support=true
$(call inherit-product, device/alpine/icb8155/debugpolicy.mk)
ODM_QSSI_RELPATH := ../../../apps_qssi/LINUX/android
ifeq ($(TARGET_BUILD_VARIANT),user)
ODM_ENABLE_REPACK_DEBUG_BOOTIMAGE := true
ODM_USERDEBUG_PLAT_SEPOLICY_CIL = $(ODM_QSSI_RELPATH)/$(TARGET_PRODUCT_OUT_ROOT)/qssi_au/debug_ramdisk/userdebug_plat_sepolicy.cil
endif
ifeq (, $(wildcard vendor/alpine/hardware/*/navigation))
PRODUCT_PACKAGES += android.hardware.gnss-service.example
endif
TARGET_ODM_PROP += device/alpine/icb8155/odm.prop
```

#### `BoardConfigVendor.mk` (key content)

```make
ifeq (true,$(call math_gt_or_eq,$(SHIPPING_API_LEVEL),33))
BOARD_SUPER_PARTITION_SIZE := 15460204544
BOARD_QTI_DYNAMIC_PARTITIONS_SIZE := 7713325056
else
BOARD_SUPER_PARTITION_SIZE := 12884901888
BOARD_QTI_DYNAMIC_PARTITIONS_SIZE := 7713325056   # userdebug; 6425673728 for user
endif
BOARD_BOOTCONFIG := androidboot.hardware=qcom androidboot.memcg=1 androidboot.usbcontroller=a600000.dwc3 androidboot.recover_usb=1 androidboot.selinux=permissive
BOARD_BOOTCONFIG += androidboot.load_modules_parallel=true
BOARD_KERNEL_CMDLINE := lpm_levels.sleep_disabled=1 video=vfb:640x400,bpp=32,memsize=3072000 msm_rtb.filter=0x237 service_locator.enable=1 swiotlb=4096 loop.max_part=7 kvm-arm.mode=nvhe hibernate=no noswap_randomize pcie_ports=compat log_buf_len=2M
BOARD_KERNEL_CMDLINE += firmware_class.path=/vendor/firmware_mnt/image,/vendor/firmware
ifeq ($(TARGET_CONSOLE_ENABLED),true)
BOARD_KERNEL_CMDLINE += console=ttyMSM0,115200n8 earlycon=qcom_geni,0xa90000 qcom_geni_serial.con_enabled=1
BOARD_BOOTCONFIG += androidboot.console=ttyMSM0
endif
KERN_CONF_FILE := alpine/alpine-auto-sa8155_defconfig
include device/alpine/sepolicy/SEPolicy.mk
BOARD_USERDATAIMAGE_PARTITION_SIZE := 4563386368          # overridden by PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE
BOARD_METADATAIMAGE_PARTITION_SIZE := 67108864            # API>=34
BOARD_USERDATAIMAGE_FILE_SYSTEM_TYPE := f2fs
BOARD_METADATAIMAGE_FILE_SYSTEM_TYPE := f2fs
ODM_BOARD_FSTAB_GENRULE := gen_fstab_userdata.f2fs_metadata.f2fs
override TARGET_RECOVERY_FSTAB :=
TARGET_RECOVERY_FSTAB_GENRULE := $(ODM_BOARD_FSTAB_GENRULE)
ENABLE_CAMERA_SERVICE := false
BOARD_RAMDISK_USE_LZ4 := true
BOARD_VENDOR_QCOM_GPS_LOC_API_HARDWARE :=
TARGET_FS_CONFIG_GEN += device/alpine/icb8155/product-files/etc/config.fs
BOARD_DO_NOT_STRIP_VENDOR_MODULES := false
BOARD_BOOTIMAGE_PARTITION_SIZE := 0x06200000
KERNEL_PREBUILT_DIR ?= device/qcom/$(TARGET_BOARD_PLATFORM)-kernel
TARGET_ODM_GKI_IMAGE_NAME := boot-6.1
BOARD_PREBUILT_BOOTIMAGE := $(wildcard $(KERNEL_PREBUILT_DIR)/$(TARGET_ODM_GKI_IMAGE_NAME).img)
```

#### `device_packages.mk` — pattern

Alpine **removes** Qualcomm packages it does not ship by listing them in `ODM_OVERRIDES_FAKE_MODULES` / `ODM_OVERRIDES_FAKE_PACKAGES` (modem stack, A2B, GNSS loc daemons, tftp, FastCV, limits, QConfig, TUI, gPTP/AVB, NPU, PlayReady DRM, camx, QtiCarPowerService, `load_dlkm`, capabilityconfigstore, and the whole `can-utils` set: candump cansend bcmserver can-calc-bit-timing canbusload canfdtest cangen cangw canlogserver canplayer cansniffer isotp* log2asc log2long slcan*). Then `PRODUCT_PACKAGES += odm-fake-module odm-fake-package` provide empty stand-ins.

#### `AndroidBoardVendor.mk` — prebuilt installs

Installs `vold.fstab` (from msmnile_au), `init.target.rc` → `vendor/etc/init/hw`, `gpio-keys.kl`, `fstab.qcom` via `fstab_config/fstab_config.mk`, `dumpsCaches` (userdebug), `qcar-gsi.avbpubkey` → recovery `first_stage_ramdisk/avb`; includes `device/qcom/vendor-common/MergeConfig.mk`.

#### `odm.prop`

```
vendor.display.lcd_density=160
ro.vendor.alarm_boot=false
ro.vendor.logd.kmsg.tag=KERN
persist.logd.size=4194304
debug.sf.nobootanimation=0
```

#### `debugpolicy.mk`: `PRODUCT_COPY_FILES += device/alpine/icb8155/debugpolicy/apdp.mbn:$(TARGET_COPY_OUT)/apdp.mbn`

#### `AndroidProducts.mk`: products `icb8155`, `icb8155_launch32`; lunch `icb8155-{userdebug,user}`, `icb8155_launch32-{userdebug,user}`.

### 6.2 `device/alpine/icbssi/` (QSSI tree)

Files: `Android.mk, AndroidProducts.mk, BoardConfigVendor.mk, build/, config/ (bootanimation/bootanimation-832-new.zip), config.fs, early_services.mk, framework_manifest.xml, icbssi.mk, icbssi_launch32.mk, icbssi_launch33.mk, init.bootkpi.rc, packages/, prebuilt_HY11/, product-files/ (etc/init.partition.rc, etc/fstab.honda, etc/config.fs), product-files.mk, system.prop, system_packages.mk`

#### `icbssi.mk` (verbatim)

```make
-include vendor/honda/hardware/interfaces/automotive/sepolicy.mk
$(call inherit-product, device/qcom/qssi_au/qssi_au.mk)
PRODUCT_NAME := icbssi
TARGET_BASE_PRODUCT := qssi_au
TARGET_SYSTEM_PROP := device/alpine/icbssi/system.prop
TARGET_BOARD_ODM_NAME := alpine
PRODUCT_BUILD_PRODUCT_IMAGE := true
$(call inherit-product-if-exists, vendor/alpine/*/*/*/packages/*.mk)
ODM_BOOTANIMATION_FILE := device/alpine/icbssi/config/bootanimation/bootanimation-832-new.zip
ifeq ($(firstword $(subst _, ,$(TARGET_PRODUCT))),icbssi)
ifneq ($(strip $(ODM_BOOTANIMATION_FILE)),)
PRODUCT_COPY_FILES += $(ODM_BOOTANIMATION_FILE):$(TARGET_COPY_OUT_PRODUCT)/media/bootanimation.zip
endif
endif
PRODUCT_COPY_FILES += device/alpine/icbssi/init.bootkpi.rc:$(TARGET_COPY_OUT_SYSTEM_EXT)/etc/init/init.system.bootkpi.rc
$(call inherit-product, device/alpine/icbssi/product-files.mk)
ifeq ($(BOARD_SUPPORTS_RAMDISK_EARLY_INIT), true)
TARGET_FS_CONFIG_GEN := device/qcom/qssi_au/config.fs
else
TARGET_FS_CONFIG_GEN := device/alpine/icbssi/config.fs
endif
ifneq ($(BOARD_SUPPORTS_RAMDISK_EARLY_INIT),)
BOARD_EARLY_SERVICESIMAGE_MAKEFILES := device/alpine/icbssi/early_services.mk
endif
DEVICE_FRAMEWORK_MANIFEST_FILE := device/alpine/icbssi/framework_manifest.xml
ODM_UNSUPPORTED_FS := exfat
-include device/alpine/icbssi/system_packages.mk
ifneq ($(TARGET_BUILD_VARIANT),user)
PRODUCT_SYSTEM_PROPERTIES += persist.dbg.keep_debugfs_mounted=true
endif
PRODUCT_PACKAGES += ScriptExecutor
```

`product-files.mk`: copies `init.partition.rc` → `system_ext/etc/init/`, `fstab.honda` → `system_ext/etc/` (mounts the Honda custom partitions, §11.3).
`system_packages.mk`: fakes out `LiveWallpapersPicker`, `init.qti.display.sh`, `ODLT`, `xtra_t_app`, `QTIDiagServices`, secureui, QC `evs_ais_app` set, exfat tools, `QdcmFF`, QC display color services, `tui_comm`, qcarcam test → `PRODUCT_PACKAGES += odm-fake-module odm-fake-package`.
`BoardConfigVendor.mk`: under `TARGET_BOARD_ODM_NAME==alpine` includes `device/alpine/sepolicy/SEPolicy.mk`, product image ext4 in dynamic partitions (`system system_ext product`), `BOARD_SUPER_PARTITION_SIZE := 12884901888`, `TARGET_FS_CONFIG_GEN += device/alpine/icbssi/product-files/etc/config.fs`, `EXCLUDE_LOCATION_FEATURES := true`.
`system.prop`: legacy RIL props, `DEVICE_PROVISIONED=1`, media props, `bt.max.hfpclient.connections=1`, `persist.fuse_sdcard=true`.
`framework_manifest.xml`: framework-side HAL declarations (QC HIDL entries commented out in A15).

### 6.3 `device/alpine/common/common.mk` (verbatim)

```make
-include vendor/honda/hardware/interfaces/automotive/sepolicy.mk
-include vendor/alpine/*/*/*/alpine_sepolicy.mk
$(call inherit-product-if-exists, vendor/alpine/*/*/*/packages/*.mk)
ifneq ($(TARGET_BASE_PRODUCT),qssi_au)
$(call inherit-product-if-exists, vendor/alpine/hardware/implements/navigation/*/*/packages/*.mk)
PRODUCT_PROPERTY_OVERRIDES += persist.sys.disable_rescue=true vendor.gatekeeper.disable_spu=true
endif
TARGET_BOARD_ODM_NAME := alpine
ifneq ($(TARGET_BASE_PRODUCT),qssi_au)
ifneq (,$(filter userdebug eng, $(TARGET_BUILD_VARIANT)))
TARGET_CONSOLE_ENABLED ?= true
else
TARGET_CONSOLE_ENABLED ?= false
endif
endif
```

Convention: **Tier-1 HAL implementations live in `vendor/alpine/hardware/{interfaces,implements,libhardware}/<domain>/<ver>/<impl>/packages/*.mk`** and are auto-discovered by the triple-wildcard `inherit-product-if-exists`.

---

## 7. Layer 2 — OEM common (`device/honda/common`)

Tree: `common.mk, etc/permissions/platform_common.xml, overlay/, products/ (ExcludePackages.mk, hsapi.mk, LinkViewer.mk, locale.mk, overlay.mk, SystemUi.mk, soong_config_vars.mk, soong_config_vars/vendor_soong_config_vars.mk), sepolicy/ (apps/ frameworks/ hardware/ mapping/ native/ providers/ services/ sepolicy.mk)`

```make
# device/honda/common/common.mk
include device/honda/common/sepolicy/sepolicy.mk
include device/honda/common/products/*.mk
PRODUCT_COPY_FILES += device/honda/common/etc/permissions/platform_common.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/permissions/platform_common.xml
PRODUCT_PACKAGE_OVERLAYS := device/honda/common/overlay $(PRODUCT_PACKAGE_OVERLAYS)
BUILD_HOSTNAME:=Honda
PRODUCT_MODEL:=IVI-SYSTEM
BUILD_USERNAME:=Honda
PRODUCT_CHARACTERISTICS := nosdcard,automotive
```

```make
# device/honda/common/sepolicy/sepolicy.mk
include device/honda/common/sepolicy/*/*/*.mk
-include device/honda/common/sepolicy/mapping/compat.mk
```
→ sepolicy is organised **per component** (`sepolicy/<kind>/<component>/<component>.mk` adding its own `*_SEPOLICY_DIRS`). Emulator HAL sepolicy: `sepolicy/hardware/emulator/{interfaces,implements}/automotive/*.mk`.

```make
# products/hsapi.mk  — Honda system API (framework jar + permission xml)
PRODUCT_PACKAGES += com.honda.auto com.honda.auto.static com.honda.auto.xml
# products/soong_config_vars.mk
$(call inherit-product, device/honda/common/products/soong_config_vars/vendor_soong_config_vars.mk)
```

---

## 8. Layer 3 — OEM program tree (`device/honda/23m`)

### 8.1 Directory map (== `d:\Akshay\23m`)

```
device/honda/23m/
├── common/
│   ├── common.mk                      (§8.2)
│   ├── vendorsetup.sh                 source ./device/honda/23m/common/emulator/etc/config/emulator_setup.sh
│   ├── products/                      assistantsuggestion, carbugreportapp, overlay, platform-frameworks-libs-systemui,
│   │                                  platform-packages-apps-Car-Launcher, platform-packages-apps-launcher3,
│   │                                  platform-packages-apps-packageinstaller, platform-packages-providers-ContactsProvider (.mk)
│   ├── overlay/{frameworks/base, packages/{apps,services}}   static resource overlays
│   ├── sepolicy/{public,private,vendor}                       private: honda_platform_app.te, honda_system_app.te; vendor: update_engine_common.te
│   ├── etc/                           init.createdir.rc, preinstalled-packages-product-honda.xml, com.honda.software.share_pocket.xml
│   ├── fonts/                         HondaGUI-{Regular,Bold,Light}.ttf, fonts_customization.xml
│   ├── devkey/                        .android-certs/ (dev signing keys), contents.xml
│   ├── images/                        carmodel.mk, log.mk, otadata.mk, product_persist.mk, custom_image_dict.txt (§11.3)
│   ├── gas/{common,arm64,x86_64}      GAS switch (§8.4)
│   ├── non_gas/{common,arm64}         non-GAS switch
│   └── emulator/                      common.mk, compatibility_matrix.xml, cuttlefish/, goldfish/, etc/, overlay/, product-files/, products/, sepolicy/
├── qssi_common/                       qssi_common.mk, overlay/, products/*.mk (~180 files, §10)
├── vendor_common/                     vendor_common.mk, products/{CtsConfigOverlay,CtsUtils,HsLog,overlay,recovery}.mk
├── h_30a/ h_30a_g/ h_30a_s/ h_30a_s_g/
├── h_3bh/ h_3bh_g/ h_3bh_s/ h_3bh_s_g/ h_3bh_v/ h_3bh_v_g/
├── pf23_s34/ pf23_s34_g/ pf23_s34_s/ pf23_s34_s_g/      each: AndroidProducts.mk BoardConfig.mk <name>.mk overlay/ products/ sdclang.json
├── emu_h_30a_car/ emu_h_30a_g_car/ emu_h_3bh_s_car/ emu_h_3bh_s_g_car/
├── emu_pf23_s34_car/ emu_pf23_s34_g_car/ emu_pf23_s34_s_car/ emu_pf23_s34_s_g_car/
└── emu_honda_g_car/ emu_cf_honda_g_car/ emu_pub_honda_g_car/
```

### 8.2 `common/common.mk` (verbatim)

```make
-include device/honda/23m/common/products/*.mk
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/common/overlay $(PRODUCT_PACKAGE_OVERLAYS)
SYSTEM_EXT_PUBLIC_SEPOLICY_DIRS += device/honda/23m/common/sepolicy/public
SYSTEM_EXT_PRIVATE_SEPOLICY_DIRS += device/honda/23m/common/sepolicy/private
BOARD_SEPOLICY_DIRS += device/honda/23m/common/sepolicy/vendor
PRODUCT_SYSTEM_DEFAULT_PROPERTIES += ro.car.recovery.restart_runtime.enabled = false
PRODUCT_BRAND := Honda
PRODUCT_MODEL := IVI-SYSTEM
```

### 8.3 `qssi_common/qssi_common.mk` and `vendor_common/vendor_common.mk` (verbatim)

```make
# qssi_common.mk
-include device/honda/23m/qssi_common/products/*.mk
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/qssi_common/overlay $(PRODUCT_PACKAGE_OVERLAYS)
# vendor_common.mk
-include device/honda/23m/vendor_common/products/*.mk
```

### 8.4 GAS / non-GAS switch

```make
# common/gas/arm64/gas_arm64.mk
include device/honda/23m/common/gas/common/gas_common.mk
include device/honda/23m/common/gas/arm64/products/*.mk          # carboard.mk, gas.mk, overlay.mk
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/common/gas/arm64/overlay $(PRODUCT_PACKAGE_OVERLAYS)

# common/gas/common/gas_common.mk
include device/honda/23m/common/gas/common/products/*.mk         # carma, caruiliboverlay, googleassistant, googletts, ndo, overlay, PlayAutoInstallStub, properties, templateshost
PRODUCT_COPY_FILES += device/honda/23m/common/gas/common/etc/permissions/platform_gas.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/permissions/platform_gas.xml
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/common/gas/common/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_USE_GAS := true

# common/gas/arm64/products/gas.mk  — THE GAS DROP
$(call inherit-product-if-exists, vendor/google/arm64/products/gms.mk)
# common/gas/arm64/products/carboard.mk
PRODUCT_PRODUCT_PROPERTIES += ro.com.google.ime.height_ratio=1.38
# common/gas/common/products/properties.mk
PRODUCT_PRODUCT_PROPERTIES += persist.gsa.loopback_channel_count=4
# common/gas/common/products/googleassistant.mk — copies Assistant language packs
LP_SRC_DIR := vendor/google/common/Assistant/
LP_DST_DIR := $(TARGET_COPY_OUT_PRODUCT)/usr/srec/
LP_FILES := $(shell find $(LP_SRC_DIR) -type f)
$(foreach LP_FILE,$(LP_FILES),$(eval PRODUCT_COPY_FILES+=$(LP_FILE):$(subst $(LP_SRC_DIR),$(LP_DST_DIR),$(LP_FILE))))
# common/gas/common/products/overlay.mk
ifeq ($(filter CarServiceOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += CarServiceOverlay
endif

# common/non_gas/arm64/non_gas_arm64.mk
include device/honda/23m/common/non_gas/common/non_gas_common.mk
include device/honda/23m/common/non_gas/arm64/products/*.mk
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/common/non_gas/arm64/overlay $(PRODUCT_PACKAGE_OVERLAYS)
```

`common/gas/x86_64/gas_x86_64.mk` is the emulator equivalent (same shape, `vendor/google/x86_64/...`).

### 8.5 Product directories (verbatim)

`pf23_s34/pf23_s34.mk` (vendor, non-GAS), `pf23_s34_g/pf23_s34_g.mk` (vendor, GAS), `pf23_s34_s_g/pf23_s34_s_g.mk` (QSSI, GAS), `h_30a/h_30a.mk` — see Appendix A.1–A.4. Differences only: base (`icb8155.mk` vs `icbssi.mk` vs `icb8155_launch32.mk`), gas/non_gas include, `vendor_common` vs `qssi_common`, `RRO_PRODUCT_PACKAGES_VENDOR` vs `RRO_PRODUCT_PACKAGES`, `_s_g` additionally adds `BOARD_SEPOLICY_DIRS += device/honda/23m/common/emulator/sepolicy/board`, userdata size.

```make
# pf23_s34_s_g/BoardConfig.mk  (QSSI product)
-include device/qcom/qssi_au/BoardConfig.mk
TARGET_FS_CONFIG_GEN += vendor/honda/apps/Camera/etc/config.fs
# pf23_s34/BoardConfig.mk (vendor product) — identical content in this snapshot (board config comes from Alpine via inherit chain)
-include device/qcom/qssi_au/BoardConfig.mk
TARGET_FS_CONFIG_GEN += vendor/honda/apps/Camera/etc/config.fs
# <product>/AndroidProducts.mk
PRODUCT_MAKEFILES := $(LOCAL_DIR)/<product>.mk
COMMON_LUNCH_CHOICES := <product>-userdebug <product>-user
# pf23_s34_s_g/products/ExcludePackages.mk
PRODUCT_PACKAGES += ExcludePackages
# pf23_s34_s_g/products/overlay.mk
ifeq ($(filter CarServiceOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += CarServiceOverlay
endif
```

`sdclang.json` = Snapdragon LLVM toolchain selection file (per product).

---

## 9. Product variant matrix

| Lunch target | Tree | Base chain | GAS | Notes |
|---|---|---|---|---|
| `pf23_s34` | vendor | icb8155 → msmnile_au | no | non_gas/arm64 |
| `pf23_s34_g` | vendor | icb8155 → msmnile_au | yes | **production vendor combo** |
| `pf23_s34_s` | qssi | icbssi → qssi_au | no | |
| `pf23_s34_s_g` | qssi | icbssi → qssi_au | yes | **production QSSI combo** |
| `h_30a`, `h_30a_g` | vendor | `icb8155_launch32` (32-bit launch variant) | no/yes | userdata 4563386368 |
| `h_30a_s`, `h_30a_s_g` | qssi | `icbssi_launch32` | no/yes | |
| `h_3bh*`, `h_3bh_v*` | as above | | | `_v` = variant trim |
| `emu_<p>_car`, `emu_<p>_g_car`, `emu_<p>_s_car`, `emu_<p>_s_g_car` | qssi (emulator group) | `device/generic/car/sdk_car_x86_64.mk` | per suffix | AVD images |
| `emu_honda_g_car`, `emu_cf_honda_g_car` (cuttlefish), `emu_pub_honda_g_car` | qssi | goldfish / cuttlefish | yes | |

Suffix grammar: `<program>_<model>` + `_v` (trim) + `_s` (system/QSSI side) + `_g` (GAS). `emu_` prefix + `_car` suffix for AVD.

Output dirs: QSSI `out/target/product/qssi_au`, vendor `out/target/product/msmnile_au` (8155) or `sm6150_au` (6155) — **the OUT dir is the Qualcomm base product name, not the lunch name**, because `TARGET_BASE_PRODUCT`/`TARGET_PRODUCT_OUT_ROOT` are driven by Alpine's base product.

---

## 10. Package catalog (`qssi_common/products`)

Each file is 1–10 lines: `PRODUCT_PACKAGES += <Module>` (and optionally `PRODUCT_COPY_FILES`). Full list of files (180):

`AdditionalOptions, alexa-auto-sdk, Alexa, Am, AmbientLight, AmTraffic, Analytics, AnalyticsOss, AndroidAuto, ApplicationAlter, AudioSourceCommon, AutoCore, AutomotiveSettings, bootanimation (+8 zips), BtAudio, BtSettings, BtSettingsService, BugreportApp, CabinTalk, Camera, CameraSettings, CarBugReportAppOverlay, CarCalendarApp.mk.ignore, carplay, CarPlayWakeUpWordService, caruiliboverlay, Clock, CompanionDevice.mk.ignore, CompanionDeviceProvider.mk.ignore, Compass, ConnectionDeviceProvider, ConnectionsSettings, CreareDir, curl, CustomImage, Dab, DefaultKeyboardStabilizer, DeveloperDebug, DeveloperToolApp, DiagService, digitalom, DisplaySettings, DisplaySettingsLib, display_config, Dtv, DtvService, ecotrip, Etc, external-cts, FavoritesProvider, fcpdaemon, fcptooldaemon, Fm, frameworkresoverlay, GalaxyWallpaper, Home, hondalinkapp, hondalinkservice, HondaSettings, HondaSetupWizard, HondaThemeApp, HondaUiLibrary, HsLog, HulService, hvaccontrol, IapService, IdsSettings, ImeSoftkeyboard, InitialLocaleSetup, InitialSetup, InProcessNetworkStack.mk.ignore, internavi, IPodService, LanguageSettings, LanguageSettingsLib, Let, LetService, libphonenumber, libvsomeip, license-for-curl-2023, license-for-guava, LinkManagerService, LocationService, logr, LogRService, MapsSettings, MassageSeat, MavenOss, MediaCard, MeterCooperation, miscimage (+misc_write_magic_code.img), moshi, netconfig, nghttp2, okio, openssl, opus, overlay, PermissionController, PersonalSettings, Phone, platform-frameworks-base, platform-frameworks-libs-systemui, platform-frameworks-native, platform-packages-apps-Car-Dialer, platform-packages-apps-Car-libs, platform-packages-apps-Car-Notification, platform-packages-apps-Car-Settings, platform-packages-apps-Car-SystemUpdater, platform-packages-services-Car, powerflow, PreinstalledPackage, PrivacySettings, ProductOss, protobuf, RadioInterruption, RadioService, remotetunerextention, ro.control_privapp_permission, ScreenshotService, sdl-java-suite, sfd, share_pocket, SimpleStateMachine, SmartPhoneCooperation, SmartPhoneProvider, SoundSettings, SoundVolume, sqlite, StateMachineFw, SystemBoot, SystemDaemonService, SystemError, SystemMonitorService, SystemSettings, SystemUi, SystemUpdate, SystemUpdateService, system_fonts, TelematicsControl, TelematicsControlService, ThreadPool, TsuNetworkDaemonService, tuner, Unbundled, UsbAudioVideo, VehicleDaemonService, VehicleSettings, venderextention, VmsMediatorService, VoiceSettings, WakeUpWordDiag, WhitelistProvider, WifiHotspot, WifiSettings, WifiSettingsService, wirelesscharger`

Representative contents:

```make
# Home.mk                                   # VehicleDaemonService.mk
PRODUCT_PACKAGES += \                       PRODUCT_PACKAGES += VehicleDaemonService hvacfeedback_aar
    HondaHome \
    com.android.launcher3.favoriteshortcut \  # RadioService.mk
    com.android.launcher3.favoriteshortcut.xml \ PRODUCT_PACKAGES += RadioService radio-service libtuner-jni
    com.android.launcher3.homeinfo \
    com.android.launcher3.homeinfo.xml        # carplay.mk
                                            PRODUCT_PACKAGES += CarPlay
# platform-packages-services-Car.mk         # VehicleSettings.mk
PRODUCT_PACKAGES += platform-packages-services-Car   PRODUCT_PACKAGES += VehicleSettings
# PreinstalledPackage.mk
PRODUCT_COPY_FILES += device/honda/23m/common/etc/preinstalled-packages-product-honda.xml:$(TARGET_COPY_OUT_SYSTEM_EXT)/etc/sysconfig/preinstalled-packages-product-honda.xml
# bootanimation.mk
PRODUCT_COPY_FILES += device/honda/23m/qssi_common/products/bootanimation.zip:$(TARGET_COPY_OUT_PRODUCT)/media/bootanimation.zip   # + bootanimation{0,1,3,4,5,99,100}.zip
# miscimage.mk  (misc partition pre-seeded to stop zygote)
PRODUCT_COPY_FILES += device/honda/23m/qssi_common/products/misc_write_magic_code.img:misc.img
# display_config.mk  (GAS CaRMA display-compat)
PRODUCT_PACKAGES += AutomotiveAppCompatOverrides display_compat_config
PRODUCT_COPY_FILES += vendor/google/common/CaRMA/app-overrides/display_settings.xml:$(TARGET_COPY_OUT_SYSTEM)/etc/display_settings.xml \
    frameworks/native/data/etc/android.hardware.screen.landscape.xml:$(TARGET_COPY_OUT_SYSTEM)/etc/permissions/android.hardware.screen.landscape.xml \
    frameworks/native/data/etc/android.hardware.screen.portrait.xml:$(TARGET_COPY_OUT_SYSTEM)/etc/permissions/android.hardware.screen.portrait.xml \
    vendor/google/common/CaRMA/displaycompat/android.software.car.display_compatibility.xml:$(TARGET_COPY_OUT_SYSTEM)/etc/permissions/android.software.car.display_compatibility.xml
PRODUCT_SOONG_NAMESPACES += vendor/google/common/CaRMA/app-overrides
PRODUCT_PRODUCT_PROPERTIES += ro.boot.car.displaycompat.install_source_check=true
```

Functional grouping (for a trimmed low-cost product, keep only ★):
- ★ Core UI: Home, SystemUi, HondaSettings, HondaSetupWizard/InitialSetup, HondaThemeApp, HondaUiLibrary, frameworkresoverlay, caruiliboverlay, system_fonts, bootanimation
- ★ Vehicle: VehicleDaemonService, VehicleSettings, hvaccontrol, MeterCooperation, SystemDaemonService, SystemBoot, SystemError, HulService, AutoCore, hsapi (honda/common)
- ★ Media/Radio: Fm, Am, Dab, SiriusXm, tuner, RadioService, RadioInterruption, UsbAudioVideo, MediaCard, AudioSourceCommon, SoundSettings, SoundVolume
- ★ Phone/BT: Phone, BtAudio, BtSettings, BtSettingsService, ConnectionsSettings, libphonenumber, SmartPhoneCooperation, SmartPhoneProvider
- ★ Projection: AndroidAuto, carplay, CarPlayWakeUpWordService, IapService, IPodService, LinkManagerService
- ★ Camera: Camera, CameraSettings
- ★ Connectivity: WifiSettings, WifiHotspot, WifiSettingsService, netconfig, TsuNetworkDaemonService
- ★ OTA/Diag: SystemUpdate, SystemUpdateService, DiagService, logr, LogRService, HsLog, ScreenshotService, CustomImage, miscimage
- Telematics/Cloud: HondaLink, hondalinkservice, TelematicsControl(+Service), Internavi, Alexa, alexa-auto-sdk, Let/LetService, sdl-java-suite, VmsMediatorService, EVLinkage (powerflow, ecotrip)
- Comfort: AmbientLight, MassageSeat, CabinTalk, Clock, Compass, GalaxyWallpaper, DigitalOwnersManual, Dtv/DtvService, sfd, Analytics
- OSS libs: curl, nghttp2, okio, openssl, opus, protobuf, sqlite, moshi, ThreadPool, libvsomeip, MavenOss, ProductOss, license-*

---

## 11. Mechanisms: overlays/RRO, sepolicy, custom images, properties

### 11.1 Static overlays + RRO accumulator

- Static: each layer prepends `<layer>/overlay` to `PRODUCT_PACKAGE_OVERLAYS`; folder mirrors AOSP paths (`overlay/frameworks/base/core/res/res/values/config.xml`, `overlay/packages/apps/...`, `overlay/packages/services/Car/service/res/values/config.xml`).
- RRO: every layer's `products/overlay.mk` does

```make
ifeq ($(filter <OverlayName>, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += <OverlayName>
endif
```

Names seen: `FrameworkResCommonOverlay, CarMediaCommonCarMediaAppOverlay, CarMediaCommonSystemUiOverlay, CarMediaCommonLauncher3Overlay, CarServiceOverlay, TelecommOverlay, ServiceConnectivityResourcesOverlay` (23m/common), `ServiceWifiResourcesOverlay, CarDocumentsUIRRO, CarIntentResolverRRO, LargeScreenConfigOverlay` (qssi_common). The RRO APK sources live in `vendor/honda/apps/ResourceOverlay`, `FrameworkResOverlay`, `CarUiLibOverlay`, `TemplatesHostOverlay`. The product `.mk` flushes `RRO_PRODUCT_PACKAGES` (QSSI) or `RRO_PRODUCT_PACKAGES_VENDOR` (vendor) into `PRODUCT_PACKAGES`.

### 11.2 SEPolicy

| Variable | Set by |
|---|---|
| `SYSTEM_EXT_PUBLIC/PRIVATE_SEPOLICY_DIRS` | `23m/common/common.mk`, emulator common |
| `BOARD_SEPOLICY_DIRS` | `23m/common/common.mk` (vendor dir), every product (`device/honda/common/sepolicy`), `_s_g` adds `emulator/sepolicy/board` |
| `BOARD_VENDOR_SEPOLICY_DIRS` | `vendor/honda/hardware/interfaces/automotive/sepolicy.mk` (`VENDOR_PUBLIC/PRIVATE_SEPOLICY_DIRS += vendor/honda/hardware/interfaces/automotive/*/sepolicy/{public,private}`) |
| Tier-1/QC | `device/alpine/sepolicy/SEPolicy.mk`, `device/qcom/sepolicy`, `device/qcom/sepolicy_vndr` |

Honda app domains: `honda_platform_app`, `honda_system_app` (`.te` under `23m/common/sepolicy/private`), granting media/storage/service_manager access (see Appendix A.8).

### 11.3 Custom partitions (`PRODUCT_CUSTOM_IMAGE_MAKEFILES`)

```make
# qssi_common/products/CustomImage.mk
PRODUCT_CUSTOM_IMAGE_MAKEFILES := \
  device/honda/23m/common/images/product_persist.mk \
  device/honda/23m/common/images/log.mk \
  device/honda/23m/common/images/carmodel.mk \
  device/honda/23m/common/images/otadata.mk
```

| Image | Mount point | Size | FS | Content |
|---|---|---|---|---|
| `product_persist.img` | `/mnt/product/persist` | 1 GiB | ext4, selinux, no verity | vehicle 3D model assets (`*.kzb`) |
| `log.img` | `/mnt/product/log` | 400 MiB | ext4 | logs |
| `carmodel.img` | `/mnt/product/carmodel` | 512 MiB (671088640 in A14) | ext4 | per-model `3d_model.kzb`, `sc_vs_3d.kzb` |
| `otadata.img` | OTA staging | 5 GiB | ext4 | |

Each `.mk` sets `CUSTOM_IMAGE_MOUNT_POINT, CUSTOM_IMAGE_PARTITION_SIZE, CUSTOM_IMAGE_FILE_SYSTEM_TYPE := ext4, CUSTOM_IMAGE_SELINUX := true, CUSTOM_IMAGE_SUPPORT_VERITY := false, CUSTOM_IMAGE_DICT_FILE := .../custom_image_dict.txt (extfs_sparse_flag=-s), CUSTOM_IMAGE_COPY_FILES += src:dst`. Built with `make custom_images` in the QSSI tree; mounted via `device/alpine/icbssi/product-files/etc/fstab.honda` + `init.partition.rc`. Added to OTA via `AB_OTA_PARTITIONS` (`carmodel`).

### 11.4 Properties & misc

- `PRODUCT_SYSTEM_DEFAULT_PROPERTIES += ro.car.recovery.restart_runtime.enabled = false`
- emulator: `ro.setupwizard.mode=DISABLED`, `ro.hie.variant_code.config=30AAA`, `service.adb.listen_addrs=vsock:5555`, many `persist.log.tag.*=INFO`
- `PRODUCT_CHARACTERISTICS := nosdcard,automotive`; `PRODUCT_BRAND := Honda`, `PRODUCT_MODEL := IVI-SYSTEM`, `PRODUCT_MANUFACTURER := ALPSALPINE` (hardware) / `Honda` (emulator)
- Fonts: `system_fonts.mk` + `fonts_customization.xml` install HondaGUI.
- Dev keys: `common/devkey/.android-certs` (`PRODUCT_DEFAULT_DEV_CERTIFICATE` style).
- `vendor_common/products/recovery.mk`: `PRODUCT_PACKAGES += librecovery_ui_extdevice`, `TARGET_RECOVERY_UI_LIB := librecovery_ui_extdevice` (from `vendor/honda/native/recovery`).
- `vendor_common/products/{CtsConfigOverlay,CtsUtils}.mk`: CTS helper config for certification runs.

---

## 12. Emulator (x86_64 AVD) products

`common/emulator/common.mk` (full text in Appendix A.9) inherits `device/generic/car/sdk_car_x86_64.mk`, re-includes honda/common + 23m/common, `emulator/products/*.mk` (`common.mk` → `vendor/honda/hardware/emulator/implements/*/*/packages/*.mk` = emulated Honda HALs; `ExcludeEmulatorPackages.mk`, `HieFcpService.mk`, `rearwidecamera.mk`), both `qssi_common` and `vendor_common` (single-tree build), `emu_partition.mk`, emulator sepolicy (goldfish/cuttlefish selectable by `EMULATOR_VIRTUAL_DEVICE`), `EMULATOR_VENDOR_HAL_AIDL := true`, `IS_EMULATOR := true`, flattened APEX for CTS, `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE += common/emulator/compatibility_matrix.xml`.

`emu_pf23_s34_g_car/`: `AndroidProducts.mk, BoardConfig.mk (base device/generic/car/generic_car_x86_64/BoardConfig.mk; super 12884901888, dynamic 7713325056; BOARD_VNDK_VERSION:=current; BUILD_BROKEN_* relaxations), emu_pf23_s34_g_car.mk (Appendix A.5), boot.prop, devices.xml (AVD device profile), honda-ivi-sys-img2-1.xml (SDK repo xml), source.properties, avd_zip_img.sh (packs out/emu_img/Honda-emu_pf23_s34_g_car-<id>-<build>-userdebug-test-keys.zip), pack_emu_img.sh, skins/_no_skin/layout, products/, README.md (Japanese: lunch emu_pf23_s34_g_car-userdebug; make -j8; emulator)`.

---

## 13. Honda proprietary stack (`vendor/honda`)

### 13.1 AIDL HAL interfaces — `vendor/honda/hardware/interfaces/automotive/`

Domains: `antitheft appleic audio battery bluetooth cansetting common deadreck displaycontrol displayhub dsrcvics dtv etc ev extecu gnssnmea iap imagecontrol keymanager lanewatchcamera let logstorage meter multiviewcamera rearwidecamera securestorage sensor sfd system systemupdate tuner usb variantcoding vehicle vms` + `Android.bp`, `current.txt`, `sepolicy.mk`, `README.md`.

Each domain = `aidl/Android.bp` + `aidl/com/honda/hardware/automotive/<domain>/*.aidl` + `aidl/aidl_api/` (frozen) + `sepolicy/{public,private}`:

```
aidl_interface {
    name: "com.honda.hardware.automotive.vehicle",
    vendor_available: true,
    srcs: ["com/honda/hardware/automotive/vehicle/*.aidl"],
    stability: "vintf",
    backend: { cpp: { enabled: true }, java: { sdk_version: "module_current" }, ndk: { enabled: true } },
    versions_with_info: [ { version: "1", imports: [] } ],
}
```

Service naming convention (from log tags): `com.honda.hardware.automotive.<domain>-V1-<impl>_service` (e.g. `-emu_service` for the emulator implementations in `vendor/honda/hardware/emulator/implements/automotive`). Real implementations are Alpine's in `vendor/alpine/hardware/implements/<domain>/...` (private), discovered by `inherit-product-if-exists vendor/alpine/*/*/*/packages/*.mk`.

### 13.2 System services — `vendor/honda/services/*`

Android-Studio-style Gradle projects (`app/`, `build.gradle`, `gradlew`, `etc/`, `key/`) with an `Android.bp`/`Android.mk` for platform builds; privileged system apps (`honda_system_app` domain) that bridge Honda HALs ↔ Car framework (e.g. `VehicleDaemonService` ↔ VHAL/CAN, `RadioService` + `radio-service` native + `libtuner-jni` ↔ tuner HAL, `BtSettingsService`, `IapService`/`CarPlayService` for iAP2/CarPlay, `SystemUpdateService` for OTA).

### 13.3 Apps — `vendor/honda/apps/*`

`Home` is a Launcher3 fork (`Android.bp`, `AndroidManifest*.xml`, `quickstep/`, `iconloaderlib/`, `favoriteshortcut/`, `homeinfo/`, `src_build_config/`, `proguard/`, lint baselines); `SystemUi`, `Settings`, `Phone` (Car-Dialer based), etc. follow the same pattern. Module names in `PRODUCT_PACKAGES` are the `android_app { name: ... }` names (e.g. `HondaHome`, `HondaSettings`).

### 13.4 Frameworks — `vendor/honda/frameworks/*`

`hsapi` (Honda System API: `com.honda.auto` boot jar + `.xml` permission file + `.static` lib), `AutoCore`, `hul` (`HulService`), `SystemMonitorService`, `libs/{SimpleStateMachine,StateMachineFw,WirelessCharger}`.

---

## 14. Kernel & device tree

- Location: `apps_vendor/LINUX/android/kernel_platform/` (`msm-kernel/`, `common/`, `build/` (Kleaf), `qcom/proprietary/`, `prebuilts/`, `external/`, `tools/`, `build.config`, `build_with_bazel.py`, `WORKSPACE`).
- GKI 2.0: prebuilt generic `boot-6.1.img` from `device/qcom/<platform>-kernel` (`KERNEL_PREBUILT_DIR`), vendor modules built from `msm-kernel` with `ODM_KERNEL_CONFIG_FRAG := alpine/alpine_icb8155.config`, defconfig `alpine/alpine-auto-sa8155_defconfig`, module packaging by `vendor/alpine/kernel/alap-linux/vendor-kernel-module-package.mk`; `vendor_dlkm`/`system_dlkm` images.
- DTS layout: `msm-kernel/arch/arm64/boot/dts/vendor/qcom/` (Qualcomm SoC + ADP reference boards: `sa8155p.dtsi`, `sa8155-adp-common.dtsi`, `sa8155p-adp-star-overlay.dts`, `sa6155p.dtsi`, `sa6155-adp-common.dtsi`, `sa6155p-adp-star-overlay.dts`, `sm6150-{pinctrl,qupv3,usb,regulator,thermal,...}.dtsi`, subdirs `display/ audio/ camera/ bt/ wlan/ graphics/ video/ platform/`) and **`msm-kernel/arch/arm64/boot/dts/alpine/`** (board DT):

```
alpine/
├── Makefile, BUILD.bazel, platform_map.bzl
├── sa8155p-alpine.dts  → sa8155p-alpine.dtsi  (includes sa8155p-v2.dtsi, sa8155-adp-common.dtsi, sa8155p-qcom-external-module.dtsi,
│                                                 -pinctrl, -regulator, sa8155p-icb-wk-1-debug-board.dtsi)
├── sa8155p-alpine-{audio,boot-control,bt,camera-sensor,cnss,display,pinctrl,regulator}.dtsi
├── sa8155p-icb-type{Q,R,R1,S,S1,T,T1,T2,U,U1,U2,V,W2,W3}-<rev>-overlay.dts   (one DTBO per ICB board type/revision)
├── sa8155p-icb-wk-{2-0,25-0}-overlay.dtsi, sa8155p-icb-wk-1-debug-board.dtsi
└── alpine-icb-debug-board-common.dtsi
```

Pattern to copy for a new board: `<soc>-<brand>.dts` + split `.dtsi` per subsystem + per-board-revision `*-overlay.dts` (DTBO), registered in `Makefile`/`BUILD.bazel`/`platform_map.bzl` with `qcom,msm-id`/`qcom,board-id` (ADP-STAR 6155P: `qcom,msm-id = <377 0x0>, <380 0>; qcom,board-id = <0x010019 0>`).

What the Alpine DT wires (= the ICB peripheral set): power MCU via SPI (`alap,ucom_rpc` on SE0 SPI, IRQ gpio157, startup gpio3), MCP25625 CAN on SE7 SPI (IRQ gpio153, reset gpio113, 20 MHz), GNSS UART (SE4), beacon UART (SE10), sensor-MCU UART (SE18), DTV UART (SE13), debug UART (SE12), BT 4-wire UART (SE17, `bt-reset-gpio` 47), DSI0 → GVIF serializer bridge (I²C SE8 @0x2c, reset gpio90, int gpio41; panels 1920×720 12″ and 1280×720 9″; DSI1/DP disabled), ADV7282 CVBS decoder on CCI0 (reset gpio21, pwrdn gpio15, MCLK 24 MHz) for rear camera, EMAC RGMII → BCM89830 100BASE-T1 PHY (reset gpio79, irq gpio124, MAC from `odm_info` nvmem), USB0 HS device/none mode, USB1 HS debug via IO-expander, `critical_pm` (critical gpio155, low-voltage gpio160) for power-loss handling, `gpio_keys` HOME gpio56 / knock gpio156, audio PRI AUXPCM/TDM + QUIN MI2S + SPI "codec slave" DSP links (SE2/SE15), UFS tuning, `odminfo` nvmem region @0x98717000 (MACs, CID), `hslogbuf` shared-mem UIO @0x9bc00000, `vbmeta parts = vbmeta,boot,system,vendor,dtbo,product`. Modem/SLPI/SPU/NPU nodes deleted.

---

## 15. Build, image, flash and OTA flow

### 15.1 Host prerequisites
Ubuntu 22.04, standard AOSP deps, Python 3 **and** Python 2.7 + `virtualenv` (meta build is py2), optional Qualcomm **PCAT** tool (flat UFS build), `repo`, ≥ 1 TB disk (two full trees + out).

### 15.2 `A15_full_build_v6.sh` — exact sequence (8155 production)

```bash
build_env=/home/kpit/AOSP15/snapdragon-auto-gen3-la
qssi_lunch_combo=pf23_s34_s_g-userdebug
vendor_lunch_combo=pf23_s34_g-userdebug
cores=-j8
build_id=$(grep BUILD_ID= $build_env/apps_qssi/LINUX/android/build/core/build_id.mk | cut -d= -f2)

# 1. (optional) repo sync
cd /home/kpit/AOSP15 && repo sync -j8 | tee repoSync.log

# 2. QSSI
cd $build_env/apps_qssi/LINUX/android
export BUILD_NUMBER=$build_id
. build/envsetup.sh && lunch pf23_s34_s_g-userdebug
./build.sh -j8 dist --qssi_only
make custom_images                                   # product_persist/log/carmodel/otadata

# 3. VENDOR
cd $build_env/apps_vendor/LINUX/android
. build/envsetup.sh && lunch pf23_s34_g-userdebug
./build.sh -j8 dist --target_only

# 4. SUPER + META
cp $QSSI_OUT/{carmodel,otadata,product_persist,log,misc}.img $VENDOR_OUT/     # QSSI_OUT=apps_qssi/.../out/target/product/qssi_au, VENDOR_OUT=apps_vendor/.../out/target/product/msmnile_au
python vendor/qcom/opensource/core-utils/build/build_image_standalone.py --image super \
   --qssi_build_path $build_env/apps_qssi/LINUX/android --target_build_path $build_env/apps_vendor/LINUX/android \
   --merged_build_path $build_env/apps_vendor/LINUX/android --target_lunch msmnile_au --skip_qiifa
virtualenv -p /usr/bin/python2.7 meta_build_env && source meta_build_env/bin/activate
cd $build_env/common/build && python build.py --flavors=8155 && deactivate

# 5. FLAT UFS (PCAT)
cd $build_env && PCAT -FLATTEN -BUILD $build_env/contents.xml -MEMORYTYPE UFS -FLAVOR 8155 -OUT $build_env/Builds/KPIT_UFS_<id>_<ddmmyy>_<hhmm>_<Omega|NonOmega>_<Userdebug|User>/

# 6. OTA (A/B)  — copies non-HLOS images into device/qcom/msmnile_au/radio/ with .img names then:
export AB_OTA_PARTITIONS="abl aop dsp bluetooth boot cmnlib cmnlib64 devcfg dtbo hyp init_boot keymaster modem qupfw system system_dlkm system_ext tz uefisecapp vbmeta vendor xbl xbl_config product vbmeta_system vendor_boot vendor_dlkm carmodel"
bash build.sh -j16 dist --target_only
python vendor/qcom/opensource/core-utils/build/build_image_standalone.py --image super --qssi_build_path ../../../apps_qssi/LINUX/android/ --target_build_path ./ --merged_build_path ./ --target_lunch msmnile_au --skip_qiifa --output_ota
# → out/dist/*.zip
```

Firmware → OTA name mapping (radio dir): `abl.elf→abl.img, aop.mbn→aop.img, cmnlib*.mbn→cmnlib*.img, devcfg_auto.mbn→devcfg.img, hyp.mbn→hyp.img, tz.mbn→tz.img, xbl*.elf→xbl*.img, NON-HLOS.bin→modem.img, BTFM.bin→bluetooth.img, dspso.bin→dsp.img, keymint.mbn→keymaster.img, qupv3fw.elf→qupfw.img, uefi_sec.mbn→uefisecapp.img`.

Build type naming: lunch contains `_g-` → "Omega" (GAS) else "NonOmega"; `-userdebug` → "Userdebug" else "User".

### 15.3 For SA6155P
Same flow with `--flavors=6155`, `-FLAVOR 6155`, `--target_lunch sm6150_au`, vendor out `out/target/product/sm6150_au`, firmware from `boot_6155/ tz_6155/ aop_6155/ adsp_6155/ cdsp_6155/ video_6155/`, BT `btfm_rome*` (QCA6574AU) or `btfm_hst` (QCA6696), kernel defconfig/DT for 6155 (`sa6155p-*.dts`).

### 15.4 Emulator
`cd apps_qssi/LINUX/android; . build/envsetup.sh; lunch emu_pf23_s34_g_car-userdebug; make -j8; emulator` ; archive: `source device/honda/23m/emu_pf23_s34_g_car/avd_zip_img.sh -j 8` → `out/emu_img/`.

---

## 16. Recreating the codebase on another system

### 16.1 Option A — you have Gerrit access (exact clone)

```bash
mkdir -p ~/AOSP15 && cd ~/AOSP15
repo init -u https://gerrit-replica.honda-ivi.com/manifest -b 15-8155-s34-dev -m default.xml   # manifest repo name as used on the host
repo sync -j8
# submanifests create: snapdragon-auto-gen3-la/apps_qssi15/LINUX/android, snapdragon-auto-gen3-la/apps_vendor/LINUX/android, unbundled/
ln -s apps_qssi15 snapdragon-auto-gen3-la/apps_qssi      # build script expects apps_qssi
cp A15_full_build_v6.sh ~/AOSP15/ && edit build_env/qssi_lunch_combo/vendor_lunch_combo
```
Then follow §15.2.

### 16.2 Option B — no Gerrit access (rebuild an equivalent tree)

| Layer | How to obtain | Notes |
|---|---|---|
| AOSP 15 platform | `repo init -u https://android.googlesource.com/platform/manifest -b android-15.0.0_r<N>` **or** CodeLinaro `LA.QSSI.15.0.r1-*` / `aosp.lnx.15.3.r1-rel` manifests | Use CLO manifests if you want QSSI/`device/qcom/qssi_au` to match |
| Qualcomm opensource (`device/qcom/{qssi,qssi_au,common,sepolicy,sepolicy_vndr,vendor-common}`, `vendor/qcom/opensource/*`, kernel `kernel.lnx.6.1.r31-rel`, edk2 `uefi.lnx.5.0.r32-rel`) | CodeLinaro public tags listed in §3.3 | Public |
| Qualcomm proprietary (`vendor/qcom/proprietary`, `device/qcom/msmnile_au`/`sm6150_au` full BSP, firmware `boot_*/tz_*/aop_*/adsp_*/btfm_*`, PCAT, `contents.xml`, `common/build`) | Qualcomm ChipCode / CreatePoint under NDA (release `LA.3.7.1` for SA8155P / SA6155P) | **Cannot be regenerated**; required for a bootable image |
| Tier-1 `device/alpine`, `vendor/alpine` | Private. Replace with your own board layer (§16.3) | Structure fully described in §6; HAL impls must be rewritten |
| Honda `device/honda/*`, `vendor/honda/*`, `vendor/google` (GAS) | Private. Replace with your own OEM layer (§16.3) | GAS drop only from Google under licence |
| Unbundled Car apps | `repo init -u https://android.googlesource.com/platform/manifest -b ub-automotive-master` | Public |

### 16.3 Generating your own equivalent tree (brand `akshay`, board `icb_lc`, product `lc_ivi`)

Create the following, copying the **verbatim files in Appendix A** and renaming paths (`honda→akshay`, `23m→lc`, `alpine→akshay`, `icb8155→icb_lc`, `icbssi→icbssi_lc`, `pf23_s34→lc_ivi`, `msmnile_au→sm6150_au` for 6155):

```
# vendor tree (apps_vendor)
device/akshay/icb_lc/{AndroidProducts.mk, BoardConfig.mk, BoardConfigVendor.mk, icb_lc.mk, device_packages.mk,
                      device-manifest/{manifest.xml,framework_manifest.xml}, odm.prop, init.target.rc, debugpolicy.mk,
                      product-files/etc/config.fs, fstab_config/, rootdir/, overlay/}
device/akshay/common/{common.mk, device-features/platform.xml, sepolicy/SEPolicy.mk}
device/akshay/lc/{common/, vendor_common/, lc_ivi/, lc_ivi_g/}            # copies of device/honda/23m equivalents
vendor/akshay/hardware/{interfaces,implements}/automotive/<domain>/...     # your HALs; packages/*.mk auto-discovered
kernel_platform/msm-kernel/arch/arm64/boot/dts/akshay/{Makefile,BUILD.bazel,platform_map.bzl,sa6155p-icb-lc.dts,sa6155p-icb-lc-*.dtsi,sa6155p-icb-lc-rev*-overlay.dts}
# qssi tree (apps_qssi)
device/akshay/icbssi_lc/{AndroidProducts.mk, BoardConfigVendor.mk, icbssi_lc.mk, system_packages.mk, product-files.mk,
                         product-files/etc/{init.partition.rc,fstab.akshay,config.fs}, framework_manifest.xml, system.prop, config.fs}
device/akshay/common/ (same as vendor tree), device/akshay/lc/{common/, qssi_common/, lc_ivi_s/, lc_ivi_s_g/, emu_lc_ivi_car/}
vendor/akshay/{apps,services,frameworks}/...
# both trees: .repo/local_manifests/akshay.xml listing the above projects
```

Minimum edits per file: `PRODUCT_NAME`, `PRODUCT_MANUFACTURER`, `TARGET_BASE_PRODUCT := sm6150_au`, `KERN_CONF_FILE`, `ODM_KERNEL_CONFIG_FRAG`, `DEVICE_MANIFEST_FILE` content (only HALs you ship), `BOARD_AVB_*_KEY_PATH` (your keys), partition sizes, `TARGET_WLAN_CHIP`, `odm.prop` density.

### 16.4 Verification checklist on the new system

1. `cd apps_vendor/LINUX/android && . build/envsetup.sh && lunch lc_ivi_g-userdebug && m -j nothing` → no missing-module errors (`ALLOW_MISSING_DEPENDENCIES` is true in the QC base, so also grep the log for `missing dependencies`).
2. `cd apps_qssi/LINUX/android && lunch lc_ivi_s_g-userdebug && m -j nothing`.
3. `m check-vintf-all` on vendor tree after editing `device-manifest/manifest.xml`.
4. `./build.sh dist --qssi_only` / `--target_only` complete; `build_image_standalone.py --image super` produces `super.img`.
5. `make custom_images` emits `product_persist.img log.img otadata.img` (drop `carmodel` if not used).
6. Meta build `build.py --flavors=6155` and `PCAT -FLAVOR 6155` succeed (needs Qualcomm package).
7. Device boots to launcher; `dumpsys car_service` shows VHAL; `getprop ro.product.name` = `lc_ivi_g`.

### 16.5 What is **not** reproducible without the original repos
Qualcomm proprietary HALs/firmware, Alpine HAL implementations (`vendor/alpine/hardware/implements/*`), all Honda apps/services/HAL AIDL sources, GAS (`vendor/google`), Widevine keybox, signing keys (`common/devkey/.android-certs`), bootanimation zips, `misc_write_magic_code.img`, fonts, `apdp.mbn`, kernel config fragment `alpine_icb8155.config`, and the board DTS values that depend on the Alpine schematic. Everything structural (makefiles, inheritance, manifests, overlays layout, sepolicy wiring, custom images, build flow) is captured here.

---

## Appendix A — verbatim structural files

### A.1 `device/honda/23m/pf23_s34/pf23_s34.mk`
```make
$(call inherit-product, device/alpine/icb8155/icb8155.mk)
#include device/honda/23m/common/non_gas/arm64/non_gas_arm64.mk
include device/honda/common/common.mk
include device/honda/23m/common/common.mk
include device/honda/23m/vendor_common/vendor_common.mk
-include device/honda/23m/pf23_s34/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES_VENDOR),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES_VENDOR)
endif
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/pf23_s34/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := pf23_s34
PRODUCT_ENFORCE_RRO_TARGETS :=
BOARD_SEPOLICY_DIRS += device/honda/common/sepolicy
PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE := 32212238336
```

### A.2 `device/honda/23m/pf23_s34_g/pf23_s34_g.mk`
```make
$(call inherit-product, device/alpine/icb8155/icb8155.mk)
include device/honda/23m/common/gas/arm64/gas_arm64.mk
include device/honda/common/common.mk
include device/honda/23m/common/common.mk
include device/honda/23m/vendor_common/vendor_common.mk
-include device/honda/23m/pf23_s34_g/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES_VENDOR),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES_VENDOR)
endif
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/pf23_s34_g/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := pf23_s34_g
PRODUCT_ENFORCE_RRO_TARGETS :=
BOARD_SEPOLICY_DIRS += device/honda/common/sepolicy
PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE := 32212238336
```

### A.3 `device/honda/23m/pf23_s34_s_g/pf23_s34_s_g.mk`
```make
$(call inherit-product, device/alpine/icbssi/icbssi.mk)
include device/honda/23m/common/gas/arm64/gas_arm64.mk
include device/honda/common/common.mk
include device/honda/23m/common/common.mk
include device/honda/23m/qssi_common/qssi_common.mk
BOARD_SEPOLICY_DIRS += device/honda/23m/common/emulator/sepolicy/board
include device/honda/23m/pf23_s34_s_g/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES)
endif
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/pf23_s34_s_g/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := pf23_s34_s_g
PRODUCT_ENFORCE_RRO_TARGETS :=
BOARD_SEPOLICY_DIRS += device/honda/common/sepolicy
PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE := 32212238336
```

### A.4 `device/honda/23m/h_30a/h_30a.mk`
```make
$(call inherit-product, device/alpine/icb8155/icb8155_launch32.mk)
include device/honda/23m/common/non_gas/arm64/non_gas_arm64.mk
include device/honda/common/common.mk
include device/honda/23m/common/common.mk
include device/honda/23m/vendor_common/vendor_common.mk
include device/honda/23m/h_30a/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES_VENDOR),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES_VENDOR)
endif
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/h_30a/overlay/ $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_NAME := h_30a
PRODUCT_ENFORCE_RRO_TARGETS :=
BOARD_SEPOLICY_DIRS += device/honda/common/sepolicy
PRODUCT_OVERRIDE_USERDATAIMAGE_PARTITION_SIZE := 4563386368
```

### A.5 `device/honda/23m/emu_pf23_s34_g_car/emu_pf23_s34_g_car.mk`
```make
include device/honda/23m/common/gas/x86_64/gas_x86_64.mk
include device/honda/23m/common/emulator/common.mk
include device/honda/23m/emu_pf23_s34_g_car/products/*.mk
ifneq ($(RRO_PRODUCT_PACKAGES),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES)
endif
ifneq ($(RRO_PRODUCT_PACKAGES_VENDOR),)
PRODUCT_PACKAGES += $(RRO_PRODUCT_PACKAGES_VENDOR)
endif
PRODUCT_NAME := emu_pf23_s34_g_car
PRODUCT_DEVICE := $(PRODUCT_NAME)
PRODUCT_BRAND := Honda
PRODUCT_MODEL := IVI-SYSTEM
PRODUCT_MANUFACTURER := $(PRODUCT_BRAND)
BUILD_HOST := $(PRODUCT_BRAND)
BUILD_HOSTNAME := $(PRODUCT_BRAND)
BUILD_PRODUCT := $(PRODUCT_NAME)
BUILD_USERNAME := $(PRODUCT_BRAND)
PRODUCT_SYSTEM_EXT_PROPERTIES += ro.setupwizard.mode=DISABLED
PRODUCT_SDK_ADDON_SYS_IMG_SOURCE_PROP := device/honda/23m/emu_pf23_s34_g_car/source.properties
```

### A.6 `device/honda/23m/common/images/product_persist.mk` (template for all custom images)
```make
CUSTOM_IMAGE_MOUNT_POINT := /mnt/product/persist
CUSTOM_IMAGE_PARTITION_SIZE := 1073741824
CUSTOM_IMAGE_FILE_SYSTEM_TYPE := ext4
CUSTOM_IMAGE_SELINUX := true
CUSTOM_IMAGE_SUPPORT_VERITY := false
CUSTOM_IMAGE_DICT_FILE := device/honda/23m/common/images/custom_image_dict.txt
CUSTOM_IMAGE_COPY_FILES += vendor/honda/apps/VehicleSettings/bin_3bhx_base/3d_model.kzb:3bhx_base/3d_model.kzb
# ... more <src>:<dst> lines
```
`carmodel.mk`: mount `/mnt/product/carmodel`, size 536870912, same flags, copies `bin_<model>/{3d_model,sc_vs_3d}.kzb` for models map, hatc, tyaw, 3bma, t90x, 3bmz, tyav, 30aw, 30aw_hatc. `custom_image_dict.txt`: `extfs_sparse_flag=-s`.

### A.7 `device/honda/23m/common/products/overlay.mk`
```make
ifeq ($(filter FrameworkResCommonOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += FrameworkResCommonOverlay
endif
ifeq ($(filter CarMediaCommonCarMediaAppOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += CarMediaCommonCarMediaAppOverlay
endif
ifeq ($(filter CarMediaCommonSystemUiOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += CarMediaCommonSystemUiOverlay
endif
ifeq ($(filter CarMediaCommonLauncher3Overlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += CarMediaCommonLauncher3Overlay
endif
ifeq ($(filter CarServiceOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += CarServiceOverlay
endif
ifeq ($(filter TelecommOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += TelecommOverlay
endif
ifeq ($(filter ServiceConnectivityResourcesOverlay, $(RRO_PRODUCT_PACKAGES)),)
RRO_PRODUCT_PACKAGES += ServiceConnectivityResourcesOverlay
endif
```

### A.8 `device/honda/23m/common/sepolicy/private/honda_platform_app.te` (excerpt — domain rules pattern)
```
allow honda_platform_app shell_data_file:dir search;
allow honda_platform_app shell_data_file:file { open getattr read };
allow honda_platform_app icon_file:file { open getattr read };
allow honda_platform_app apk_private_data_file:dir search;
allow honda_platform_app asec_apk_file:dir create_dir_perms;
allow honda_platform_app asec_apk_file:file create_file_perms;
allow honda_platform_app media_rw_data_file:dir create_dir_perms;
allow honda_platform_app media_rw_data_file:file create_file_perms;
allow honda_platform_app cache_file:dir create_dir_perms;
allow honda_platform_app cache_file:file create_file_perms;
allow honda_platform_app mnt_media_rw_file:dir r_dir_perms;
allow honda_platform_app sdcard_type:dir create_dir_perms;
allow honda_platform_app sdcard_type:file create_file_perms;
allow honda_platform_app rootfs:dir getattr;
allow honda_platform_app { proc_vmstat }:file r_file_perms;
r_dir_file(honda_platform_app, proc_net_type)
userdebug_or_eng(`
  auditallow honda_platform_app proc_net_type:{ dir file lnk_file } { getattr open read };
')
allow honda_platform_app audioserver_service:service_manager find;
allow honda_platform_app cameraserver_service:service_manager find;
allow honda_platform_app drmserver_service:service_manager find;
allow honda_platform_app mediaserver_service:service_manager find;
allow honda_platform_app mediametrics_service:service_manager find;
allow honda_platform_app mediaextractor_service:service_manager find;
allow honda_platform_app mediadrmserver_service:service_manager find;
allow honda_platform_app persistent_data_block_service:service_manager find;
allow honda_platform_app radio_service:service_manager find;
allow honda_platform_app thermal_service:service_manager find;
allow honda_platform_app app_api_service:service_manager find;
allow honda_platform_app system_api_service:service_manager find;
allow honda_platform_app vr_manager_service:service_manager find;
```
`vendor/update_engine_common.te` extends update_engine for the custom OTA partitions.

### A.9 `device/honda/23m/common/emulator/common.mk` (core, properties list abbreviated)
```make
EMULATOR_VIRTUAL_DEVICE ?= goldfish
$(call inherit-product, device/generic/car/sdk_car_x86_64.mk)
PRODUCT_COPY_FILES := \
    device/honda/23m/common/emulator/etc/bluetooth/modules.blocklist:$(TARGET_COPY_OUT_VENDOR_RAMDISK)/lib/modules/modules.blocklist \
    $(PRODUCT_COPY_FILES)
include device/honda/common/common.mk
include device/honda/23m/common/common.mk
include device/honda/23m/common/emulator/products/*.mk
-include device/honda/23m/qssi_common/qssi_common.mk
-include device/honda/23m/vendor_common/vendor_common.mk
include device/honda/23m/common/emulator/etc/partition/emu_partition.mk
EMULATOR_VENDOR_NO_GNSS := true
PRODUCT_ENFORCE_ARTIFACT_PATH_REQUIREMENTS := false
EMULATOR_VENDOR_HAL_AIDL := true
IS_EMULATOR := true
SYSTEM_EXT_PUBLIC_SEPOLICY_DIRS += device/honda/23m/common/emulator/sepolicy/system_ext/public device/honda/23m/common/emulator/${EMULATOR_VIRTUAL_DEVICE}/sepolicy/system_ext/public
SYSTEM_EXT_PRIVATE_SEPOLICY_DIRS += device/honda/23m/common/emulator/sepolicy/system_ext/private device/honda/23m/common/emulator/${EMULATOR_VIRTUAL_DEVICE}/sepolicy/system_ext/private
$(call inherit-product, vendor/honda/hardware/interfaces/automotive/sepolicy.mk)
include device/honda/common/sepolicy/hardware/emulator/interfaces/automotive/sepolicy.mk
include device/honda/common/sepolicy/hardware/emulator/implements/automotive/automotivesepolicy.mk
BOARD_VENDOR_SEPOLICY_DIRS += device/honda/23m/common/emulator/sepolicy/vendor device/honda/23m/common/emulator/${EMULATOR_VIRTUAL_DEVICE}/sepolicy/vendor
PRODUCT_PACKAGE_OVERLAYS := device/honda/23m/common/emulator/overlay $(PRODUCT_PACKAGE_OVERLAYS)
PRODUCT_ENFORCE_RRO_TARGETS :=
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE += vendor/qcom/opensource/core-utils/vendor_framework_compatibility_matrix.xml device/honda/23m/common/emulator/compatibility_matrix.xml
PRODUCT_COPY_FILES += device/honda/23m/common/emulator/etc/permissions/device_feature.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/permissions/device_feature.xml
PRODUCT_COPY_FILES += device/honda/23m/common/emulator/etc/config/public.libraries.txt:$(TARGET_COPY_OUT_VENDOR)/etc/public.libraries.txt
OVERRIDE_TARGET_FLATTEN_APEX := true
PRODUCT_SYSTEM_EXT_PROPERTIES += ro.hie.variant_code.config=30AAA
PRODUCT_SYSTEM_EXT_PROPERTIES += ro.build.version.security_patch=2023-09-01
PRODUCT_SYSTEM_EXT_PROPERTIES += service.adb.listen_addrs=vsock:5555
PRODUCT_SYSTEM_PROPERTIES += persist.sys.fflag.override.settings_support_large_screen=false
PRODUCT_SYSTEM_EXT_PROPERTIES += persist.log.tag.ActivityManagerTiming=INFO ... persist.log.tag.VehicleObjectPool=INFO
```
`emulator/products/common.mk`: `$(call inherit-product-if-exists, vendor/honda/hardware/emulator/implements/*/*/packages/*.mk)`.

### A.10 `device/honda/23m/emu_pf23_s34_g_car/BoardConfig.mk`
```make
include device/generic/car/generic_car_x86_64/BoardConfig.mk
BOARD_SUPER_PARTITION_SIZE := 12884901888
BOARD_EMULATOR_DYNAMIC_PARTITIONS_SIZE := 7713325056
BOARD_VNDK_VERSION:=current
BOARD_SEPOLICY_DIRS += device/honda/23m/common/emulator/sepolicy/board
TARGET_FS_CONFIG_GEN += device/honda/23m/common/emulator/product-files/etc/config.fs
BUILD_BROKEN_NINJA_USES_ENV_VARS := TEMPORARY_DISABLE_PATH_RESTRICTIONS
BUILD_BROKEN_PREBUILT_ELF_FILES := true
BUILD_BROKEN_USES_BUILD_HOST_SHARED_LIBRARY := true
BUILD_BROKEN_USES_BUILD_HOST_EXECUTABLE := true
BUILD_BROKEN_USES_BUILD_COPY_HEADERS := true
BUILD_BROKEN_USES_BUILD_HOST_STATIC_LIBRARY := true
BUILD_BROKEN_DUP_RULES := true
ALLOW_MISSING_DEPENDENCIES=true
BUILD_BROKEN_USES_SOONG_PYTHON2_MODULES := true
RELAX_USES_LIBRARY_CHECK := true
```

### A.11 `vendor/honda/hardware/interfaces/automotive/sepolicy.mk`
```make
VENDOR_PUBLIC_SEPOLICY_DIRS += vendor/honda/hardware/interfaces/automotive/*/sepolicy/public
VENDOR_PRIVATE_SEPOLICY_DIRS += vendor/honda/hardware/interfaces/automotive/*/sepolicy/private
BOARD_VENDOR_SEPOLICY_DIRS += $(VENDOR_PUBLIC_SEPOLICY_DIRS) $(VENDOR_PRIVATE_SEPOLICY_DIRS)
```

### A.12 `.repo/manifests/common/honda-appended-common.xml`
```xml
<manifest>
  <remote fetch="https://gerrit-replica.honda-ivi.com/" name="gerrit"/>
  <project name="device/honda/23m" path="device/honda/23m" remote="gerrit" revision="15-8155-s34-dev"/>
  <project name="device/honda/common" path="device/honda/common" remote="gerrit" revision="15-8155-s34-qssi-dev"/>
  <project name="platform/vendor/honda/common" path="vendor/honda/common" remote="gerrit" revision="15-8155-s34-dev"/>
  <project name="platform/vendor/honda/apps/ExcludePackages" path="vendor/honda/apps/ExcludePackages" remote="gerrit" revision="15-8155-s34-dev"/>
  <project name="platform/vendor/google" path="vendor/google" remote="gerrit" revision="15-8155-s34-dev"/>
</manifest>
```

---

## Appendix B — SA6155P / SA8155P hardware facts from DT

### B.1 SA6155P QUPv3 serial engines (`sm6150-qupv3.dtsi`, `sm6150-pinctrl.dtsi`) — only 8 SEs

| SE | Wrapper | Function (`function =`) | GPIOs | Modes available | Qualcomm ADP default |
|---|---|---|---|---|---|
| SE0 | qupv3_0 South | `qup00` | 16 (TX), 17 (RX) | 2-wire UART (`qcom,geni-debug-uart`) | debug console `ttyMSM0` |
| SE1 | qupv3_0 | `qup01` | 4 (SDA), 5 (SCL) | I²C | |
| SE2 | qupv3_0 | `qup02` | 0,1 (I²C) / 0 MISO,1 MOSI,2 CLK,3 CS (SPI) | I²C or SPI | |
| SE3 | qupv3_0 | `qup03` | 18, 19 | I²C | |
| SE4 | qupv3_1 North | `qup10` | 20,21 (I²C) / 20–23 (SPI) / 22 TX, 23 RX (UART) | I²C, SPI, 2-wire HS UART | GNSS UART |
| SE5 | qupv3_1 | `qup11` | 14, 15 | I²C | |
| SE6 | qupv3_1 | `qup12` | 6,7 (I²C) / 6 MISO,7 MOSI,8 CLK,9 CS (SPI) | I²C or SPI | SPI → CAN controller (`qcom,nxp,mpc5746c`, INT gpio40, 40 MHz, CAN-FD) |
| SE7 | qupv3_1 | `qup13` | 10,11 (I²C) / 10–13 (SPI) / 10–13 (4-wire UART, wake gpio13, wakeup-byte 0xFD) | I²C, SPI, 4-wire HS UART | BT HCI |

Other SA6155P resources (`sa6155-adp-common.dtsi`, `sa6155.dtsi`): EMAC `qcom,stmmac-ethqos` RGMII (reset gpio104, phy-int gpio121, PTP), UFS (`pm6155_1_l17` VCC, `s4` VCCQ2), SDC1 (eMMC), SDC2 (SD/SDIO, CD gpio99), USB0 (SS, `qusb_phy0`+`usb_qmp_phy`), USB1 (HS), PCIe ×1, PMICs `pm6155_1`/`pm6155_2`, connectivity power on `pm6155_1_gpios 1` (1.8 V) and `6` (PA), thermal cpu trips 115 °C / reset 118 °C.

### B.2 SA8155P Alpine ICB pin usage (for comparison / migration)
SE0 SPI (gpio0–3) power-MCU; SE2/SE15 SPI codec-DSP; SE4 UART GNSS; SE7 SPI CAN (INT 153, RST 113); SE8 I²C display bridge; SE9/SE16/SE19 I²C misc/IO-expander; SE10 UART beacon; SE12 UART debug; SE13 UART DTV; SE17 4-UART BT (reset gpio47); SE18 UART sensor MCU; CCI0 gpio19/20 (ADV7282 rst 21, pwrdn 15); CCI1 gpio31/32; EMAC RGMII gpio4–6,114,122… (PHY rst 79, int 124); keys HOME 56, knock 156; critical 155, low-volt 160; GVIF rst 90, int 41.

---

*End of document.*
