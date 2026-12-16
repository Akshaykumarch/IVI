# ICB-LC Carrier Board ("green board") — Pin Connection Design

> Target: low-cost AAOS IVI head unit on **Qualcomm SA6155P** (sm6150_au) System-on-Module + custom carrier PCB.
> Audience: engineers with no prior board-design documentation. This file tells you **what connects to what, pin by pin**, and why.
> Source of SoC pin facts: BSP device tree `kernel_platform/msm-kernel/arch/arm64/boot/dts/vendor/qcom/sm6150-pinctrl.dtsi`, `sm6150-qupv3.dtsi`, `sa6155-adp-common.dtsi` (Qualcomm ADP-STAR reference board) and `dts/alpine/sa8155p-alpine*.dtsi` (Alpine/Honda production ICB). Chip-side pin names are from the public datasheets of the parts named below — **always re-check against the exact part number you buy**.

---

## 0. How to read this document

- **SoC pin = "GPIO_nn"**. Qualcomm exposes general-purpose pins as TLMM GPIO numbers (GPIO_0 … GPIO_122 on SA6155P). The SoM vendor's connector pinout lists them with the same names, so you can route directly from this document to the SoM connector table. The physical BGA ball numbers of the SA6155P are Qualcomm-NDA; you do **not** need them when using a SoM.
- **"SEn" = QUP Serial Engine n**. SA6155P has **8** of them (SE0–SE7). Each SE can be *one* of I²C / SPI / UART, chosen by software (device tree). That is the scarcest resource on this chip — the whole design is organised around it.
- `★` = pin assignment copied from the Qualcomm reference board (safe). `*` = free GPIO I chose; any other free GPIO works, just keep it consistent with the device tree.
- Voltage levels: **all SA6155P GPIOs are 1.8 V**. Anything that is 3.3 V (most automotive ICs, CAN transceiver logic, touch panels) needs a level shifter. Every table says which.

---

## 1. What a carrier board is (the "green board")

```
   +---------------------------------------------------------------------------+
   |  GREEN BOARD (ICB-LC carrier)        ┌──────────────────────────┐          |
   |                                      │  SA6155P SoM             │          |
   |  12 V car power ─► power stage ─────►│  (CPU, RAM, UFS/eMMC,    │          |
   |                                      │   PMIC, WLAN/BT module*) │          |
   |  Power MCU (S32K144) ◄── SPI ───────►│                          │          |
   |  CAN-FD controller   ◄── SPI ───────►│  exposes: 8x QUP SE,     │          |
   |  Tuner/Codec/Amp     ◄── I2C+I2S ───►│  DSI, DP, CSI, I2S, USB, │          |
   |  Touch               ◄── I2C ───────►│  SDIO, GPIO (1.8 V)      │          |
   |  GNSS                ◄── UART ──────►│                          │          |
   |  BT HCI              ◄── UART ──────►│                          │          |
   |  Center display      ◄── DSI→LVDS ──►│                          │          |
   |  Cluster display     ◄── DP→eDP ────►│                          │          |
   |  Rear camera         ──► CVBS→CSI ──►│                          │          |
   |  USB x2              ◄── USB0 ──────►└──────────────────────────┘          |
   +---------------------------------------------------------------------------+
```

The SoM contains everything hard (SoC, DDR, storage, PMICs, high-speed routing). The carrier only has to do **power, connectors and slow/medium-speed peripherals** — which is why this approach is feasible for a small team.

*Some SoMs include WLAN/BT on-module (then skip §8); check the SoM datasheet.*

---

## 2. SoM options (buy, don't design)

| SoM | SoC | RAM/Storage | Exposes | Notes |
|---|---|---|---|---|
| Thundercomm **TurboX C6155P** | SA6155P | 4 GB LPDDR4X / 64 GB UFS | DSI, DP, 3×CSI, USB3+USB2, SDC2, PCIe, 8×QUP, I2S, EMAC | AEC-Q100 Grade 3, Qualcomm BSP support — recommended |
| Lantronix **Open-Q 6155P** SOM | SA6155P | 4 GB / 64 GB | same | Mezzanine connector pinout is public in their dev-kit docs |
| Qualcomm **ADP-STAR 6155P** (dev kit) | SA6155P | — | — | Not a SoM; use for software bring-up while the carrier is being made |

Minimum for GAS: ≥ 4 GB RAM, UFS/eMMC ≥ 32 GB, secure-boot capable PMIC/fuses (all SoMs above qualify).

---

## 3. Master pin allocation (the one table to route from)

### 3.1 QUP serial engines (verified from `sm6150-pinctrl.dtsi`)

