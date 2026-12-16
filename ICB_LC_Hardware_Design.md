# ICB-LC — Low-Cost IVI Carrier Board (SA6155P) Hardware Design Report

| Item | Value |
|---|---|
| Project | Akshay Low-Cost IVI (`lc_ivi`) |
| Board | ICB-LC (Infotainment Carrier Board – Low Cost), revision A |
| SoC | Qualcomm **SA6155P** (sm6150_au / "Talos AU", Snapdragon Automotive Gen3 entry) |
| Form | SoM + custom carrier (same architecture as Alpine `icb8155` used by the Honda 23M reference) |
| OS | Android 15 AAOS, GAS-ready (`lc_ivi_g`) |
| Displays | Center 1920×720 (DSI→LVDS) + Cluster 1920×720 (DP/eDP) |
| Date | 2026-12-16 |

> **Source of truth.** All SoC GPIO / QUP / PMIC facts in this report were read from the BSP on
> `\\10.159.52.184\sambashare\AOSP15\snapdragon-auto-gen3-la\apps_vendor\LINUX\android\kernel_platform\msm-kernel\arch\arm64\boot\dts\`:
> `vendor/qcom/sm6150-qupv3.dtsi`, `vendor/qcom/sm6150-pinctrl.dtsi`, `vendor/qcom/sa6155-adp-common.dtsi`, `vendor/qcom/sa6155.dtsi`
> and the production ICB template `alpine/sa8155p-alpine*.dtsi`.
> Items marked **`*`** are design proposals that must be validated against the (NDA) SA6155P pinout and the SoM vendor's pin list.
> Exact BGA ball numbers are Qualcomm-NDA and are intentionally not reproduced; TLMM GPIO numbers (public in the DT) are used instead.

---

## 1. Scope, assumptions, documents required

### 1.1 Scope
A full carrier-board ("ICB") definition for a low-cost IVI head unit: power, power-management MCU, vehicle I/O (CAN, discretes), two displays, touch, audio (tuner + codec + amp), rear camera, GNSS, BT/Wi-Fi, USB (media + Android Auto/CarPlay), Ethernet (option), debug, connectors, design rules, and a device-tree mapping so the software team can start before the PCB exists.

### 1.2 Why SA6155P (and SoM, not chip-down)
* Same Gen3 BSP already on the share (`device/qcom/sm6150_au`, `boot_6155`, `tz_6155`, `aop_6155`, `adsp_6155`, `cdsp_6155`, `btfm_*`, `wlan_*`) → zero new BSP licensing, same build flow (`build.py --flavors=6155`).
* GAS-approved SoC family; QTEE, secure boot, Keymint, Widevine L1 all available (hard requirements for GAS).
* Chip-down SA6155P needs LPDDR4X routing, PMIC pair (PM6155 ×2), UFS/eMMC, 20+ rails → NRE ≫ a SoM. A SoM fixes that; the carrier is where the cost is controlled.
* SoM candidates (both expose SA6155P on a B2B connector; pick by availability/price):

| SoM | Memory | Storage | Notes |
|---|---|---|---|
| Thundercomm TurboX SA6155P SOM | 4/6 GB LPDDR4X | 64/128 GB UFS 2.1 | Also has reference carrier (ADP-like) + schematics under NDA |
| Lantronix Open-Q 6155P SOM | 4 GB LPDDR4X | 64 GB UFS | Development kit available |
| Custom SoM (phase 2 cost-down) | — | eMMC 5.1 | Only after volume justifies |

**GAS minimum**: ≥ 4 GB RAM, ≥ 32 GB storage (64 GB recommended with GAS apps + maps).

### 1.3 Documents you must obtain (NDA)
| Doc | From | Needed for |
|---|---|---|
| SA6155P Device Specification + Pin Assignment (ball map, TLMM alt-functions, reserved pins) | Qualcomm CreatePoint | Final GPIO allocation, strap pins |
| SA6155P ADP-STAR schematic & layout | Qualcomm | Reference for USB, EMAC, PCIe, display, PMIC glue |
| SoM datasheet + carrier design guide + B2B pin list | SoM vendor | Every SoM-edge signal in §5 |
| PM6155 datasheet (GPIO/LPG/RTC/KPDPWR) | Qualcomm | Power sequencing, backlight PWM |
| QCA6574AU / QCA6696 reference design | Qualcomm | WLAN/BT RF section |
| Apple MFi Accessory Interface Spec + CP datasheet | Apple MFi program | CarPlay authentication coprocessor |

---

## 2. System block diagram

```mermaid
flowchart TB
  subgraph VEH["Vehicle harness"]
    BPLUS["B+ 12V"]; ACC["ACC / IGN"]; CANB["CAN-FD bus (body/HVAC)"]; DISC["REVERSE, ILL, PKB, SPEED"]
    SPK["4x speaker pairs"]; MIC["2x mic"]; ANT["AM/FM, GNSS, camera Fakra"]
  end

  subgraph ICB["ICB-LC carrier board"]
    subgraph AON["Always-on domain (≤ 1 mA sleep)"]
      PROT["Input protection\nTVS + reverse-pol FET"]
      PREBOOST["Cold-crank pre-boost\nLM5122-Q1 (opt.)"]
      AONLDO["5V AON buck TPS62933-Q1\n3V3 AON LDO"]
      MCU["Power MCU\nNXP S32K144"]
      CANX2["CAN xcvr TJA1043 (wake)"]
    end
    subgraph SW["Switched domain"]
      BUCK5["5V 6A buck LM61460-Q1"]
      BUCK33["3V3 TPS62913-Q1"]
      LDO18["1V8 LDO"]
      SOM["SA6155P SoM\n(LPDDR4X, UFS, PM6155x2)"]
      CANC["MCP2518FD CAN-FD\n+ TJA1051T/3"]
      DSIB["SN65DSI84\nDSI→dual LVDS"]
      EDP["DP→eDP\n(direct or CH7511B)"]
      TOUCH["GT9271 touch ctrl"]
      TUNER["TEF6686 AM/FM"]
      CODEC["TLV320AIC3106"]
      AMP["TDA7802 4x45W"]
      CVBS["ADV7280-M\nCVBS→CSI-2"]
      GNSS["u-blox NEO-M9N"]
      WIFI["QCA6574AU\nWLAN SDIO + BT UART"]
      HUB["USB2514B hub\n+ TPS2553-Q1 x2"]
      MFI["Apple MFi CP"]
      ETH["TJA1101 100BASE-T1\n(DNP option)"]
      IOX["TCA9539 IO-exp"]
      BL["LP8864-Q1 backlight"]
    end
  end

  subgraph HMI["HMI"]
    LCD1["Center 1920x720 LVDS + touch"]
    LCD2["Cluster 1920x720 eDP"]
    USBA["2x USB-A (AA/CarPlay/media)"]
    KEYS["Hard keys / rotary"]
  end

  BPLUS --> PROT --> PREBOOST --> AONLDO --> MCU
  PREBOOST --> BUCK5 --> BUCK33 --> LDO18
  BUCK5 --> SOM
  ACC --> MCU; DISC --> MCU; CANB --> CANX2 --> MCU
  MCU -- "SE2 SPI + IRQ + PWR_CTRL" --> SOM
  CANB --> CANC -- "SE6 SPI" --> SOM
  SOM -- "DSI0" --> DSIB --> LCD1
  SOM -- "DP0" --> EDP --> LCD2
  LCD1 -- "SE3 I2C" --> TOUCH --> SOM
  SOM -- "SE1 I2C" --> DSIB & IOX & BL & MFI
  SOM -- "SE5 I2C" --> TUNER & CODEC & AMP
  SOM -- "MI2S/TDM" --> CODEC & AMP --> SPK
  MIC --> CODEC
  ANT --> TUNER; ANT --> GNSS; ANT --> CVBS
  CVBS -- "CSI-2 1 lane + CCI0" --> SOM
  GNSS -- "SE4 UART" --> SOM
  WIFI -- "SDC2 SDIO / SE7 UART" --> SOM
  SOM -- "USB0 SS" --> HUB --> USBA
  SOM -- "RGMII" --> ETH
  KEYS --> MCU
