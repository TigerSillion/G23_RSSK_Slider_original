# RL78/G23 五电极电容滑条原始工程
[English](README.en.md)

本工程演示单个自电容滑条从 CTSU 扫描到位置输出及 QE UARTA1 监视的完整链路。适合学习 Smart Configurator、QE for Capacitive Touch 与 Touch middleware 的接口，或在独立评价板上复现滑条调试。原工程的板名含 RSSK，但 QE 配置明确为 Custom User Board；不能据此推定某块商品评价板的接线、供电或元件值。

![滑条逻辑接线与信号流](docs/slider-signal-path.svg)

## 1. 工程配置

|项目|仓库内实际配置|
|---|---|
|MCU|RL78/G23，R7F100GSNxFB，128 引脚（QE 项目设置）|
|工具链|e² studio 工程；CC-RL v1.12.01，C99，HardwareDebug|
|时钟|HOCO 32 MHz，fCLK = 32 MHz（SC/QE 配置）|
|组件|r_bsp 1.70、r_ctsu 2.10、rm_touch 2.10、UART 生成器 1.5.0|
|QE|生成的版本宏为 0x0410；编译定义 QE_TOUCH_CONFIGURATION|
|扫描|CONFIG01，5 自电容电极，0 互电容发射电极；40 µA 范围、软件触发|
|监视|UARTA1，115200 baud，8 位、无校验、1 停止位、LSB first|
|输出|一个滑条，0 按键、0 旋轮，位置量纲 100，0xFFFF 表示未触摸|

来源：[.cproject](.cproject)、[Smart Configurator 配置](G23_RSSK_Slider_original.scfg)、[QE 项目配置](.settings/com.renesas.smc.e2studio.qe.xml)、[生成宏](qe_gen/qe_touch_define.h)。

**供电注意：** QE 项目 XML 的 VDD/EVDD 记录为 4.0，生成宏 CTSU_CFG_VCC_MV 为 3300；非 QE 默认配置中还可见 5000。它们不同，不是三次实测。检查当前编译分支和真实电源、板级原理图后再上电或重新调参。不要仅因工程名称假定板卡电压。

## 2. 硬件与接线

|功能|端口|SC 分配引脚|连接说明|
|---|---|---:|---|
|TS15|P67|45|滑条逻辑序号首端（元素 4）|
|TS14|P66|44|元素 3|
|TS13|P65|43|元素 2|
|TS12|P64|42|元素 1|
|TS01|P31|41|元素 0|
|TSCAP|P30|66|按实际 PCB/器件手册确认电容配置|
|TxDA1|P34|8|连接监视适配器 RX|
|RxDA1|P33|9|连接监视适配器 TX|
|TOOL0|P40|核对板级调试接口|用于调试接口，遵循板卡说明|
|GND/VDD|见原理图|—|共地并核对电平、电源选择|

引脚根据 .scfg 和 QE XML 交叉确认，端口初始化见 [r_ctsu_pinset.c](src/smc_gen/r_pincfg/r_ctsu_pinset.c) 和 [UARTA1 配置](src/smc_gen/Config_UARTA1/Config_UARTA1.c)。实际 PCB 接插件编号、TSCAP 电容值、供电方式未确认；图为逻辑说明而非完整原理图。适配器使用与目标相容的逻辑电平，勿直接连接 RS-232 电平或盲目跨接电源。触摸电极本身不是 UART 线。

## 3. CTSU / Touch 参数和元素顺序

[qe_touch_config.c](qe_gen/qe_touch_config.c) 中使能掩码 CTSUCHAC0=0x02、CTSUCHAC1=0xF0，扫描 TS01、TS12、TS13、TS14、TS15。滑条索引数组为 {4,3,2,1,0}，所以位置解码逻辑顺序与扫描元素顺序相反：TS15 → TS14 → TS13 → TS12 → TS01。左右方向以实际板上电极布局为准。

|扫描元素索引|通道|SO|
|---:|---|---|
|0|TS01|0x12A|
|1|TS12|0x111|
|2|TS13|0x10D|
|3|TS14|0x0F8|
|4|TS15|0x0E3|

所有元素 SSDIV=CTSU_SSDIV_4000、SNUM=0x07、SDPA=0x05；自电容调谐目标在支持宏启用时为 11520，moving average=4，tuning enable=true。slider 阈值 940；on/off_freq=3、drift_freq=255、cancel_freq=0 为配置值，不能直接当作滑条的去抖时间。QE 宏中 3 个 SUMULTI 值为 0x2F/0x28/0x36，majority mode=1；SC 生成配置中 DTC、SMS、auto judge 均关闭。若重新生成，优先确认 QE 覆盖宏和实际有效代码。

