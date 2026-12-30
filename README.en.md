# RL78/G23 five-electrode capacitive slider
[简体中文](README.md)

This example follows one self-capacitance slider from CTSU acquisition through the Touch middleware to a position value and QE monitoring over UARTA1. It is useful for studying Smart Configurator and QE for Capacitive Touch or reproducing the debug flow on a separate evaluation board. Although the repository name contains RSSK, the QE project specifies Custom User Board; the exact hardware kit and connector layout are not confirmed.

![Slider signal path and logical connections](docs/slider-signal-path.svg)

## 1. Checked project configuration

|Item|Repository setting|
|---|---|
|MCU|RL78/G23 R7F100GSNxFB, 128 pins in QE device configuration|
|Toolchain|e² studio project; CC-RL v1.12.01, C99, HardwareDebug|
|Clock|32 MHz HOCO; fCLK 32 MHz in SC/QE settings|
|Components|r_bsp 1.70, r_ctsu 2.10, rm_touch 2.10, UART generator 1.5.0|
|QE|Generated version macro 0x0410; QE_TOUCH_CONFIGURATION defined|
|Scan|CONFIG01, five self-capacitance electrodes, no mutual TX electrodes; software trigger, 40 µA range|
|Monitor|UARTA1, 115200 baud, 8 data bits, no parity, one stop bit, LSB first|
|Output|One slider, zero buttons and wheels; resolution 100; 0xFFFF denotes no touch|

Sources: [.cproject](.cproject), [Smart Configurator configuration](G23_RSSK_Slider_original.scfg), [QE project settings](.settings/com.renesas.smc.e2studio.qe.xml) and [generated definitions](qe_gen/qe_touch_define.h).

**Voltage caution:** QE project XML records VDD/EVDD=4.0, generated CTSU_CFG_VCC_MV is 3300, and the non-QE defaults also contain 5000. These are configuration records, not three measurements. Confirm the active compile-time branch, board supply and schematic before power-up or retuning.

## 2. Hardware connections

|Signal|Port|SC allocated pin|Connection|
|---|---|---:|---|
|TS15|P67|45|First in logical slider order, element 4|
|TS14|P66|44|Element 3|
|TS13|P65|43|Element 2|
|TS12|P64|42|Element 1|
|TS01|P31|41|Element 0|
|TSCAP|P30|66|Verify board capacitor implementation against hardware manual|
|TxDA1|P34|8|Monitor adapter RX|
|RxDA1|P33|9|Monitor adapter TX|
|TOOL0|P40|Check actual debug connector|Follow board debug instructions|
|GND/VDD|See schematic|—|Common ground and verified supply/logic levels|

Pin allocations are cross-checked between SC and QE XML; port setup is in [r_ctsu_pinset.c](src/smc_gen/r_pincfg/r_ctsu_pinset.c) and [UARTA1 setup](src/smc_gen/Config_UARTA1/Config_UARTA1.c). Actual connector numbering, capacitor value and supply selection are unconfirmed. The diagram is a logical illustration, not a complete board schematic. Use a level-compatible adapter, not direct RS-232 signaling, and avoid connecting competing power supplies. Touch electrodes are not UART wires.

## 3. CTSU and slider settings

The masks CTSUCHAC0=0x02 and CTSUCHAC1=0xF0 in [qe_touch_config.c](qe_gen/qe_touch_config.c) enable TS01 and TS12–TS15. The slider maps indices {4,3,2,1,0}, giving a logical position order TS15 → TS14 → TS13 → TS12 → TS01. Physical direction depends on the actual electrode layout.

|Scan index|Channel|SO|
|---:|---|---|
|0|TS01|0x12A|
|1|TS12|0x111|
|2|TS13|0x10D|
|3|TS14|0x0F8|
|4|TS15|0x0E3|

Each element uses SSDIV=CTSU_SSDIV_4000, SNUM=0x07, SDPA=0x05. The self-tuning target is 11520 where the target-support macro is enabled; moving average=4 and tuning enabled. Slider threshold=940. The stored on/off_freq=3, drift_freq=255 and cancel_freq=0 are configuration values, not measured slider debounce times. QE defines three SUMULTI values (0x2F/0x28/0x36) and majority mode=1. SC-generated DTC, SMS and auto-judge support are disabled. Preserve the QE override and confirm actual compiled settings after regeneration.

