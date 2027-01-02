# RL78/G23：五块铜皮，怎么知道手指滑到了哪里？
[English](README.en.md)

滑条没有电位器，没有旋转轴，甚至不需要机械按键。五个自电容电极输出的是五个看似很普通的计数，软件却能从中得到一条 0 到 100 的位置。这个保留了 QE 原始生成代码和实际 CSV 的 RL78/G23 工程，正好可以把 PCB 电极、CTSU、触摸中间件和串口监视一层层拆开看。适合学习 Smart Configurator、QE for Capacitive Touch，并在独立评价板上复现。仓库名虽然含 RSSK，QE 明确记录 Custom User Board；不能据此认定实物板型、供电与元件值。

![滑条逻辑接线与信号流](docs/slider-signal-path-zh.svg)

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

### 3.1 别猜调谐参数：这里留下了真实 QE 调谐报告

[2025-05-26 22:22:59 的 QE 调谐日志](QE-Touch/G23_RSSK_Slider_original_log_tuning20250526222259.log) 给出了 QE 4.1.0.v20250123-0520、32 MHz 系统/PCLKB/CTSU 时钟、记录的 Operating Voltage 3.300 V、Normal Tuning 和 2 MHz 传感器驱动脉冲。五个通道记录的电阻均为 560 Ω；这与 [触摸界面配置](QE-Touch/G23_RSSK_Slider_original.tifcfg) 一致，但不替代核对实际 PCB BOM。

| Channel | Resistance [Ω] | Parasitic C [pF] | Off count | On min | On max | Logged difference |
|---|---:|---:|---:|---:|---:|---:|
| TS15 | 560 | 18.395834 | 11556 | 11475 | 13140 | 1665 |
| TS14 | 560 | 19.5625 | 11508 | 11494 | 13025 | 1531 |
| TS13 | 560 | 20.722221 | 11633 | 11580 | 13140 | 1560 |
| TS12 | 560 | 20.895834 | 11555 | 11504 | 13085 | 1581 |
| TS01 | 560 | 22.36111 | 11571 | 11473 | 13354 | 1881 |

Phase1 的寄生电容是调谐日志中的值，不是本次用 LCR 表测得；Phase2 记录 SNUM=15，而最终 tifcfg 和生成 C 均为 SNUM=7，不应混用。tifcfg 还保存 0.128 的 ScanTime 字段及 Hysteresis=47；生成的 slider 配置只有 threshold=940，不能把这个迟滞值推断成滑条解码的有效迟滞。日志的 ON/OFF Difference (On) 在这份记录里等于 On max−On min，不等于本代码的 dsum；不能直接用上表的最大最小值替代同一帧数据求触摸判定。

## 4. 一帧数据到底怎样变成手指位置？

先顺着代码走一遍：程序不是每隔 20 ms 直接读出一个坐标，而是让 CTSU 先完成一次电容扫描，然后由软件解码。

