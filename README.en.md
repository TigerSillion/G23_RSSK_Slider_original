# RL78/G23: how do five copper electrodes know where your finger is?
[简体中文](README.md)

No potentiometer, no moving shaft, no mechanical button: five capacitive electrodes produce five ordinary-looking counts, yet firmware turns them into a position between 0 and 100. This RL78/G23 project retains both the original QE-generated firmware and recorded CSV files, making it a useful example for following the whole chain from electrodes to CTSU, Touch middleware and UART monitoring. It is useful for learning Smart Configurator and QE for Capacitive Touch or reproducing the debug flow on an evaluation board. Although the repository name contains RSSK, QE specifies Custom User Board; the actual board, connector layout and supply are unconfirmed.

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

### 3.1 The saved QE tuning report is more useful than guessing

The [2025-05-26 22:22:59 tuning log](QE-Touch/G23_RSSK_Slider_original_log_tuning20250526222259.log) records QE 4.1.0.v20250123-0520, 32 MHz system/PCLKB/CTSU clock, operating voltage 3.300 V, normal tuning and 2 MHz sensor drive pulses. Its 560 Ω settings for all five electrodes agree with the [touch interface configuration](QE-Touch/G23_RSSK_Slider_original.tifcfg), but still need confirmation against the actual PCB BOM.

| Channel | Resistance [Ω] | Parasitic C [pF] | Off count | On min | On max | Logged difference |
|---|---:|---:|---:|---:|---:|---:|
| TS15 | 560 | 18.395834 | 11556 | 11475 | 13140 | 1665 |
| TS14 | 560 | 19.5625 | 11508 | 11494 | 13025 | 1531 |
| TS13 | 560 | 20.722221 | 11633 | 11580 | 13140 | 1560 |
| TS12 | 560 | 20.895834 | 11555 | 11504 | 13085 | 1581 |
| TS01 | 560 | 22.36111 | 11571 | 11473 | 13354 | 1881 |

The parasitic capacitances are values from tuning phase 1, not new LCR readings. Phase 2 records SNUM=15, whereas the final tifcfg and generated C both use SNUM=7; these are different tuning records. The tifcfg also saves a ScanTime field of 0.128 and Hysteresis=47. The generated slider structure contains threshold=940 only, so do not infer active slider hysteresis from that stored field. In this report the logged ON/OFF Difference (On) equals On max−On min, not the decoder's dsum; the table cannot replace simultaneous counts from a single scan.

## 4. How one scan becomes a finger position

Follow the software before looking at the math. The example does not read a coordinate on a fixed 20 ms timer; it first asks the CTSU to scan, then decodes that measurement.