| SE | Mode chosen | SoC pins (GPIO) | Connected device(s) | Level |
|---|---|---|---|---|
| **SE0** | 2-wire UART ★ | GPIO_16 = TX, GPIO_17 = RX | Debug console header (ttyMSM0) | 1.8 V → FTDI cable set to 1.8 V, or level shifter |
| **SE1** | I²C ★ | GPIO_4 = SDA, GPIO_5 = SCL | "System I²C": SN65DSI84 (0x2C), TCA9539 IO-expander (0x74), LP8864-Q1 backlight (0x3B), 24AA02 EEPROM (0x50), Apple MFi CP (0x10) | 1.8 V bus; 3.3 V parts via PCA9306 |
| **SE2** | SPI ★ | GPIO_0 = MISO, GPIO_1 = MOSI, GPIO_2 = SCLK, GPIO_3 = CS0 | **Power MCU S32K144** (SPI slave) | 1.8 V ↔ 3.3 V via TXS0104E (or run S32K at 1.8 V? no — S32K144 min 2.7 V → shifter required) |
| **SE3** | I²C ★ | GPIO_18 = SDA, GPIO_19 = SCL | Center touch controller Goodix GT9271 (0x5D/0x14) | 1.8 V bus; GT9271 VDDIO=1.8 V OK |
| **SE4** | 2-wire UART ★ | GPIO_22 = TX, GPIO_23 = RX | GNSS u-blox NEO-M9N (UART1) | 1.8 V? NEO-M9N IO is 3.3 V → shifter |
| **SE5** | I²C ★ | GPIO_14 = SDA, GPIO_15 = SCL | "Audio I²C": TEF6686 tuner (0x64), TLV320AIC3104 codec (0x18), TDA7802 amp (0x6C) | 3.3 V bus via PCA9306 |
| **SE6** | SPI ★ | GPIO_6 = MISO, GPIO_7 = MOSI, GPIO_8 = SCLK, GPIO_9 = CS0 | **MCP2518FD CAN-FD controller** (ADP uses this SE for CAN) | 1.8 V (MCP2518FD VDD 2.7–5.5 V → run at 3.3 V with TXS0104E; or use MCP2518FD at 3.3 V with 1.8 V-tolerant shifter) |
| **SE7** | 4-wire HS UART ★ | GPIO_10 = CTS, GPIO_11 = RTS, GPIO_12 = TX, GPIO_13 = RX (wake) | Bluetooth HCI (QCA6574AU / on-SoM BT) | 1.8 V (QCA parts are 1.8 V) |

### 3.2 Dedicated (non-QUP) interfaces

| Function | SoC signals (GPIO / dedicated) | Connected device | Notes |
|---|---|---|---|
| **DSI0** (center display) | DSI0_CLK±, DSI0_D0–D3± (dedicated balls on SoM conn.), DSI reset = GPIO_91 ★, TE = GPIO_90 (unused in video mode) | TI **SN65DSI84** DSI→dual-LVDS bridge → 1920×720 LVDS panel | 4-lane DSI, 1 Gbps/lane fine for 1920×720@60 |
| **DP0** (cluster display) | DP0_ML0–3±, AUX±, HPD = GPIO_103 ★ (`debug_hot`), DP_SWITCH = GPIO_49 ★, DP_CONN_EN = GPIO_44 ★ | eDP 1920×720 panel directly (or CH7511B eDP→LVDS) | **Conflict:** GPIO_103/104/91 are shared with EMAC RGMII (§3.4). Choose DP **or** Ethernet. |
| **CSI0 / CCI0** (rear camera) | CSI0_CLK±, CSI0_D0± (1 lane), CCI0 I²C: GPIO_32 = SCL, GPIO_33 = SDA ★, MCLK0 = GPIO_28 ★, CAM_RST = GPIO_47 ★, CAM_PWDN = GPIO_45 * | ADI **ADV7280-M** CVBS→MIPI-CSI-2 decoder (Alpine uses ADV7282) | Camera analog in via Fakra; 24 MHz from MCLK0 or local crystal (ADV7280-M wants 28.636 MHz crystal — use crystal, leave MCLK0 unused) |
| **Audio PRI MI2S** (codec) | GPIO_108 = SCK, GPIO_109 = WS, GPIO_110 = DATA0 (out), GPIO_111 = DATA1 (in) ★ (`mi2s_1`) | TLV320AIC3104 (BCLK, WCLK, DIN, DOUT) | SoC is I²S master |
| **Audio TER MI2S** (amp / tuner digital) | GPIO_115 = SCK, GPIO_116 = WS, GPIO_117 = DATA0, GPIO_118 = DATA1 ★ (`ter_mi2s`) | TDA7802 I²S in (4-ch TDM) + TEF6686 I²S out | TDM-8 if amp supports |
| **Audio MCLK** | GPIO_122 = MCLK2 ★ | codec MCLK (12.288 MHz) | |
| **HS1 MI2S** (optional, BT PCM/ mic) | GPIO_24–27 ★ | spare | leave as test points |
| **USB0** (SuperSpeed host) | USB0_DP/DM, SS TX/RX (dedicated), VBUS_EN = GPIO_105 *, OVC = GPIO_106 * | USB2514B 4-port hub → 2× Type-A (AA/CarPlay + media) | TPS2553-Q1 per port |
| **USB1** (HS) | USB1_DP/DM | Micro-B / pogo pads, ADB & EDL | ID pin to GND for host-less device mode |
| **SDC2 (SDIO)** | SDC2_CLK, CMD, DATA0–3 (dedicated), WLAN_EN = GPIO_98 ★ | WLAN QCA6574AU (if not on SoM) | SDIO 3.0; no micro-SD slot possible then |
| **EMAC RGMII** (optional, DNP) | TXD0–3 = GPIO_96,95,94,93; TXC = GPIO_92; TX_CTL = GPIO_97; RXD0–3 = GPIO_83,82,81,103; RXC = GPIO_102; RX_CTL = GPIO_112; MDC = GPIO_113; MDIO = GPIO_114; PHY_INT = GPIO_121; PHY_RST = GPIO_104; PPS = GPIO_91 ★ | NXP TJA1101 100BASE-T1 PHY | **Mutually exclusive with DP (GPIO_103/104) and DSI reset (GPIO_91)**. Not populated in the low-cost build. |
| **PCIe0** (alt WLAN) | CLKREQ = GPIO_90, PERST = GPIO_101, WAKE = GPIO_100 ★ | QCA6696 M.2 (alternative to SDIO WLAN) | not used by default |
| **Touch GPIOs** | TS_INT = GPIO_89, TS_RST = GPIO_88 ★ | GT9271 INT / RESET | |
| **Backlight PWM** | PM6155 LPG/PWM out (PMIC GPIO on SoM conn.) → LP8864-Q1 PWM in | | or I²C-only brightness |