1. [main()](src/G23_RSSK_Slider_original.c) 先执行 EI()，进入 [qe_touch_main()](qe_gen/qe_touch_sample.c#L30-L80)；开启中断、初始化电极引脚并调用 RM_TOUCH_Open()。
2. [RM_TOUCH_ScanStart](src/smc_gen/rm_touch/rm_touch.c#L877-L903) 发出扫描请求；这时坐标还没准备好。完成回调 [qe_touch_callback](qe_gen/qe_touch_config.c#L43-L50) 保存事件并置位 flag。
3. 主循环等 flag，清零后调用 RM_TOUCH_DataGet()；[DataGet 内部](src/smc_gen/rm_touch/rm_touch.c#L986-L1019) 先从 CTSU 取得 g_data，再按 p_elem_index 反向取出五个数据组成 slider_data，调用 touch_slider_decode()，返回 slider_position[0]。
4. 处理结束后才进入约 20 ms 忙等待。在 32 MHz 下，示例循环次数计算为 20000×32/20=32000，但不是 20 ms 硬件定时中断；周期还包含扫描、处理和监视开销，需要实测。

### 4.1 不是求五个值的平均，而是看波峰两边

![电极逻辑排列和真实 CSV 中的三条计数曲线](docs/slider-count-profiles-zh.svg)

五个电极的自电容都会受到手指靠近的影响；相邻电极上的计数变化不同，就可以用它们的相对高低推断手指在哪两个区域之间。QE 初始偏置调谐使基线靠近目标计数，但板材、覆盖物、走线、温度和接地仍可能影响响应。本工程的算法也不是一般的加权重心法，源码是固定的最大值及相邻差值算法。

取逻辑顺序数据 S[0..4]（TS15 → TS01）、最大值索引 k（相等时保留较早索引），差值规则见 [touch_slider_decode()](src/smc_gen/rm_touch/rm_touch.c#L2527-L2639)。

| 最大值位置 | d1 | d2 |
|---|---|---|
| k=0（首端） | S[0]-S[2] | S[0]-S[1] |
| k=1..3（中间） | S[k]-S[k-1] | S[k]-S[k+1] |
| k=4（末端） | S[4]-S[3] | S[4]-S[2] |

dsum=d1+d2。仅 **dsum > 940** 才进入位置运算，等于 940 也不算触摸；否则直接返回 0xFFFF。这里 940 是 CTSU 计数差阈值，不是 pF、ADC 电压或单路绝对计数门槛。

比例插值（全部为整数运算，向下截断）：若 d1=0，过阈值后先令 d1=1；d3=100+floor(100×d2/d1)，r=floor(10000/d3)+100×k。对五电极而言内部尺度是 0..500 左右，输出要再归一化。源码后处理：r=0 返回 1；r≥400 时求 t=400+2(r−400)，t>500 返回100，否则 floor(t/5)；0<r≤100 时，r≤50 返回1，否则 floor(2(r−50)/5)；其余 floor(r/5)。这是端点补偿，不是测得 100 mm。注意 r=51 或52 时仍可能整数截断到0，0是有效位置而不是无触摸。

### 4.2 直接打开实际日志，自己算一遍

以下每行均来自 [Slider_Log_analysis.csv](Slider_Log_analysis.csv)（2025-05-27 13:07:56 文件首行时间，表中行号含标题）。前五个数是 **Measurement Value（计数）**，最后 Status 是保存的滑条位置，65535 即 0xFFFF。中间列按当前源码离线复算，不是另一次测量。

| CSV line | TS15 | TS14 | TS13 | TS12 | TS01 | peak index | d1 | d2 | dsum | d3 | r | Status |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|7|11557|11527|11565|11709|11643|3|144|66|210|—|—|65535|
|46|12687|11643|11605|11711|11705|0|1082|1044|2126|196|51|0|
|69|12418|12594|11667|11729|11662|1|176|927|1103|626|115|23|
|86|11549|12411|12717|11748|11775|2|306|969|1275|416|224|44|
|101|11531|11535|12198|13082|11783|3|884|1299|2183|246|340|68|
|111|11546|11541|11555|12459|12907|4|448|1352|1800|401|424|89|

第 7 行最大值在 TS12，算 11709−11565=144、11709−11643=66，和为210。虽然绝对计数已经超过 11000，仍未过 940。第 69 行换成 TS14 最高，差值176、927，d3=626，r=115，最终 23。第 46 行尤其值得看：峰在首端，r=51，按端点式 floor(2×1/5)=0，恰好解释日志中有效位置 0；不能用 if(position==0) 当作未触摸。

对同一文件中 315 个可解析的八列数据行，按当前源码整数公式、阈值及端部规则逐行离线复算，315/315 与记录 Status 一致（不是硬件复测、线性精度或稳定性验证）。另一份 [20ms_UARTA1_log.csv](20ms_UARTA1_log.csv) 有 ON、max_data_num、d1/d2/d3、dsum、slider_pos、POS 辅助列；即使 OFF 行中也有计算数值，例如首行 dsum=67、POS=1，但 Status=65535。解释位置时应以阈值判定为前提，不应拿 OFF 行的辅助列当实际位置。

### 4.3 QE 是如何看见数据的

应用代码没有 printf。Touch middleware 的 [监视打包](src/smc_gen/rm_touch/rm_touch.c#L1175-L1256) 按当前启用模式写入监视数据；slider 区段写位置及阈值低字节、高字节，调用 TOUCH_UART_SEND()，其 UARTA1 映射见 [宏](src/smc_gen/rm_touch/rm_touch.c#L226-L230)。UART 发送/接收结束后，[用户回调](src/smc_gen/Config_UARTA1/Config_UARTA1_user.c#L68-L90) 分别调用 touch_uart_callback(0/1)。这条 UART 是 QE 自己的监视/调谐链路，不能直接作为应用 ASCII 串口或独立用户协议使用。

## 5. 编译和 QE 调试步骤

1. 克隆仓库，以 e² studio 的 Existing Projects 导入本目录；安装 RL78/G23 device support 和 CC-RL 1.12.01。必要时安装同版本 SC 组件和 QE，先使用已有源代码构建。
2. 选 HardwareDebug，执行 Clean/Build，检查 qe_gen、SMC 生成源和 QE_TOUCH_CONFIGURATION 是否实际进入编译。旧 HardwareDebug 产物仅供参考，不能替代当前构建。
3. 对照目标器件、板级供电和电极接线，选正确调试配置。仓库包含 [HardwareDebug launch](G23_RSSK_Slider_original%20HardwareDebug.launch)，保存的调试器类别 RL78 E2；不要直接照搬未知实板电源设置。
4. 启动运行，在 QE for Capacitive Touch 选择 UARTA1 监视/调谐。PC 选择正确串口和 115200/8N1；middleware 的 UART 监视和调谐支持均启用。
5. 从不触摸基线开始记录 TS15/14/13/12/01 的测量值、状态与位置，再从一端慢移到另一端，确认无触摸为 0xFFFF、方向和端部处理符合实际。保留同工况的原始 QE 数据。
6. 若位置异常，优先核对供电、基线、通道排序和差值、阈值、扫描完成 event、QE 串口设置。不要先降低阈值或把监视数据当成独立的用户通信协议。

### 调试时，我会先盯住三件事

- **不碰也跳数：** 先同时记录五路计数及 dsum，判断是整体基线移位，还是某一路突变；不要直接改 940。换覆盖物或电源之后重新留一份同条件 OFF/ON 记录。
- **从左划到右却倒着走：** 对照实际电极丝印、CTSU 使能掩码和 p_elem_index 数组，逐个触摸并检查峰值通道；别先在显示侧用 100−pos 掩盖接线或逻辑排序问题，0xFFFF 应单独处理。
- **QE 看不到数据：** 区分 MCU 未完成扫描、DataGet 返回错误、串口无输出和 PC 端未收到。先看 g_qe_touch_flag、g_qe_ctsu_event、err、slider_position，再检查 TX/RX 与共地及串口设置。要测刷新速率可在独立实验工程用 GPIO 标记扫描启动和完成；现工程没做这项实测。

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