## 4. Runtime and position calculation

1. `main()` enables interrupts and calls `qe_touch_main()`.
2. Initialize electrode pins and call `RM_TOUCH_Open()` for the middleware and CTSU instance.
3. Call `RM_TOUCH_ScanStart()`; the callback records the event and sets a flag.
4. Wait for the flag, clear it, and call `RM_TOUCH_DataGet(..., NULL, slider_position, NULL)` for one position.
5. The generated example waits approximately 20 ms after processing, using a busy loop. This is not a fixed 50 Hz sampling guarantee; measure acquisition, processing and monitoring overhead.

[Entry point](src/G23_RSSK_Slider_original.c) · [Scan loop](qe_gen/qe_touch_sample.c) · [Middleware code](src/smc_gen/rm_touch/rm_touch.c)

`touch_slider_decode()` finds the maximum of the five measurement values, computes peak-to-neighbor differences d1 and d2 (with separate endpoint cases), and adds them as dsum. When dsum exceeds 940, it computes a proportional interpolation and endpoint correction. Otherwise it returns `TOUCH_OFF_VALUE=0xFFFF`, not coordinate 65535. The resolution macro is 100, not a measured physical distance or accuracy. Button debounce, error events and slider data must be distinguished.

**Existing-data check:** The first data row of [Slider_Log_analysis.csv](Slider_Log_analysis.csv) lists the five logical measurements 11557, 11527, 11565, 11709 and 11643. The peak is TS12, yielding d1=144, d2=66 and sum=210 ≤ 940, consistent with status 65535 (no touch). High absolute count alone does not indicate touch. This is an offline arithmetic cross-check of an existing file, not a new board run.

## 5. Build, download and monitor

1. Clone the repository and import it with e² studio Existing Projects. Install RL78/G23 support, CC-RL 1.12.01, matching SC components and QE as needed. Build existing source before regenerating.
2. Select HardwareDebug and Clean/Build; ensure qe_gen, SC-generated sources and QE_TOUCH_CONFIGURATION are included. Old artifacts are reference files, not proof of a current successful build.
3. Confirm target MCU, power and electrode wiring. Choose the proper debugger configuration; the stored [HardwareDebug launch](G23_RSSK_Slider_original%20HardwareDebug.launch) uses the RL78 E2 debugger category. Do not blindly reuse unverified board power settings.
4. Run and select UARTA1 in QE for Capacitive Touch monitor/tuning; select the PC serial port and 115200/8N1. Both UART monitoring and tuning are enabled in middleware settings.
5. Record untouched baselines for the five electrode counts and status. Then move slowly across the slider, confirming no-touch value, direction and endpoint behavior. Preserve raw QE logs under identical conditions.
6. For unexpected positions, first check supply, baseline, channel ordering, differences, threshold, scan event and UART settings. Do not simply lower threshold or treat the QE monitor stream as an independent user protocol.

## 6. Repository map and limits

|Path|Purpose|
|---|---|
|[qe_gen/](qe_gen/)|QE configuration and example loop|
|[src/smc_gen/](src/smc_gen/)|SC-generated drivers and Renesas components|
|[20ms_UARTA1_log.csv](20ms_UARTA1_log.csv)|Existing count, status and calculation columns|
|[20ms_UARTA1_log.qetmon2](20ms_UARTA1_log.qetmon2)|Existing QE log|
|[CTSU API documentation](src/smc_gen/r_ctsu/doc/en/r11an0484ej0210-rl78.pdf)|Bundled v2.10 manual|
|[Touch API documentation](src/smc_gen/rm_touch/doc/en/r11an0485ej0210-rl78.pdf)|Bundled v2.10 manual|

This documentation was checked against repository source and limited existing CSV rows. No new build, download, board run, EMC, temperature, latency or accuracy validation was performed. The sample busy-waits indefinitely for scans and loops forever on Open/ScanStart errors; failed DataGet does not provide a valid new position. Production applications need independently designed recovery, timing, tuning and acceptance criteria. Original vendor components and copyright notices are unchanged; the new figure is an original logical illustration.