1. [main()](src/G23_RSSK_Slider_original.c) enables interrupts with EI() and enters [qe_touch_main()](qe_gen/qe_touch_sample.c#L30-L80), initializes the electrodes and calls RM_TOUCH_Open().
2. [RM_TOUCH_ScanStart](src/smc_gen/rm_touch/rm_touch.c#L877-L903) requests a scan; no new coordinate is ready yet. The [completion callback](qe_gen/qe_touch_config.c#L43-L50) records the event and sets a flag.
3. The loop waits, clears the flag and calls RM_TOUCH_DataGet(). [Inside DataGet](src/smc_gen/rm_touch/rm_touch.c#L986-L1019), the CTSU API fills g_data. The middleware reverses the five entries through p_elem_index into slider_data before calling touch_slider_decode() and returning slider_position[0].
4. Only then does the approximately 20 ms busy-wait begin. At 32 MHz the example computes 20000×32/20=32000 loop iterations. This is not a hardware timer or guaranteed 50 Hz sample rate; scan, processing and monitoring time must also be measured.

### 4.1 Look at the shape of the peak, not the average

![Logical electrodes and three existing CSV count profiles](docs/slider-count-profiles.svg)

A finger changes the self-capacitance seen by nearby electrodes. The relative response on neighboring electrodes can locate it between sensing regions. Initial offset tuning brings the baselines near a target count; cover, layout, temperature and grounding may still affect the response. The firmware uses a peak-and-neighbor algorithm, not a generic weighted centroid.

Let S[0..4] be the five counts in logical order TS15 to TS01 and k the peak index (the first maximum wins a tie). The exact differences in [touch_slider_decode()](src/smc_gen/rm_touch/rm_touch.c#L2527-L2639) are:

| Peak position | d1 | d2 |
|---|---|---|
| k=0 (first end) | S[0]-S[2] | S[0]-S[1] |
| k=1..3 (interior) | S[k]-S[k-1] | S[k]-S[k+1] |
| k=4 (last end) | S[4]-S[3] | S[4]-S[2] |

dsum=d1+d2. The decoder runs only when **dsum > 940**, not when it equals 940; otherwise it returns 0xFFFF. This threshold is a contrast in CTSU count units, not capacitance in pF, ADC voltage or an absolute one-channel threshold.

Interpolation uses truncated integer division: after passing the threshold, replace d1=0 with d1=1; then d3=100+floor(100×d2/d1), r=floor(10000/d3)+100×k. Five electrodes give an internal scale around 0..500 before normalization. The source returns 1 if r=0; for r≥400 it computes t=400+2(r−400) and returns 100 if t>500, otherwise floor(t/5); for 0<r≤100 it returns 1 if r≤50, otherwise floor(2(r−50)/5); the remaining case returns floor(r/5). This is endpoint correction, not a calibrated physical length. In particular, r=51 or52 can truncate to zero. Position 0 is valid; it is not the off sentinel.

### 4.2 Open the recorded log and calculate it yourself

These rows are from [Slider_Log_analysis.csv](Slider_Log_analysis.csv), whose first line is dated 2025-05-27 13:07:56. Line numbers include the file header. The five Measurement Value columns are CTSU counts and the Status column is the recorded position (65535=0xFFFF). The intermediate columns are an offline calculation from the current source, not another measurement.

| CSV line | TS15 | TS14 | TS13 | TS12 | TS01 | peak index | d1 | d2 | dsum | d3 | r | Status |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|7|11557|11527|11565|11709|11643|3|144|66|210|—|—|65535|
|46|12687|11643|11605|11711|11705|0|1082|1044|2126|196|51|0|
|69|12418|12594|11667|11729|11662|1|176|927|1103|626|115|23|
|86|11549|12411|12717|11748|11775|2|306|969|1275|416|224|44|
|101|11531|11535|12198|13082|11783|3|884|1299|2183|246|340|68|
|111|11546|11541|11555|12459|12907|4|448|1352|1800|401|424|89|

In line 7 the peak is TS12. The differences are 11709−11565=144 and 11709−11643=66, summing to 210. Despite the counts exceeding 11000, the contrast never reaches 940. In line 69 TS14 is highest, the differences are 176 and 927, d3=626 and r=115, yielding position 23. Line 46 is especially useful: the first-end peak produces r=51 and floor(2×1/5)=0 exactly as recorded. Do not use if(position==0) to test for no touch.

Offline arithmetic on all 315 parseable eight-column data rows of this file reproduces the recorded Status 315/315 times using the current integer formula, threshold and endpoint rules. This is not a new board test, accuracy measurement or stability check. A second file, [20ms_UARTA1_log.csv](20ms_UARTA1_log.csv), includes ON, max_data_num, d1/d2/d3, dsum, slider_pos and POS worksheet columns. Even its OFF rows can carry auxiliary numerical values: the first row has dsum=67 and POS=1 but recorded Status=65535. Always apply the touch decision before interpreting these auxiliary position calculations.

### 4.3 How QE sees the result

There is no printf in the application. The Touch middleware [packs its monitor data](src/smc_gen/rm_touch/rm_touch.c#L1175-L1256) for the enabled monitoring mode. The slider record contains position and threshold as low and high bytes, and TOUCH_UART_SEND() sends the frame through the active [UARTA1 mapping](src/smc_gen/rm_touch/rm_touch.c#L226-L230). UART send/receive end [callbacks](src/smc_gen/Config_UARTA1/Config_UARTA1_user.c#L68-L90) call touch_uart_callback(0/1). This is the QE monitoring/tuning interface, not an ASCII console or independent application communication protocol.

## 5. Build, download and monitor

1. Clone the repository and import it with e² studio Existing Projects. Install RL78/G23 support, CC-RL 1.12.01, matching SC components and QE as needed. Build existing source before regenerating.
2. Select HardwareDebug and Clean/Build; ensure qe_gen, SC-generated sources and QE_TOUCH_CONFIGURATION are included. Old artifacts are reference files, not proof of a current successful build.
3. Confirm target MCU, power and electrode wiring. Choose the proper debugger configuration; the stored [HardwareDebug launch](G23_RSSK_Slider_original%20HardwareDebug.launch) uses the RL78 E2 debugger category. Do not blindly reuse unverified board power settings.
4. Run and select UARTA1 in QE for Capacitive Touch monitor/tuning; select the PC serial port and 115200/8N1. Both UART monitoring and tuning are enabled in middleware settings.
5. Record untouched baselines for the five electrode counts and status. Then move slowly across the slider, confirming no-touch value, direction and endpoint behavior. Preserve raw QE logs under identical conditions.
6. For unexpected positions, first check supply, baseline, channel ordering, differences, threshold, scan event and UART settings. Do not simply lower threshold or treat the QE monitor stream as an independent user protocol.

### Three things worth watching during a debug session

- **A position appears without a finger:** record all five counts alongside dsum, and distinguish a shared baseline shift from a one-channel spike before changing 940. Save fresh OFF/ON records with conditions held constant after a supply or cover change.
- **A swipe runs backwards:** trace electrode labels, enable masks and p_elem_index. Touch each electrode separately and locate the peak. Do not conceal wiring/order errors by immediately calculating 100−pos in the display code; handle 0xFFFF separately.
- **QE shows nothing:** separate a missing scan completion, a DataGet error, absent UART output and a PC receive issue. Inspect g_qe_touch_flag, g_qe_ctsu_event, err and slider_position first, then TX/RX wiring, ground and the serial configuration. A separate experiment could mark scan start and completion on GPIO to measure refresh time; that measurement has not been made here.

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