## 4. 软件执行和位置计算

1. `main()` 调用 EI() 并进入 `qe_touch_main()`。
2. 初始化电极引脚，`RM_TOUCH_Open()` 初始化中间件和关联 CTSU。
3. `RM_TOUCH_ScanStart()` 开始扫描；`qe_touch_callback()` 保存 event 并置 flag。
4. 主循环等待 flag，清零后 `RM_TOUCH_DataGet(..., NULL, slider_position, NULL)` 获取一个位置。
5. 生成示例以忙等延时约 20 ms（扫描完成后延时，不等价于固定 50 Hz）。实际周期包括扫描、处理和监视开销，需实测。

[应用入口](src/G23_RSSK_Slider_original.c) · [扫描循环](qe_gen/qe_touch_sample.c) · [middleware 实现](src/smc_gen/rm_touch/rm_touch.c)

位置解码在 `touch_slider_decode()`：从五个元素测量值中找最大值，对相邻元素（首尾采用特殊规则）算差值 d1、d2，再累加 dsum；仅 dsum > 940 时才进行比例插值和端部修正。否则返回 `TOUCH_OFF_VALUE=0xFFFF`，不是坐标 65535。位置分辨率宏为 100，不能直接当成毫米或精度。按键去抖、异常事件与触摸位置需分别判断。

**真实仓库记录的离线核对例子**： [Slider_Log_analysis.csv](Slider_Log_analysis.csv) 第一个数据行以逻辑顺序给出 11557、11527、11565、11709、11643；最大值 11709（TS12），d1=144、d2=66，和 210 ≤ 940，对应状态 65535。因此仅看到某个计数较高不能判为触摸。这个核对复用仓库已有记录，不代表重做了硬件实验。

## 5. 编译和 QE 调试步骤

1. 克隆仓库，以 e² studio 的 Existing Projects 导入本目录；安装 RL78/G23 device support 和 CC-RL 1.12.01。必要时安装同版本 SC 组件和 QE，先使用已有源代码构建。
2. 选 HardwareDebug，执行 Clean/Build，检查 qe_gen、SMC 生成源和 QE_TOUCH_CONFIGURATION 是否实际进入编译。旧 HardwareDebug 产物仅供参考，不能替代当前构建。
3. 对照目标器件、板级供电和电极接线，选正确调试配置。仓库包含 [HardwareDebug launch](G23_RSSK_Slider_original%20HardwareDebug.launch)，保存的调试器类别 RL78 E2；不要直接照搬未知实板电源设置。
4. 启动运行，在 QE for Capacitive Touch 选择 UARTA1 监视/调谐。PC 选择正确串口和 115200/8N1；middleware 的 UART 监视和调谐支持均启用。
5. 从不触摸基线开始记录 TS15/14/13/12/01 的测量值、状态与位置，再从一端慢移到另一端，确认无触摸为 0xFFFF、方向和端部处理符合实际。保留同工况的原始 QE 数据。
6. 若位置异常，优先核对供电、基线、通道排序和差值、阈值、扫描完成 event、QE 串口设置。不要先降低阈值或把监视数据当成独立的用户通信协议。

## 6. 文件与边界

|路径|用途|
|---|---|
|[qe_gen/](qe_gen/)|QE 参数及示例循环|
|[src/smc_gen/](src/smc_gen/)|SC 生成代码及 Renesas 组件|
|[20ms_UARTA1_log.csv](20ms_UARTA1_log.csv)|已有测量列、阈值、状态、辅助计算|
|[20ms_UARTA1_log.qetmon2](20ms_UARTA1_log.qetmon2)|已有 QE 记录文件|
|[CTSU API 文档](src/smc_gen/r_ctsu/doc/en/r11an0484ej0210-rl78.pdf)|随工程提供的 v2.10 手册|
|[Touch API 文档](src/smc_gen/rm_touch/doc/en/r11an0485ej0210-rl78.pdf)|随工程提供的 v2.10 手册|

本次仅静态核对当前工程及有限 CSV 行；没有重新编译、烧录、运行或验证 EMC、温漂、速度与定位误差。生成示例没有扫描超时恢复，Open/ScanStart 出错后死循环；DataGet 失败未输出有效新坐标，不能按生产应用直接使用。量产应独立定义异常处理、采样周期、调谐和验收要求。原厂组件及版权声明保持原样；新图为本项目的原创逻辑示意。