### 3.3 GPIO usage for the power MCU & discrete signals (our choices, `*`)

| Signal | SoC GPIO | Direction | Purpose (mirrors Alpine `ucom_rpc` / `critical_pm`) |
|---|---|---|---|
| MCU_IRQ | GPIO_40 * | MCU → SoC | "message pending" interrupt for SPI RPC (Alpine: gpio157). *Note: ADP used 40 for CAN INT; we move CAN INT to 41.* |
| MCU_STARTUP / SoC_BOOT_OK | GPIO_3 is CS0 — so use GPIO_42 * | SoC → MCU | SoC tells MCU "Android up" (Alpine: startup-gpio 3) |
| CAN_INT | GPIO_41 * | MCP2518FD INT → SoC | level-low interrupt (Alpine gpio153) |
| CAN_RST | GPIO_43 * | SoC → MCP2518FD nRESET | |
| CRITICAL_PWR (battery dropping) | GPIO_84 * | MCU → SoC | Alpine `critical-gpio` 155 — flush & prepare for power loss |
| LOWVOL | GPIO_85 * | MCU → SoC | Alpine `lowvol-gpio` 160 |
| SoC_STR_RDY (suspend-to-RAM ready) | GPIO_86 * | SoC → MCU | tells MCU it may cut non-AON rails |
| KEY_HOME (hardkey via MCU or direct) | GPIO_50 * | in | `gpio-keys` (Alpine gpio56) |
| REVERSE_GEAR (fast path for camera) | GPIO_73 * | in (from MCU level-shifted) | EVS early-camera trigger; also comes via CAN |
| ILLUMINATION | GPIO_74 * | in | dimming |
| BT_EN | GPIO_87 * | out | BT module enable (if external module) |
| GNSS_RST | via IO-expander P00 | out | |
| GNSS_PPS | GPIO_100 * (if PCIe unused) | in | timepulse |
| USB_VBUS_EN / OVC | GPIO_105 / GPIO_106 * | out / in | hub power switch |
| LCD_BL_EN | IO-expander P01 | out | |
| LCD_PWR_EN | IO-expander P02 | out | 3.3 V panel rail |
| LVDS_BRIDGE_EN | IO-expander P03 | out | SN65DSI84 EN |
| AMP_STBY / AMP_MUTE | IO-expander P04 / P05 | out | |
| TUNER_RST | IO-expander P06 | out | |
| CAM_PWR_EN | IO-expander P07 | out | |
| BOARD_ID[2:0] | IO-expander P10–P12 | in | strap resistors, board revision |
| EDL / USB_BOOT strap | on SoM (FORCE_USB_BOOT) → test pad + button | in | recovery (QFIL) |

Remaining free GPIOs for later (verified unused in reference DT): 20, 21 (if SE4 is UART only), 36–39, 46, 48, 99, 107, 119, 120.

---

## 4. Power architecture

```
 B+ (12 V, 6–16 V op, 24 V jump-start 60 s, ISO 7637 pulses)
  │
  ├─ F1 5 A ── TVS SMBJ33A ── reverse-polarity P-FET (SQJ457EP + LM74700-Q1 ideal-diode ctrl)
  │
  ├──► ALWAYS-ON domain (≤ 1 mA sleep)
  │      LDO TPS7A16-Q1 (12 V → 3.3 V_AON): S32K144 MCU, TJA1043 CAN xcvr (wake), RTC backup
  │
  └──► SWITCHED domain (MCU-controlled high-side TPS1H100-Q1 "SYS_EN")
         ├─ Pre-boost/buck LM5122-Q1 → 9 V_SYS (keeps system alive during cold-crank dips to 6 V)
         ├─ Buck LM61460-Q1  9 V → 5V0  (SoM VIN per SoM spec, USB hub, amp logic)
         ├─ Buck TPS62913-Q1 5V0 → 3V3  (bridges, tuner, codec, GNSS, touch, CAN controller)
         ├─ LDO TLV75518-Q1  3V3 → 1V8_IO (level-shifter B-side only; SoM provides its own 1V8)
         ├─ Boost TPS61178-Q1 → 12 V_AMP (or direct B+ to TDA7802 via its own filter)
         ├─ LDO for display panel 3V3_LCD (switched via IO-exp)
         └─ 5V_CAM (camera power, switched, 500 mA fuse TPS2553-Q1)
```