```

---

## 3. SoC / SoM facts that drive the design

| Resource | SA6155P (from BSP DT) | Consequence for ICB-LC |
|---|---|---|
| CPU | 2× Kryo Gold + 6× Kryo Silver (thermal zones `cpuss-0..2`, `cpu-1-x` in `sa6155.dtsi`, trip 115 °C / reset 118 °C) | Heatsink to chassis; keep SoM Tj < 105 °C at +85 °C ambient |
| GPU/DSP | Adreno 610, Hexagon (aDSP/cDSP firmware in `adsp_6155`, `cdsp_6155`) | Audio post-processing on aDSP possible → simpler codec |
| **QUP serial engines** | **8 only** (SE0–SE3 south, SE4–SE7 north) — `sm6150-qupv3.dtsi` | Every SE is allocated (§5); no spare. Use I²C IO-expander and shared buses |
| Display | 1× DSI (4-lane) + 1× DP (`dsi_ext_bridge`/`sde_dp` nodes present on sm6150) | Center on DSI via bridge, cluster on DP |
| Camera | CSIPHY0..2, CCI0/CCI1 (`cam_cci0` uses TLMM 19/20 as CCI on 8155; sm6150 CCI pins per pinout) | Rear camera via ADV7280-M on CSIPHY0 |
| USB | USB0 (dwc3, SS capable, `qusb_phy0` + `usb_qmp_phy`), USB1 (HS, `qusb_phy1`) | USB0 → hub → 2× Type-A; USB1 → ADB/debug |
| Ethernet | EMAC `qcom,stmmac-ethqos` RGMII, `snps,reset-gpios = tlmm 104`, `phy-intr-redirect = tlmm 121` (ADP) | Keep same GPIOs for TJA1101 PHY |
| Storage | UFS (`ufshc_mem` on pm6155_1 L17/S4), SDC1 eMMC, SDC2 SD (`cd-gpios = tlmm 99`) | UFS on SoM; SDC2 repurposed as SDIO for WLAN |
| PCIe | 1 lane (`sa6155-pcie.dtsi`) | Alternative for QCA6696 WLAN if SDIO throughput insufficient |
| PMIC | PM6155_1 + PM6155_2 (`sa6155-pmic.dtsi`); `pm6155_1_gpios 1` & `6` already used as `vreg_conn_1p8` / `vreg_conn_pa` enables (WLAN/BT power) | Reuse those two PMIC GPIOs for the QCA6574AU module rails |
| CAN (ADP ref) | SE6 SPI, `interrupts = <&tlmm 40 0>`, 40 MHz, CAN-FD (`sa6155-adp-common.dtsi`) | Same SE/INT for MCP2518FD |
| BT (ref) | SE7 4-wire HS UART, wake `tlmm 13`, `qcom,wakeup-byte = 0xFD` | Same |
| GNSS (ref) | SE4 2-wire UART "GNSS UART Instance" | Same |
| Debug UART | SE0 `qcom,geni-debug-uart` gpio16/17 | Same |
| IO voltage | TLMM 1.8 V | Level shifters to every 3.3 V peripheral |

---

## 4. Power architecture

### 4.1 Input & protection (always-on)
| Function | Part | Notes |
|---|---|---|
| Reverse polarity | P-FET (e.g. BUK9Y... -Q1) + ideal-diode controller LM74700-Q1 | < 30 mV drop at 6 A |
| Load dump / ISO 7637-2 | TVS **SMBJ33A** (or SM8S33A for 400 W pulses) + 10 µH / 470 µF π-filter | Operating 6–16 V, survive 40 V/400 ms |
| Fuse | 10 A automotive mini (external) + resettable 0.5 A for AON rail | |
| Cold crank (3.2 V dips, ISO 16750-2 Class B) | Optional pre-boost **LM5122-Q1** (or TPS55340-Q1) holding ≥ 7 V | DNP on cost-down variants; MCU rides through via 3V3 AON |

### 4.2 Rails
| Rail | Domain | Part | Load | Current |
|---|---|---|---|---|
| 5V_AON | AON | TPS62933-Q1 (3.8–30 V in) | MCU, CAN xcvr, RTC | 0.3 A |
| 3V3_AON | AON | LDO TPS7A16-Q1 | S32K144, TJA1043 | 0.2 A |
| VSYS_5V | SW | **LM61460-Q1** (6 A sync buck, 2.1 MHz above AM band) | SoM VIN, hub, VBUS | 6 A |
| 3V3 | SW | TPS62913-Q1 (low-noise) | DSI84, tuner, codec, touch, GNSS, IO-exp | 2 A |
| 1V8 | SW | TPS7A20 LDO from 3V3 | level shifters, ADV7280 IO | 0.5 A |
| VBAT_AMP | SW | B+ via high-side switch (BTS5xx) | TDA7802 | 10 A peak |
| VBL | SW | LP8864-Q1 integrated boost | 2× backlight strings | 1.5 A |
| VBUS ×2 | SW | TPS2553-Q1 current limit (2.1 A, CDP) | USB-A | |

Switching frequencies must sit **above 1.7 MHz** (out of AM band) or below 150 kHz; LM61460-Q1 at 2.1 MHz with spread spectrum.

### 4.3 Power-management MCU — NXP S32K144 (AEC-Q100 Grade 1)
Clone of Alpine's "uCOM" (`alap,ucom_rpc` on SPI + `alpine,critical-pm` GPIOs in `sa8155p-alpine.dtsi`).

| MCU function | Signal | To |
|---|---|---|
| ACC / IGN detect | 2× ADC with divider + Zener clamp | Harness |
| B+ voltage monitor | ADC (0–20 V) → low-voltage event | → `LOWVOL_N` GPIO to SoC (like Alpine tlmm 160) |
| CAN wake | FlexCAN0 ↔ TJA1043 (`INH`/`WAKE`) | Body CAN |
| SoC power sequencing | `SOM_PWR_EN` (VSYS_5V enable), `KPDPWR_N`, `RESIN_N`, read `PS_HOLD` | SoM power pins |
| SoC comms | SPI slave on **SE2** (gpio0 MISO, 1 MOSI, 2 CLK, 3 CS) + `MCU_IRQ`\* + `MCU_STARTUP`\* | Protocol: 64-byte framed RPC (vehicle state, keys, power requests, wdt kick) |
| Boot status / STR ready | `SOC_INIT_STATUS`\*, `SOC_STR_RDY`\* (Alpine `soc_init_status`, `soc_str_rdy`) | SoC GPIOs |
| Hard keys / rotary | 8× GPIO + 2× QDEC | Front panel |
| Discretes | REVERSE, ILL (PWM-capable), PKB, SPEED (FTM capture) | Harness via 60 V-tolerant inputs |
| Amp mute / standby | `AMP_STBY_N`, `AMP_MUTE_N` | TDA7802 (pop-free sequencing) |
| Watchdog | SoC kicks via SPI every 2 s; MCU resets SoC after 3 misses | |
| Debug | SWD 10-pin, UART | Header |

Power states: **OFF** (B+ only, MCU LPU) → **ACC** (SoM on, amp on) → **STR** (suspend-to-RAM, VSYS held, amp off; Alpine `soc_str_status`) → **OFF after timer**. RTC alarm wake via PM6155 (Alpine disables it: `disable-alarm-wakeup`) — keep disabled; MCU owns wake.

---

## 5. Interface allocation (all 8 QUP SEs + fixed-function)

### 5.1 QUP serial engines (verified GPIO from `sm6150-pinctrl.dtsi`)

| SE | Mux fn | Mode | TLMM GPIO | Peripheral(s) | Addr / notes |
|---|---|---|---|---|---|
| **SE0** | `qup00` | 2-wire UART (debug) | **16 TX, 17 RX** | Debug console header (1.8 V) → FTDI via TXS0102 | `qcom,geni-debug-uart`, 115200 |
| **SE1** | `qup01` | I²C 400 kHz | **4 SDA, 5 SCL** | System bus: SN65DSI84 **0x2C**, TCA9539 IO-exp **0x74**, LP8864-Q1 **0x3B**, 24AA02E48 board-ID/MAC EEPROM **0x50**, Apple MFi CP 2.0C **0x10**, (opt.) PCA9306 to 3V3 segment | 2.2 kΩ pull-ups to 1V8; 3V3 segment via PCA9306 |
| **SE2** | `qup02` | SPI master 5 MHz | **0 MISO, 1 MOSI, 2 CLK, 3 CS** | **S32K144 power MCU** | + `MCU_IRQ`\* (edge-rising), `MCU_STARTUP`\* — mirrors Alpine `alap,ucom_rpc` (IRQ 157, startup 3) |
| **SE3** | `qup03` | I²C 400 kHz | **18 SDA, 19 SCL** | Goodix **GT9271** touch (center) **0x5D/0x14** | `TP_INT`\*, `TP_RST`\*; 2nd touch (cluster, if touch) **0x14** same bus |
| **SE4** | `qup10` | 2-wire UART | **22 TX, 23 RX** | u-blox **NEO-M9N** GNSS (1.8 V UART) | `GNSS_PPS`\* (timepulse) , `GNSS_RST` via IO-exp; `qcom,msm-geni-serial-hs` |
| **SE5** | `qup11` | I²C 400 kHz | **14 SDA, 15 SCL** | Audio bus: NXP **TEF6686** tuner **0x64**, TI **TLV320AIC3106** codec **0x18**, ST **TDA7802** amp **0x6C** (or NXP TDF8532 **0x6C**) | Via PCA9306 to 3V3; keep away from LVDS |
| **SE6** | `qup12` | SPI master 10 MHz | **6 MISO, 7 MOSI, 8 CLK, 9 CS** | Microchip **MCP2518FD** CAN-FD controller | `CAN_INT` = **tlmm 40** (same as ADP), 40 MHz xtal, `CAN_STBY` via IO-exp; `microchip,mcp2518fd` (mainline SocketCAN) |
| **SE7** | `qup13` | 4-wire HS UART 3 Mbaud | **10 CTS, 11 RTS(RFR), 12 TX, 13 RX**† | **QCA6574AU** Bluetooth HCI | wake `tlmm 13` (`qupv3_se7_4uart` node), `BT_EN`\*; firmware `btfm_rome` |

† Exact CTS/RTS/TX/RX order within gpio10–13 follows `qupv3_se7_default_ctsrtsrx`/`tx` groups in `sm6150-pinctrl.dtsi`; confirm against SoM pin names.

### 5.2 Fixed-function interfaces

| Interface | SoC block | GPIO / rail | Peripheral | Notes |
|---|---|---|---|---|
| **DSI0** 4-lane | `mdss_dsi0` / `mdss_dsi_phy0` | — | TI **SN65DSI84** DSI→dual-link LVDS | 1920×720@60, 24 bpp; `DSI84_EN`\*, `DSI84_IRQ`\* ; I²C on SE1. Panel timing table copied from Alpine `dsi_ext_bridge_1080p timing@0` (hfp 50, hbp 20, hpw 30, vbp 4, vfp 8, vpw 4) |
| **DP0** | `sde_dp` | `DP_HPD`\* | Cluster eDP panel 1920×720 direct (or **CH7511B** eDP→LVDS if LVDS panel) | Alpine disables DP; we enable it. Verify SoM routes DP lanes to B2B |
| **Backlight** | PM6155 LPG PWM ×2 | `pm6155_1_gpios` LPG | LP8864-Q1 PWM-in ×2 | Or I²C brightness only |
| **CSIPHY0 + CCI0** | `cam_csiphy0`, `cam_cci0` | CCI SDA/SCL (per pinout), `CAM_RST`\*, `CAM_PWDN`\*, **MCLK0 24 MHz** | ADI **ADV7280-M** CVBS→MIPI CSI-2 (1 lane) **0x21** | Alpine uses ADV7282 on CCI master1 (rst tlmm 21, pwrdn 15). NTSC/PAL rear camera via Fakra. Reverse trigger from MCU/VHAL |
| **MI2S PRI** | `dai_mi2s0_rx/tx` | SCK, WS, SD0 (out), SD1 (in) | TLV320AIC3106 (mic in, line out) | Codec is I²S slave; 12.288 MHz MCLK from SoC |
| **TDM SEC** | `dai_sec_tdm_rx_0` | TDM 4-slot | TDA7802 (digital I²S/TDM input) | Alpine uses PRI AUXPCM/TDM + QUIN MI2S |
| **USB0** SS | `usb0` / `qusb_phy0` / `usb_qmp_phy` | `USB1_VBUS_EN`\*, `USB1_OVC`\* (Alpine `usb1_vbus_en`, `usb1_vbus_ovc`) | **USB2514B** 4-port HS hub → 2× Type-A; TPS2553-Q1 per port; TPD4S012 ESD | Host mode; AA/CarPlay require ≥ 1.5 A CDP on port 1. (SS unused → cost-down: use HS only, as Alpine `maximum-speed = "high-speed"`) |
| **USB1** HS | `usb1` / `qusb_phy1` | — | Micro-B/USB-C debug (ADB, EDL/QFIL) | `qcom,dwc-usb3-msm-debug` pattern; `USB_BOOT` strap to EDL |
| **EMAC RGMII** | `ethqos_hw` | reset **tlmm 104**, phy-int **tlmm 121** (ADP) | NXP **TJA1101** 100BASE-T1 PHY (MDIO addr 1) | DNP on base trim; needed for diagnostics/OTA over vehicle Ethernet |
| **SDC2** (SDIO) | `sdhc_2` | 4-bit, `cd-gpios` tlmm 99 → unused | **QCA6574AU** WLAN (2.4/5 GHz) | Removes microSD. Module power via `pm6155_1_gpios 1/6` regulators (`vreg_conn_1p8`, `vreg_conn_pa`), `WLAN_EN`\* |
| **PCIe x1** (alt.) | `pcie0` | `PCIE_RST`\*, `CLKREQ` | QCA6696 (Wi-Fi 6) | Only if dual-band throughput for hotspot + AA wireless is required |
| **UFS / eMMC** | on SoM | — | — | — |
| **gpio_keys** | TLMM | `KEY_HOME`\* (Alpine tlmm 56), `KEY_VOLUP/DN`\* | Front panel direct keys (rest via MCU) | `gpio-keys`, wakeup-source |
| **Critical PM** | TLMM | `CRITICAL_N`\* (Alpine 155), `LOWVOL_N`\* (Alpine 160) | From MCU | `alpine,critical-pm` equivalent driver |
| **Straps** | — | `FORCE_USB_BOOT`, `BOOT_CONFIG` | Jumper header | EDL recovery |

### 5.3 Free-GPIO budget (`*` items)
Needed discrete GPIOs: MCU_IRQ, MCU_STARTUP, SOC_INIT_STATUS, SOC_STR_RDY, TP_INT, TP_RST, GNSS_PPS, BT_EN, WLAN_EN, DSI84_EN, DSI84_IRQ, DP_HPD, CAM_RST, CAM_PWDN, USB_VBUS_EN, USB_OVC, KEY_HOME, CRITICAL_N, LOWVOL_N, PCIE_RST ≈ **20 GPIOs**. SA6155P TLMM has ~123 GPIOs; after QUP (26), RGMII (14), SDC2 (6), MI2S/TDM (8), CCI/MCLK (3), DP HPD (1) ≈ 60 remain → sufficient, but each must be checked for "reserved/TZ-protected" in the pin assignment doc. Low-speed items (GNSS_RST, CAN_STBY, AMP_STBY, LCD_PWR_EN, CAM_PWR_EN, ETH_PWR_EN, hub reset) go on the **TCA9539** IO-expander to preserve SoC GPIOs.

---

## 6. Bill of materials (key components)

| # | Function | Part | Bus | Qual | Alternative |
|---|---|---|---|---|---|
| 1 | SoM | Thundercomm TurboX SA6155P 4 GB/64 GB | B2B | Automotive | Lantronix Open-Q 6155P |
| 2 | Power MCU | NXP S32K144 (LQFP100) | SPI SE2 | AEC-Q100 G1 | Infineon TC234 / Renesas RH850 F1KM |
| 3 | Main buck 5 V | TI LM61460-Q1 | — | AEC-Q100 | TPS56637-Q1 |
| 4 | AON buck | TI TPS62933-Q1 | — | AEC-Q100 | LMR36506-Q1 |
| 5 | 3V3 | TI TPS62913-Q1 | — | AEC-Q100 | |
| 6 | Pre-boost (opt.) | TI LM5122-Q1 | — | AEC-Q100 | DNP |
| 7 | Reverse/ideal diode | TI LM74700-Q1 + BUK9Y4R8-60E | — | AEC-Q100/101 | |
| 8 | TVS | Littelfuse SMBJ33A | — | AEC-Q101 | SM8S33A |
| 9 | CAN-FD controller | Microchip MCP2518FD | SPI SE6 | AEC-Q100 | TCAN4550-Q1 (SPI, integrated xcvr) |
| 10 | CAN xcvr (SoC) | NXP TJA1051T/3 | — | AEC-Q100 | TJA1462 |
| 11 | CAN xcvr (MCU, wake) | NXP TJA1043 | — | AEC-Q100 | TJA1145 |
| 12 | DSI→LVDS | TI SN65DSI84 | DSI0 + I²C SE1 | AEC-Q100 (-Q1 variant) | Toshiba TC358775 |
| 13 | eDP→LVDS (opt.) | Chrontel CH7511B | DP0 | Industrial | eDP panel direct |
| 14 | Backlight | TI LP8864-Q1 | I²C SE1 / PWM | AEC-Q100 | LP8866-Q1 |
| 15 | Touch ctrl | Goodix GT9271 (in panel) | I²C SE3 | Industrial | Ilitek ILI2511 |
| 16 | Tuner | NXP TEF6686 | I²C SE5 | AEC-Q100 | Si4770 (+DAB: TEF6689 / SAF360x) |
| 17 | Codec | TI TLV320AIC3106-Q1 | I²C SE5 + I²S | AEC-Q100 | AK4619 |
| 18 | Amp | ST TDA7802 (4×45 W, I²S in) | I²C SE5 + TDM | AEC-Q100 | NXP TDF8532 |
| 19 | Video decoder | ADI ADV7280-M (CVBS→CSI-2) | CCI0 + CSIPHY0 | AEC-Q100 | TW9992 |
| 20 | GNSS | u-blox NEO-M9N (-Q: NEO-M9N-00B ind.) | UART SE4 | Automotive (M9 AEC available as "NEO-M9N-00B"/ "ZOE-M8B"), | Quectel LC29H |
| 21 | WLAN/BT | Qualcomm QCA6574AU module (e.g. Azurewave AW-CM276MA) | SDIO SDC2 + UART SE7 | Automotive | QCA6696 (PCIe) |
| 22 | USB hub | Microchip USB2514B-AEZC | USB0 | Industrial (-AEC variant exists) | USB2514Bi |
| 23 | USB power switch | TI TPS2553-Q1 ×2 | GPIO | AEC-Q100 | TPS2561-Q1 |
| 24 | USB ESD | TI TPD4S012 | — | AEC-Q100 | |
| 25 | IO expander | TI TCA9539-Q1 | I²C SE1 | AEC-Q100 | PCA9535 |
| 26 | Level shifter | TI TXS0108E-Q1 / PCA9306-Q1 | — | AEC-Q100 | |
| 27 | Ethernet PHY (opt.) | NXP TJA1101 | RGMII + MDIO | AEC-Q100 | BCM89810 (Alpine uses BCM89830) |
| 28 | Board ID EEPROM | 24AA02E48 (EUI-48) | I²C SE1 | Ind. | |
| 29 | Apple CP | Apple MFi CP 2.0C | I²C SE1 | — | Requires MFi licence |
| 30 | High-side amp switch | Infineon BTS50010-1TAD | — | AEC-Q100 | |
| 31 | Crystal | 40 MHz (MCP2518FD), 24 MHz (hub), 32.768 kHz (MCU) | — | AEC-Q200 | |

---

## 7. Connectors and pinouts

### 7.1 J1 — Vehicle main connector (40-pin, e.g. Molex MX150 / TE MCON)
| Pin | Signal | Dir | Note |
|---|---|---|---|
| 1,2 | B+ | in | 10 A fused |
| 3,4 | GND | — | |
| 5 | ACC | in | 12 V logic → MCU ADC |
| 6 | IGN | in | |
| 7 | ILL+ | in | dimmer PWM → MCU |
| 8 | REVERSE | in | → MCU + camera power |
| 9 | PKB (parking brake) | in | |
| 10 | SPEED pulse | in | → MCU FTM |
| 11,12 | CAN1_H / CAN1_L | bidir | TJA1051 (SoC CAN) |
| 13,14 | CAN2_H / CAN2_L | bidir | TJA1043 (MCU, wake) — may be bridged to CAN1 on cost-down |
| 15–22 | SPK FL+/−, FR+/−, RL+/−, RR+/− | out | TDA7802 |
| 23,24 | MIC1+/−, 25,26 MIC2+/− | in | differential, phantom 2.5 V |
| 27 | ANT_PWR (12 V to active antenna) | out | 200 mA |
| 28 | AMP_REMOTE (ext. amp turn-on) | out | |
| 29 | MUTE_IN (telematics) | in | |
| 30,31 | AUX_L/R | in | optional |
| 32,33 | BT1_H/L 100BASE-T1 | bidir | if TJA1101 fitted |
| 34–40 | reserved / steering-wheel resistive keys (ADC) | | |

### 7.2 J2 — Center display (30-pin I-PEX 20453 LVDS)
Dual-link LVDS: `A0±..A3±, ACLK±, B0±..B3±, BCLK±`, `VLCD 3V3`, `BL_PWM`, `BL_EN`, `VBL+ / VBL−` (from LP8864), `TP_SDA/TP_SCL (SE3)`, `TP_INT, TP_RST`, GND. Max 300 mm cable; else move SN65DSI84 to the display side and use FPD-Link III (**DS90UB947/948**) over coax.

### 7.3 J3 — Cluster display (eDP 30-pin / 40-pin)
`DP_L0± .. DP_L1±` (2 lanes sufficient for 1920×720@60), `AUX±`, `HPD`, `VLCD 3V3`, `BL_PWM`, `BL_EN`, `VBL`, GND.

### 7.4 RF
| Conn | Signal | Note |
|---|---|---|
| Fakra Z (blue) | AM/FM | to TEF6686 via LNA/phantom power |
| Fakra C (blue) | GNSS | 3.3 V antenna bias, NEO-M9N |
| Fakra Z (black) | Camera CVBS | 75 Ω, ADV7280-M AIN1 |
| u.FL ×2 | BT/Wi-Fi | on module |

### 7.5 J5/J6 — USB-A ×2 (CarPlay/AA + media), J7 debug (USB-C), J8 UART 1.8 V, J9 SWD (MCU), J10 EDL jumper, J11 front-panel keys FPC.

---

## 8. Design rules
| Topic | Rule |
|---|---|
| IO voltages | SoC TLMM = **1.8 V**. Every 3.3 V device (touch, tuner, codec, amp, CAN ctrl, hub) through a level shifter; I²C via PCA9306 segments, SPI via TXS0108E (5 MHz ok; use SN74AVC4T245 for 10 MHz) |
| I²C | 2.2 kΩ pull-ups per segment; max 400 kHz; keep SE5 (audio) and SE1 (display/MFi) separate as designed |
| CAN | 120 Ω split termination (2×60 Ω + 4.7 nF) **DNP** by default (head unit is usually not a bus end); common-mode choke ACT45B; ESD PESD2CAN |
| LVDS / DSI / eDP | 100 Ω diff, ±5 mil intra-pair, ±20 mil inter-pair; DSI < 100 mm on carrier; reference ground continuous |
| RGMII | 50 Ω SE, length match ±50 mil, 2 ns delay in PHY (`rgmii-id`) |
| USB HS | 90 Ω diff, < 150 mm to connector, ESD at connector, VBUS 120 µF bulk |
| Audio | Analog ground island joined at codec; speaker traces ≥ 1.5 mm/A; TDA7802 on bottom with thermal vias to chassis |
| Switchers | > 1.7 MHz or < 150 kHz (AM band), shielded inductors, spread-spectrum on |
| ESD/EMC | ISO 10605 ±8 kV contact on all external pins; CISPR 25 Class 3 target; ferrites on all harness lines |
| Thermal | SoM 5–7 W + amp 20 W avg → die-cast housing as heatsink; thermal pad under SoM and TDA7802 |
| Environment | −40…+85 °C operation (AEC-Q100 Grade 2/3), 95 % RH, ISO 16750-3 vibration |
| PCB | 8 layer, 1.6 mm, FR-4 Tg170, impedance controlled; SoM B2B in centre, RF at edge, power along one side |
| Safety | Reverse-camera path (REVERSE → MCU → VHAL → EVS) must show image ≤ 2 s after ignition (FMVSS 111) → EVS early-boot or MCU-driven display bypass; consider dedicated video mux for ASIL-B if required |

---

## 9. Device-tree mapping (software hand-off)

Directory: `kernel_platform/msm-kernel/arch/arm64/boot/dts/akshay/` (mirrors `dts/alpine/`).

| File | Content |
|---|---|
| `sa6155p-icb-lc.dts` | `#include <arm64/vendor/qcom/sa6155p.dtsi>`, `#include "sa6155p-icb-lc.dtsi"`, `model = "Akshay ICB-LC SA6155P"`, `compatible = "akshay,icb-lc", "qcom,sa6155p"`, `qcom,msm-id = <377 0x0>, <380 0>`, `qcom,board-id = <0x010019 0>` (copy ADP-STAR ids until a custom board-id is fused) |
| `sa6155p-icb-lc.dtsi` | enable SE0/1/2/3/4/5/6/7 nodes; `gpio_keys`; `critical_pm`; `reserved_memory` (no modem, no SLPI: `/delete-node/`s as Alpine); USB0/1 modes; UFS tuning |
| `sa6155p-icb-lc-pinctrl.dtsi` | `&tlmm` pin states for every `*` GPIO (active/sleep), `can_int`, `can_rst`, `mcu_irq`, `tp_int`, `bt_en`, `usb_vbus_en/ovc`, `cam_rst/pwdn`, `dp_hpd` |
| `sa6155p-icb-lc-regulator.dtsi` | fixed regulators: `vreg_lcd_3v3`, `vreg_cam_3v3`, `vreg_eth`, enabled via `&ioexp_gpio` (TCA9539) |
| `sa6155p-icb-lc-display.dtsi` | `&dsi_ext_bridge_1080p` timings (1920×720), `sn65dsi84@2c` on `&qupv3_se1_i2c` with `ports{}` to `mdss_dsi0`; `&sde_dp { status = "ok"; qcom,dp-hpd-gpio = <&tlmm DP_HPD 0>; }` |
| `sa6155p-icb-lc-audio.dtsi` | `&snd_6155` (sm6150 sound card) `asoc-cpu` subset: `dai_mi2s0_rx/tx`, `dai_sec_tdm_rx_0`, USB audio; codec node `tlv320aic3106@18` on SE5; MCLK |
| `sa6155p-icb-lc-bt.dtsi` | `&bluetooth { qcom,bt-reset-gpio = <&tlmm BT_EN 0>; qcom,bt-vdd-io-supply = <&vreg_conn_1p8>; qcom,bt-chip-pwd-supply = <&vreg_conn_pa>; }`; `&qupv3_se7_4uart { status = "ok"; }` |
| `sa6155p-icb-lc-camera.dtsi` | `&cam_cci0 { qcom,cam-sensor@1 { compatible="qcom,cam-sensor"; adv7280 regs; csiphy-sd-index=<0>; gpios RST/PWDN; clocks MCLK0 24 MHz } }` |
| `Makefile`, `BUILD.bazel`, `platform_map.bzl` | add `sa6155p-icb-lc.dtb` to `sm6150_au` / `sa6155p` target list (copy Alpine's) |

Key node snippets:

```dts
/* CAN-FD on SE6, same INT as Qualcomm ADP-STAR */
&qupv3_se6_spi {
	status = "ok";
	can0: can@0 {
		compatible = "microchip,mcp2518fd";
		reg = <0>;
		spi-max-frequency = <10000000>;
		clocks = <&mcp2518_40m_clk>;
		interrupt-parent = <&tlmm>;
		interrupts = <40 IRQ_TYPE_LEVEL_LOW>;
		microchip,rx-int-gpios = <&tlmm 40 GPIO_ACTIVE_LOW>;
		pinctrl-names = "default", "sleep";
		pinctrl-0 = <&can_int_active>;
		pinctrl-1 = <&can_int_sleep>;
	};
};

/* Power MCU on SE2 (Alpine alap,ucom_rpc equivalent) */
&qupv3_se2_spi {
	status = "ok";
	pmcu@0 {
		compatible = "akshay,power-mcu";
		reg = <0>;
		spi-max-frequency = <5000000>;
		interrupt-parent = <&tlmm>;
		interrupts = <MCU_IRQ IRQ_TYPE_EDGE_RISING>;
		startup-gpio = <&tlmm MCU_STARTUP 0>;
	};
};

/* GNSS on SE4 */
&qupv3_se4_2uart { status = "ok"; qcom,auto-suspend-disable; };

/* Touch on SE3 */
&qupv3_se3_i2c {
	status = "ok";
	gt9271@5d {
		compatible = "goodix,gt9271";
		reg = <0x5d>;
		interrupt-parent = <&tlmm>;
		interrupts = <TP_INT IRQ_TYPE_EDGE_FALLING>;
		irq-gpios = <&tlmm TP_INT 0>;
		reset-gpios = <&tlmm TP_RST 0>;
		touchscreen-size-x = <1920>;
		touchscreen-size-y = <720>;
	};
};

/* System I2C on SE1 */
&qupv3_se1_i2c {
	status = "ok";
	ioexp_gpio: gpio@74 {
		compatible = "ti,tca9539";
		reg = <0x74>;
		gpio-controller;
		#gpio-cells = <2>;
	};
	sn65dsi84: bridge@2c {
		compatible = "ti,sn65dsi84";
		reg = <0x2c>;
		enable-gpios = <&ioexp_gpio 0 GPIO_ACTIVE_HIGH>;
	};
	lp8864: backlight@3b { compatible = "ti,lp8864"; reg = <0x3b>; };
	eeprom@50 { compatible = "atmel,24c02"; reg = <0x50>; read-only; };
};
```

Kernel config fragment `akshay_icb_lc.config` (added like `ODM_KERNEL_CONFIG_FRAG := alpine/alpine_icb8155.config`):
```
CONFIG_CAN=y
CONFIG_CAN_RAW=y
CONFIG_CAN_DEV=y
CONFIG_CAN_MCP251XFD=m
CONFIG_TOUCHSCREEN_GOODIX=m
CONFIG_DRM_TI_SN65DSI83=m
CONFIG_BACKLIGHT_LP8864=m
CONFIG_GPIO_PCA953X=m
CONFIG_VIDEO_ADV7180=m
CONFIG_EEPROM_AT24=m
CONFIG_KEYBOARD_GPIO=y
```

---

## 10. GAS hardware / security prerequisites
| Requirement | ICB-LC implementation |
|---|---|
| Secure boot | Blow SA6155P secure-boot fuses with OEM root-of-trust (QFPROM via `sec.dat`); XBL/TZ signed with OEM keys (`boot_6155`, `tz_6155`) |
| Verified boot (AVB 2.0) | Replace `external/avb/test/data/testkey_rsa2048.pem` used in `sm6150_au.mk` with OEM 4096-bit key stored in HSM; rollback index enabled |
| TEE / Keymint / Gatekeeper | QTEE (`tz_6155`), `keymint.mbn` from `tz_apps` ; RPMB on UFS (SoM) for rollback-protected storage |
| DRM | Widevine L1 (`vendor/widevine`), needs secure display path (`qcom,mdss-dsi` secure buffers) |
| Memory / storage | ≥ 4 GB / ≥ 64 GB |
| Audio | ≥ 2 mics for Assistant (J1 MIC1/MIC2) |
| Location | GNSS (NEO-M9N) + dead-reckoning optional (SPEED + gyro — add IAM-20680 on SE1 if needed) |
| Connectivity | Wi-Fi + BT 5.x (QCA6574AU); LTE via external TCU |
| Display | ≥ 720p, touch, ≥ 6" |
| Debug lock-down | USB1 debug port disabled in `user` builds (Alpine `alpine,debug-detector` pattern); JTAG fused off |

---

## 11. Bring-up checklist and risks

### 11.1 Bring-up order
1. AON domain: MCU flashes, measures B+/ACC, toggles `SOM_PWR_EN` — no SoM fitted.
2. Fit SoM; EDL via USB1 (`FORCE_USB_BOOT` jumper) → QFIL flash of `boot_6155/tz_6155/aop_6155` + Android (`PCAT -FLAVOR 6155` UFS image).
3. Debug UART SE0 → see XBL/UEFI/kernel log.
4. SE1 I²C scan (`i2cdetect`) → 0x2C/0x3B/0x50/0x74; bring up DSI84 → center display.
5. SE3 touch, SE6 CAN (`ip link set can0 up type can bitrate 500000 dbitrate 2000000 fd on; candump can0`).
6. SE2 MCU RPC, STR cycle, watchdog.
7. SE5 audio chain (tuner I²C, codec loopback, amp).
8. DP cluster, camera (`v4l2-ctl --list-devices`), GNSS (`cat /dev/ttyHS1` NMEA), BT/Wi-Fi firmware.
9. USB host enumeration, CDP current, AA/CarPlay session.
10. EMC pre-scan, thermal soak.

### 11.2 Risks
| Risk | Mitigation |
|---|---|
| Only 8 QUP SEs — any new serial device has no home | All low-speed control via TCA9539; keep second touch on SE3; DAB (if added) shares SE5 |
| SoM may not route DP0 / CSIPHY0 / RGMII to B2B | Confirm in SoM pin list before schematic; fallback: cluster via second SN65DSI84 is **impossible** (one DSI) → fallback is FPD-Link splitter or 2-port DSI→LVDS with dual output (DS90UB949 dual-view) |
| `*` GPIOs may be reserved (TZ/secure, boot straps) | Validate against SA6155P pin assignment spreadsheet |
| FMVSS 111 ≤ 2 s rear camera | EVS early-boot in `vendor_boot`, or MCU-controlled analog bypass to center display on cost-down |
| CarPlay/AA licensing lead time | Start MFi + Google AA receiver programs now; CP chip footprint on rev A |
| Cold-crank reset | Fit LM5122-Q1 pre-boost on rev A, decide DNP after ISO 16750-2 test |
| 40 MHz CAN crystal EMI near AM | Shield can over MCP2518FD, keep away from tuner |