Power MCU responsibilities (S32K144, 100-pin LQFP, AEC-Q100): read ACC/IGN (resistor divider + Schmitt, 12 V → 3.3 V), CAN wake (TJA1043 INH/WAKE), battery ADC, sequence `SYS_EN` → wait SoM `PMIC_PON_OK`/`RESOUT` → pulse SoM `KPDPWR_N` 1 s; watchdog SoM via SPI heartbeat; drive `CRITICAL_PWR`/`LOWVOL`; read hardkeys/encoder; expose all vehicle discretes to SoC over SPI frames (same role as Alpine "uCOM").

### 4.1 SoM power/control pins to wire (names per SoM datasheet; equivalents on all PM6155 SoMs)

| SoM pin | Connect to | Why |
|---|---|---|
| VIN (5 V or 3.8 V per SoM) | 5V0 rail, ≥ 4 A, bulk 2×100 µF | main supply |
| KPDPWR_N | S32K144 GPIO (open-drain, 1.8 V tolerant via BSS138) | power-on button emulation |
| RESIN_N | S32K144 GPIO | hard reset |
| PS_HOLD / PON_OK (if exposed) | S32K144 input | SoC alive indication |
| FORCE_USB_BOOT / EDL | test pad + push button to 1.8 V | emergency download |
| USB1_DP/DM | micro-B | ADB/EDL |
| SLEEP_CLK / RTC_XTAL | on SoM | — |
| 1V8_OUT (if provided) | reference for level shifters A-side | do not load > spec |

---

## 5. Chip-by-chip connection tables

Pin names are the datasheet names; numbers in brackets are for the package stated. Re-verify before layout.

### 5.1 CAN-FD — Microchip **MCP2518FD** (14-SOIC) + NXP **TJA1051T/3** (8-SOIC)

| MCP2518FD pin | Connect to |
|---|---|
| VDD (14) | 3V3 + 100 nF |
| VSS (7) | GND |
| SCK (12) | GPIO_8 via TXS0104E ch1 |
| SDI (11) | GPIO_7 via TXS0104E ch2 |
| SDO (10) | GPIO_6 via TXS0104E ch3 |
| nCS (9) | GPIO_9 via TXS0104E ch4 |
| INT (13) | GPIO_41 (through shifter or 1.8 V-side pull-up — INT is open-drain, pull-up to 1V8_IO 10 k) |
| INT0/GPIO0 (8), INT1/GPIO1 (4) | NC (test points) |
| OSC1 (6) / OSC2 (5) | 40 MHz crystal + 2×18 pF (ADP uses 40 MHz) |
| CLKO/SOF (3) | NC |
| TXCAN (1) | TJA1051 TXD (1) |
| RXCAN (2) | TJA1051 RXD (4) |

| TJA1051T/3 pin | Connect to |
|---|---|
| TXD (1) | MCP2518FD TXCAN |
| GND (2) | GND |
| VCC (3) | 5V0 (transceiver) |
| RXD (4) | MCP2518FD RXCAN |
| VIO (5) | 3V3 (logic level reference) |
| CANL (6) / CANH (7) | Vehicle connector CAN1_L / CAN1_H via common-mode choke ACT45B-101, split termination 2×60.4 Ω + 4.7 nF (DNP — terminate only at bus ends), TVS PESD2CAN |
| S (8) | GND (high-speed mode) or MCU GPIO for silent |

MCU CAN (wake-capable): S32K144 CAN0 TX/RX → **TJA1043** (STB/EN from MCU, INH → AON LDO enable, WAKE pin to vehicle). Both transceivers sit on the same CAN1 bus (allowed).

### 5.2 Center display — TI **SN65DSI84** (64-TQFP) DSI → dual-LVDS

| SN65DSI84 pin group | Connect to |
|---|---|
| DA0P/N…DA3P/N, DACP/N | SoM DSI0 lanes 0–3 + CLK (100 Ω diff, length-match ±5 mil) |
| A_Y0P/N…A_Y3P/N, A_CLKP/N | LVDS channel A → panel connector (odd pixels) |
| B_Y0P/N…B_Y3P/N, B_CLKP/N | LVDS channel B → panel (even pixels) — needed for 1920×720 |
| SCL / SDA | SE1 GPIO_5 / GPIO_4 (1.8 V, ADDR pin → GND = 0x2C) |
| EN | IO-expander P03 (or GPIO_91 DSI reset) |
| IRQ | NC or GPIO_46 * |
| VCC (1.8 V), VCORE (1.1 V from internal LDO cap), VCCIO | 1V8_IO; VCCIO = 1.8 V so I²C is native 1.8 V |
| REFCLK | NC (uses DSI clock) |

Panel connector (I-PEX 20453-030T, 30-pin LVDS, typical 1920×720 12.3″ or 1280×720 9″): pins VLED+/−, VCC 3V3_LCD, GND, RXA0–3±/RXACLK±, RXB0–3±/RXBCLK±, BL_EN (IO-exp P01), BL_PWM (PMIC LPG), LVDS_SEL/6-8 bit straps. Backlight driver **LP8864-Q1** (I²C 0x3B on SE1, PWM in from PMIC LPG, 4 strings).

### 5.3 Cluster display — DP0 → eDP panel

| SoM DP pin | Connect to |
|---|---|
| DP0_ML0P/N … ML3P/N (4 lanes, HBR) | eDP connector lanes 0–3 (AC-coupled 100 nF on carrier if SoM does not) |
| DP0_AUXP/N | eDP AUX± |
| HPD = GPIO_103 | eDP HPD (3.3 V panel → divider or TXS0102 to 1.8 V) |
| GPIO_49 (DP_SWITCH), GPIO_44 (DP_CONN_EN) | panel power enable / mux enable (or NC) |
| 3V3_LCD2, BL via second LP8864 string | eDP panel power |

If only LVDS cluster panels are available, add **Chrontel CH7511B** eDP→LVDS (I²C on SE1, 0x76).

### 5.4 Touch — Goodix **GT9271** (on panel FPC)

| GT9271 | Connect to |
|---|---|
| SDA / SCL | SE3 GPIO_18 / GPIO_19, pull-ups 2.2 k to 1V8 |
| INT | GPIO_89 ★ |
| RESET | GPIO_88 ★ |
| AVDD 3.3 V, VDDIO 1.8 V | 3V3 / 1V8_IO |

### 5.5 Rear camera — ADI **ADV7280-M** (CVBS → MIPI-CSI-2, 32-LFCSP)

| ADV7280-M | Connect to |
|---|---|
| AIN1 | Fakra camera input via 75 Ω, AC-coupled 0.1 µF, clamp |
| CSI_CLK±, CSI_D0± | SoM CSI0 CLK, D0 (1 lane) |
| SCL / SDA | CCI0 GPIO_32 / GPIO_33 ★ (1.8 V, ALSB pin selects 0x20/0x21 7-bit) |
| RESET_N | GPIO_47 ★ |
| PWRDWN_N | GPIO_45 * |
| XTALP/XTALN | 28.63636 MHz crystal |
| DVDD 1.8 V, DVDDIO 1.8 V, PVDD 1.8 V, AVDD 1.8 V | 1V8 (filtered) |
| INTRQ | GPIO_43 * (optional) |

Camera power 5V_CAM (or 12 V per camera) switched by TPS2553-Q1 enabled from IO-exp P07.

### 5.6 Audio — **TEF6686** tuner, **TLV320AIC3104** codec, **TDA7802** 4×45 W amp

| Signal | TEF6686 (I²C 0x64) | TLV320AIC3104 (0x18) | TDA7802 (0x6C) |
|---|---|---|---|
| I²C | SE5 (3.3 V via PCA9306) | SE5 | SE5 |
| I²S / TDM | DAC I²S out → TER MI2S DATA1 (GPIO_118) in; BCK/WS slave to GPIO_115/116 | BCLK ← GPIO_108, WCLK ← GPIO_109, DIN ← GPIO_110, DOUT → GPIO_111; MCLK ← GPIO_122 | TDM in ← GPIO_117 (DATA0), BCK/WS ← GPIO_115/116 |
| Analog | FM/AM antenna in via Fakra, active antenna phantom 8.5 V (TPS7A47 + 100 mA fuse); audio out to codec LINE-IN (analog fallback) | MIC1L/R ← 2× mic inputs (bias 2.5 V), HPOUT/LINEOUT → AUX | OUT1–4 → 4× speaker pairs (vehicle connector), VCC 12 V from B+ via 10 mH/2200 µF |
| Control | TUNER_RST ← IO-exp P06 | RESET ← IO-exp (or GPIO_119 *) | STBY ← IO-exp P04, MUTE ← IO-exp P05, DIAG → GPIO_120 * |
| Clock | 9.216 MHz crystal | MCLK 12.288 MHz from GPIO_122 | — |

SoC is I²S master on both ports; codec = DAC/ADC for mics, BT call path through codec LINE/analog or over HS1 MI2S (GPIO_24–27) as digital PCM to the BT module if needed.

### 5.7 GNSS — u-blox **NEO-M9N**

| NEO-M9N | Connect to |
|---|---|
| TXD → | GPIO_23 (SE4 RX) via TXS0102 (3.3→1.8) |
| RXD ← | GPIO_22 (SE4 TX) via TXS0102 |
| TIMEPULSE | GPIO_100 * |
| RESET_N | IO-exp P00 |
| VCC 3V3, V_BCKP | 3V3, 3V3_AON (hot-start) |
| RF_IN | Fakra (code C/blue) via SAW + LNA bias 3.3 V (NEO-M9N V_ANT) |

### 5.8 Power MCU — NXP **S32K144** (100-LQFP) ↔ SoC SPI (SE2)

| S32K144 | Connect to |
|---|---|
| LPSPI0_SCK / SIN / SOUT / PCS0 | GPIO_2 / GPIO_1 / GPIO_0 / GPIO_3 via TXS0104E (S32K at 3.3 V) — MCU is SPI **slave** |
| PTx (MCU_IRQ out) | GPIO_40 via shifter |
| PTx (SOC_BOOT_OK in) | GPIO_42 via shifter |
| PTx (CRITICAL_PWR out) / (LOWVOL out) | GPIO_84 / GPIO_85 |
| PTx (STR_RDY in) | GPIO_86 |
| CAN0_TX/RX | TJA1043 |
| ADC0_SE0 (BATT_SENSE), ADC (ACC), ADC (IGN) | 12 V dividers 47 k/10 k + 10 nF |
| GPIO outputs | SYS_EN (TPS1H100-Q1), KPDPWR_N, RESIN_N, AMP_STBY backup, status LED |
| GPIO inputs | REVERSE, PARK_BRAKE, ILL, SPEED_PULSE (via opto/comparator), HARDKEYS ×6, ENCODER A/B |
| SWD (SWDIO/SWCLK/RESET) | 10-pin Cortex debug header |
| LPUART0 | debug header (3.3 V) |

### 5.9 USB

| Part | Pins |
|---|---|
| **USB2514B** hub (36-QFN) | USB_DP/DM ← SoM USB0 DP/DM (USB 2.0 only is enough for AA/CarPlay); DP1/DM1 → Type-A #1, DP2/DM2 → Type-A #2; CFG straps default; 24 MHz crystal; RESET_N ← IO-exp or 10 k/100 nF RC |
| **TPS2553-Q1** ×2 | IN 5V0, OUT → Type-A VBUS, EN ← GPIO_105, FAULT → GPIO_106 (wired-OR, 10 k pull-up) |
| ESD | TPD2E2U06 on each D+/D− pair |
| If SuperSpeed needed | route SoM SS TX/RX directly to one Type-A 3.0 (bypass hub) |

### 5.10 Bluetooth / WLAN (if external) — **QCA6574AU** module (e.g. Laird/Murata)

| Module pin | Connect to |
|---|---|
| BT_UART TX/RX/CTS/RTS | GPIO_13 / GPIO_12 / GPIO_11 / GPIO_10 (SE7) |
| BT_EN | GPIO_87 * |
| WLAN SDIO CLK/CMD/D0–3 | SoM SDC2 |
| WLAN_EN | GPIO_98 ★ |
| SLEEP_CLK 32.768 kHz | from SoM `SLEEP_CLK` out |
| VIO 1.8 V, VBAT 3.3 V | 1V8 / 3V3 (PM6155 GPIO1/6 drive `vreg_conn_1p8`/`vreg_conn_pa` enables in QC DT — wire module LDO enables to those PMIC GPIOs if exposed) |
| Antennas | 2× u.FL (WLAN/BT shared or separate) |

### 5.11 IO-expander — TI **TCA9539** (24-pin, 16 GPIO)

SE1 SDA/SCL (1.8 V), A0/A1 → GND (0x74), INT → GPIO_48 *, RESET → 1V8. Port map: P00 GNSS_RST, P01 LCD_BL_EN, P02 LCD_PWR_EN, P03 LVDS_BRIDGE_EN, P04 AMP_STBY, P05 AMP_MUTE, P06 TUNER_RST, P07 CAM_PWR_EN, P10–P12 BOARD_ID, P13 USB_HUB_RST, P14 MFI_RST, P15–P17 spare.

### 5.12 Board ID EEPROM — Microchip **24AA02E48** (0x50 on SE1): stores board rev, serial, factory MAC (replaces Alpine `odm_info` nvmem).

### 5.13 Apple CarPlay auth — **Apple MFi CP 3.0 (2.0C)** chip on SE1 @0x10, RST ← IO-exp P14. *Only after MFi licence; leave footprint DNP.*

---

## 6. Connectors

### 6.1 Vehicle main connector (e.g. Molex 34-pin automotive, or standard ISO 10487 A+B)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| A1 | B+ 12 V (fused 5 A) | B1 | SPK FL+ |
| A2 | GND (power) | B2 | SPK FL− |
| A3 | ACC | B3 | SPK FR+ |
| A4 | IGN | B4 | SPK FR− |
| A5 | ILLUMINATION | B5 | SPK RL+ |
| A6 | REVERSE | B6 | SPK RL− |
| A7 | PARK_BRAKE | B7 | SPK RR+ |
| A8 | SPEED_PULSE | B8 | SPK RR− |
| A9 | CAN1_H | B9 | MIC1+ |
| A10 | CAN1_L | B10 | MIC1− / shield |
| A11 | CAN2_H (optional body CAN, MCU TJA1043 #2) | B11 | MIC2+ |
| A12 | CAN2_L | B12 | MIC2− |
| A13 | ANT_PWR (8.5 V) | B13 | AUX_L |
| A14 | HARDKEY_ADC (resistive ladder, to MCU ADC) | B14 | AUX_R |
| A15 | GND (signal) | B15 | AUX_GND |

### 6.2 Others
- **Center LVDS**: I-PEX 20453-030T-11 (30-pin).  **Cluster eDP**: I-PEX 20455-030E (30-pin eDP).
- **Fakra**: GNSS (code C blue), AM/FM (code A black or D bordeaux), Camera (code Z neutral).
- **USB**: 2× Type-A vertical (USB 2.0/3.0), 1× micro-B (debug/EDL).
- **u.FL** ×2 BT/WLAN.
- **Debug**: 1×6 2.54 mm UART (1.8 V: GND, TX, RX, NC, NC, 1V8), 2×5 1.27 mm SWD for MCU, 2-pin EDL jumper.
- **Microphones**: internal 2-pin JST-SH ×2 if cabin mics mount on the unit.

---

## 7. Level-shifter / pull-up summary

| Bus | SoC side | Peripheral side | Shifter |
|---|---|---|---|
| SE1 I²C | 1.8 V, 2.2 kΩ pull-ups | SN65DSI84/TCA9539/EEPROM at 1.8 V; LP8864/MFi at 3.3 V | PCA9306 for the 3.3 V branch |
| SE2 SPI (MCU) | 1.8 V | 3.3 V | TXS0104E (push-pull, 4 ch) |
| SE3 I²C (touch) | 1.8 V | 1.8 V (GT9271 VDDIO) | none |
| SE4 UART (GNSS) | 1.8 V | 3.3 V | TXS0102 |
| SE5 I²C (audio) | 1.8 V | 3.3 V | PCA9306, 2.2 kΩ on 3.3 V side |
| SE6 SPI (CAN) | 1.8 V | 3.3 V | TXS0104E |
| SE7 UART (BT) | 1.8 V | 1.8 V | none |
| I²S (codec/amp/tuner) | 1.8 V | TLV320AIC3104 IOVDD=1.8 V OK; TDA7802/TEF6686 are 3.3 V | 74AVC4T245 ×1 (TER MI2S) |
| HPD (eDP) | 1.8 V | 3.3 V | TXS0102 or divider |
| CSI/DSI/DP/USB/SDIO | differential / native | — | none |

---

## 8. PCB design rules (minimum)

- 6-layer, 1.6 mm, stack-up SIG–GND–SIG–PWR–GND–SIG. Impedances: 100 Ω diff for DSI/LVDS/DP/CSI/USB SS, 90 Ω diff USB 2.0, 50 Ω single-ended RGMII/SDIO, 120 Ω diff CAN.
- Length matching: DSI/CSI/DP intra-pair ±5 mil, inter-pair ±25 mil; LVDS intra ±10 mil; USB2 ±50 mil; RGMII TX group and RX group ±100 mil each; SDIO ±100 mil.
- Keep SoM connector → DSI84 trace ≤ 100 mm; DSI84 → LVDS connector ≤ 150 mm.
- CAN: common-mode choke, TVS, 120 Ω split termination footprint (DNP by default), keep H/L tightly coupled.
- Thermals: SoM dissipates ~6–8 W; mount SoM shield/heatsink to die-cast chassis with gap pad; keep TDA7802 on its own heatsink tab to chassis.
- EMC: π-filters on every vehicle-harness pin, ferrites on USB VBUS, shield can over SoM RF/WLAN area, ground stitching vias every 5 mm along board edge.
- ESD on all external pins (TPD4E05U06 for USB, PESD1CAN for CAN, PESD3V3L1BA on analog inputs).
- Test points on every SE signal, I²S, resets, and power rails.
- Environmental: automotive Grade 3 (−40…+85 °C) parts everywhere; Grade 2 (−40…+105 °C) for power stage and amp.

---

## 9. Device-tree mapping (what the software team writes from this document)

Create `msm-kernel/arch/arm64/boot/dts/akshay/sa6155p-icb-lc.dts` including `sa6155p.dtsi` + `sa6155-adp-common.dtsi` and override:

```dts
/* SE6 SPI -> MCP2518FD (replaces ADP's mpc5746c) */
&qupv3_se6_spi {
    status = "ok";
    /delete-node/ can-controller@0;
    can0: can@0 {
        compatible = "microchip,mcp2518fd";
        reg = <0>;
        spi-max-frequency = <10000000>;
        clocks = <&mcp_clk_40m>;
        interrupt-parent = <&tlmm>;
        interrupts = <41 IRQ_TYPE_LEVEL_LOW>;
        microchip,rx-int-gpios = <&tlmm 43 GPIO_ACTIVE_LOW>;
        vdd-supply = <&vreg_3p3>; xceiver-supply = <&vreg_5p0>;
    };
};

/* SE2 SPI -> power MCU */
&qupv3_se2_spi { status = "ok";
    pmcu@0 { compatible = "akshay,power-mcu"; reg = <0>; spi-max-frequency = <5000000>;
             interrupt-parent = <&tlmm>; interrupts = <40 IRQ_TYPE_EDGE_RISING>;
             boot-ok-gpios = <&tlmm 42 GPIO_ACTIVE_HIGH>;
             critical-gpios = <&tlmm 84 GPIO_ACTIVE_HIGH>; lowvol-gpios = <&tlmm 85 GPIO_ACTIVE_HIGH>;
             str-ready-gpios = <&tlmm 86 GPIO_ACTIVE_HIGH>; };
};

/* SE1 I2C system bus */
&qupv3_se1_i2c { status = "ok";
    dsi84: bridge@2c { compatible = "ti,sn65dsi84"; reg = <0x2c>; enable-gpios = <&ioexp 3 GPIO_ACTIVE_HIGH>; /* ports: DSI0 in, LVDS out */ };
    ioexp: gpio@74 { compatible = "ti,tca9539"; reg = <0x74>; gpio-controller; #gpio-cells = <2>;
                     interrupt-parent = <&tlmm>; interrupts = <48 IRQ_TYPE_LEVEL_LOW>; };
    bl: backlight@3b { compatible = "ti,lp8864"; reg = <0x3b>; enable-gpios = <&ioexp 1 GPIO_ACTIVE_HIGH>; };
    eeprom@50 { compatible = "atmel,24c02"; reg = <0x50>; };
};

/* SE3 I2C touch */
&qupv3_se3_i2c { status = "ok";
    touch@5d { compatible = "goodix,gt9271"; reg = <0x5d>;
               interrupt-parent = <&tlmm>; interrupts = <89 IRQ_TYPE_EDGE_FALLING>;
               irq-gpios = <&tlmm 89 0>; reset-gpios = <&tlmm 88 0>; };
};

/* SE5 I2C audio (codec/amp/tuner are driven from user-space HALs; keep as generic i2c-dev or add drivers) */
&qupv3_se5_i2c { status = "ok"; };

/* SE4 GNSS UART, SE7 BT UART */
&qupv3_se4_2uart { status = "ok"; };
&qupv3_se7_4uart { status = "ok"; };

/* Keys & discretes */
&soc { gpio_keys { compatible = "gpio-keys";
        home { label = "home"; gpios = <&tlmm 50 GPIO_ACTIVE_LOW>; linux,code = <KEY_HOME>; wakeup-source; }; }; };

/* EMAC not populated */
&ethqos_hw { status = "disabled"; };
```

Plus `sa6155p-icb-lc-pinctrl.dtsi` with `active/sleep` states for GPIO_40–43, 84–87, 50, 73, 74, 100, 105, 106 (copy the pattern from `sm6150-pinctrl.dtsi`), and `sa6155p-icb-lc-display.dtsi` with the 1920×720 timing block copied from `sa8155p-alpine-display.dtsi` (`timing@0`).

---

## 10. Known conflicts & decisions

| Conflict | Decision |
|---|---|
| GPIO_103/104/91 shared by RGMII and DP/DSI-reset | **Use DP for cluster, do not populate Ethernet** (automotive Ethernet can be added later via USB-ETH or a PCIe NIC) |
| GPIO_40 used by ADP for CAN INT | Moved CAN INT to GPIO_41, MCU IRQ on GPIO_40 (either is fine, just one owner) |
| SDC2 = WLAN SDIO | No micro-SD slot (AAOS product is `nosdcard` anyway) |
| 8 QUP SEs only | Tuner/codec/amp share one I²C (SE5); display bridge/IO-exp/backlight/EEPROM share SE1; no SPI left for a second CAN → second CAN handled by the MCU and forwarded over SPI |
| MCP2518FD vs SoC CAN | SA6155P has no on-chip CAN; SPI CAN-FD controller is mandatory (same as Alpine/ADP) |
| 1.8 V I/O | Every 3.3 V peripheral has a shifter listed in §7 |

---

## 11. Bring-up order (what to test first)

1. Power stage alone (no SoM): check rails, ripple, cold-crank with bench supply 6 V dip, MCU runs, CAN wake works.
2. Insert SoM, hold EDL, verify QFIL enumerates on USB1 → flash `sm6150_au` build.
3. Debug UART (SE0) shows XBL/kernel log.
4. I²C scan on SE1/SE3/SE5 (`i2cdetect`) — expect 0x2C, 0x74, 0x3B, 0x50 / 0x5D / 0x64, 0x18, 0x6C.
5. DSI → LVDS panel shows boot animation; then eDP cluster.
6. `ip link set can0 up type can bitrate 500000 fd on` → `candump can0` sees vehicle traffic.
7. SPI RPC with MCU: ACC/IGN state, key presses, battery voltage.
8. Audio: `tinyplay` to codec, amp unmute; FM seek via TEF6686.
9. GNSS NMEA on `/dev/ttyHS1` (SE4); BT `hciattach` on SE7.
10. Camera: `ais`/V4L2 capture from ADV7280-M, reverse-gear trigger from MCU/CAN.
11. USB AA/CarPlay enumeration; WLAN scan.
12. Suspend-to-RAM via MCU `STR_RDY`, wake on CAN.

---

*Everything marked `*` and every chip-side pin number must be confirmed against the final part datasheets and the SoM connector pinout before layout release.*
