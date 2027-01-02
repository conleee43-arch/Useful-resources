# 记录仓库

整理时间：2026-12-07，2027-01-01 更新。来源：`~/MEMORY.md`、`~/memory/people/`（作者页与索引）、`~/memory/2026-*.md`（每日日志）。按功能分 12 类，每类内按仓库链接字母序排列；只收录文件里明确写出 `作者/仓库名` 的条目。每条附一句话功能概述（中文）与状态：只记录 / 已安装 / 更新监控中。
口径：以 MEMORY.md 里带“实核 ★”的条目为准的是正式记录；其余条目来自人物页/日志里留下的痕迹，个别仅问过功能、未正式收录的已剔除（playwright-mcp、copper-kicad-mcp、google-one-tools 三个）。

共 106 个第三方记录仓库。

分类目录：嵌入式开发与调试（14）、ADC、传感器与硬件驱动（13）、EDA、CAD 与仿真（16）、AI 编程技能与工程方法（24）、MCP 服务器（数据与仪器）（7）、逆向工程（6）、信息获取与网络（7）、文档与数据处理（2）、界面、主题与设计（4）、学习与参考（2）、绕过与风险类（6）、其他（5）。

## 嵌入式开发与调试（14）

- [acados/acados](https://github.com/acados/acados) — 第三方开源（BSD-2-Clause，C 核心）：面向实时嵌入式的非线性最优控制 / NMPC / MHE 求解器，Python/MATLAB/Octave 接口用 CasADi 符号建模并生成 C 求解代码，SQP＋HPIPM QP、多重打靶、DAE 与解灵敏度计算，机器人/自动驾驶/能源系统在用；注意建模与代码生成在 PC 上、生成代码才上目标，典型目标是 Cortex-A/R 或高端 MCU，LH32M0G314（M0+ 无 FPU、RAM 小）不能默认装得下跑得动，需裁剪实测。（只记录）
- [Adancurusul/embedded-debugger-mcp](https://github.com/Adancurusul/embedded-debugger-mcp) — 以 probe-rs/OpenOCD 调试 MCU 的 MCP 服务器（源码级故障定位、寄存器解码），jlink-mcp 的备选路线。（只记录）
- [Adancurusul/serial-mcp-server](https://github.com/Adancurusul/serial-mcp-server) — Rust 写的串口/UART MCP 服务器与 CLI，带 JSON 宏自动化与 agent 技能，可做可重复的定时串口流程。（只记录）
- [analogdevicesinc/ltspice-reference](https://github.com/analogdevicesinc/ltspice-reference) — Analog Devices 官方 LTspice 参考文档仓库；官方 MCP 服务器 ltspice-mcp-bridge.exe 随 LTspice 26.1+ 内置（Tools > Configure Third-Party AI Assistants 配置），操作打开的原理图跑仿真读结果，非 GitHub 发布。（只记录）
- [Cognitohazard/ltspice-mcp](https://github.com/Cognitohazard/ltspice-mcp) — 第三方（非官方）LTspice MCP 服务器：跑仿真返回具名数值、改 .asc、扫参、后台断点续查，偏无窗口批量仿真。（只记录）
- [cunjun/McuBuddy](https://github.com/cunjun/McuBuddy) — AI 调试 MCU/固件的 MCP 服务器：探针连接、Keil 构建烧录、ELF 故障定位、FreeRTOS 检查；硬件只在两款 STM32 上验证过。（只记录）
- [espressif/esp-technical-reference-manual-latex](https://github.com/espressif/esp-technical-reference-manual-latex) — 乐鑫官方技术参考手册（TRM）LaTeX 源文件仓（2026-03 公开，除 ESP8266 外全系芯片，中英双语；脚本 Apache-2.0、文档 CC-BY-SA 4.0）：源稿领先于已发布 PDF，提交历史即寄存器级勘误日志，.tex 纯文本可直接 grep/diff 并喂 AI 知识库；自建 PDF 需数 GB 的 TeX Live 且官方专有字体不开源（自动回退替代字体），当文本库用不必编译。（只记录）
- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) — 把 $5 ESP32-S3 的 Wi-Fi 射频当 SDR 跑软件 LTE：无 modem 芯片、无实体 SIM（SoftSIM），真 IP＋UDP/TCP socket，附纯接收小区扫描器；10MHz 可用、20MHz 实验，发射在授权频段仅限实验室。（只记录）
- [justler/smoker-pid-pico](https://github.com/justler/smoker-pid-pico) — 第三方个人项目（2026-12-21 新建，0 star）：Pico 2 W 电熏炉 PID 温控（MicroPython），PT1000+MAX31865 三线制、SSR 时间比例输出、继电自整定、OLED+Web UI、多段升温程序与分层安全切断（超温/传感器故障锁存、看门狗、复位默认关断）；控制逻辑经 PC 仿真单测，硬件驱动未上实机。（只记录）
- [KINGSTON-115/llm-pid-tuner](https://github.com/KINGSTON-115/llm-pid-tuner) — 第三方开源 LLM 自动 PID 调参工具（中文，MIT，桌面版 v2.7.0）：温控仿真逐轮验证、串口接 Arduino/ESP32 等控制板、MATLAB/Simulink，支持增量式 PID/前馈/LADRC 与抗扰复验，附独立 pid-tuning Agent Skill；实机调参须值守并保留独立限温与物理断电。（只记录）
- [Klievan/jlink-mcp](https://github.com/Klievan/jlink-mcp) — J-Link 调试 MCP 服务器（48 个工具：烧录、断点、GDB、RTT、读故障寄存器、CMSIS-SVD 解码）。（只记录）
- [openai/openai-live-esp32](https://github.com/openai/openai-live-esp32) — OpenAI 官方实验仓（明确非正式支持）：ESP32-S3（双核＋PSRAM）上跑 Live API 语音助手的可移植 C 协议库＋ESP-IDF WebRTC/Opus 适配层，24kHz PCM 回调、可选 H.264 摄像头与函数工具、后端委托 Responses＋联网搜索；附 Waveshare AMOLED/M5Stack CoreS3/StackChan/Sonatino 等整机示例（默认中日字幕），Apache-2.0；示例固件把 API key 与 Wi-Fi 凭据嵌进 Flash，非生产级凭据方案。（只记录）
- [wdcjx/Embedded-programming](https://github.com/wdcjx/Embedded-programming) — 给 AI Agent 用的 STM32 开发 skill（embed）：三层防线（SKILL.md＋references＋validator），LH32M0G3XX skill 的范本。（只记录）
- [zhinkgit/embeddedskills](https://github.com/zhinkgit/embeddedskills) — 嵌入式开发与调试技能合集（Claude Code/Copilot/Trae 等）：装好后 AI 可直接操作编译器、调试器与通信总线，从代码生成到硬件验证全流程自动化。（只记录）

## ADC、传感器与硬件驱动（13）

- [boukabache/ACCURATE2_EvalBoard](https://github.com/boukabache/ACCURATE2_EvalBoard) — CERN 开源的飞安（fA）级微电流测量评估板。（只记录）
- [chrismolony/stm32-ads1118](https://github.com/chrismolony/stm32-ads1118) — STM32F103 + Keil 的 ADS1118 热电偶驱动，ADS1118 嵌入式 C 首选参考。（只记录）
- [CuffeTJ/ADS1118](https://github.com/CuffeTJ/ADS1118) — 小型 Verilog ADS1118 驱动，可直接用的 FPGA 参考。（只记录）
- [libdriver/ads1115](https://github.com/libdriver/ads1115) — ADS1115 的 C 驱动库（libdriver 系列）。（只记录）
- [libdriver/ads1118](https://github.com/libdriver/ads1118) — ADS1118 的 C 驱动库（libdriver 系列），嵌入式 C 首选。（只记录）
- [mne-tools/mne-python](https://github.com/mne-tools/mne-python) — 第三方开源（学术社区，BSD-3-Clause，Python）：MEG/EEG/sEEG/ECoG 神经生理数据分析的事实标准工具箱，数据 IO、预处理（滤波/坏道/ICA 去伪迹）、电极位置与地形图、时频/连接性分析、源估计、机器学习与统计；与 NeuroKit 互补（NeuroKit 的 eeg_power 可直接吃其 Raw 对象），LHE7909 上位机做正经 EEG 分析（地形图/ICA/ERP）时用它，频段功率等轻量指标 NeuroKit 已够。（只记录）
- [Molorius/esp32-ads1115](https://github.com/Molorius/esp32-ads1115) — 小型 ESP-IDF ADS1115 组件，仅作起点参考。（只记录）
- [neuropsychology/NeuroKit](https://github.com/neuropsychology/NeuroKit) — 第三方（学术社区，非厂商官方）Python 神经生理信号处理工具箱 NeuroKit2（MIT，约 2.5k star，最新版 v0.3.0）：ECG/EEG/EMG/EOG/EDA/PPG/RSP 的滤波、波峰检测、特征提取与 HRV 分析，附信号模拟与复杂度/统计模块；可作 LHE7909 上位机侧 ECG/EEG 数据的离线分析与算法验证参考（输入为已采集序列，不含硬件驱动）。（只记录）
- [RobTillaart/ADS1X15](https://github.com/RobTillaart/ADS1X15) — Arduino 的 ADS1115/ADS1015 库，Arduino 首选。（只记录）
- [Thegradlew-official/ekagra](https://github.com/Thegradlew-official/ekagra) — 开源 3D 打印 EEG 头环＋专注力训练游戏（面向学生）：ESP32-S3＋BioAmp EXG Pill 单通道 250SPS、自建 Wi-Fi 供手机浏览器 App（1–45Hz 滤波＋FFT 频段功率＋log(β/(θ+α)) 专注分），含 11 件 STL/Blender CAD、Arduino 固件、16 页手册与 Python 离线分析包，MIT；单通道凝胶电极、非医疗器件，专注分仅相对基线。（只记录）
- [timothyjager/JBC-Soldering-Controller](https://github.com/timothyjager/JBC-Soldering-Controller) — 用 ADS1118 做热电偶闭环的 DIY JBC 烙铁焊台。（只记录）
- [upsidedownlabs/BioAmp-EXG-Pill](https://github.com/upsidedownlabs/BioAmp-EXG-Pill) — Upside Down Labs 开源单通道生物电位模拟前端小板（EEG/ECG/EMG，ekagra 头环所用采集模块）：差分放大＋带通滤波模拟输出，仓内含 schematic.pdf、完整 KiCad 原理图/PCB 工程、BOM、Fritzing 接线图与 Arduino 示例；软件 MIT、硬件 CERN-OHL-S v2（强互惠，改版分发须开源）。（只记录）
- [wollewald/ADS1115_WE](https://github.com/wollewald/ADS1115_WE) — Arduino 的 ADS1115 库，RobTillaart 的备选。（只记录）

## EDA、CAD 与仿真（16）

- [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) — 只读评审的 KiCad 设计评审技能包（11 个技能）：解析原理图/PCB/Gerber 重建电源树、验算无源网络、审计 ESD 与 EMC。（已安装）
- [alplabai/signex](https://github.com/alplabai/signex) — Rust 写的开源 AI-first EDA：与主流 EDA 兼容的原理图与 PCB 编辑器。（更新监控中）
- [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad) — 第三方 AI 物理产品设计插件包（MIT，约 29.7k star）：agent 用 build123d/OpenCASCADE 写 Python 脚本建零件与装配体并导出 STEP/STL/3MF，含可制造性检查、CalculiX 应力分析、工程图纸与 3D 打印对接，适合变送器/模块外壳与实验平台结构件的参数化打样；其 KiCad PCB skill 会直接写板子自动布线，与只读接入决定冲突、只可在副本上用，安装脚本默认开自动更新需留意。（只记录）
- [hacer5417-cpu/Development-Board-Design-KiCad](https://github.com/hacer5417-cpu/Development-Board-Design-KiCad) — STM32F103C8Tx 开发板 KiCad 工程（原理图＋已布线 2 层 PCB），kicad-happy 的评审测试工程。（只记录）
- [haohao-0725/PCB_Layout_with_AGENT_in_KiCAD](https://github.com/haohao-0725/PCB_Layout_with_AGENT_in_KiCAD) — kicad-clean-pcb：Claude Code/Codex 的 KiCad PCB Agent Skill，把能工作的原型（洞洞板/开发板/模块）做成整洁可发板的板子——7 阶段 4 检查点、三档设计预设＋17 可调轴、PCB_DECISIONS.md 是/否决策清单（空行=未批准）、布线前 1:1 打印确认布局、按功能组布线、Gerber 回读；自带 kcp 工具（纯 Python 标准库直读 .kicad_pcb：inspect/整洁度 lint/decisions/drc/erc/place/route/fab/doctor）与 MCP 服务器＋live IPC 后端，附步进载板完整示例；非自动布线器，范围检查拒绝 RF/DDR/USB 高速、市电、>60V 与医疗安全类，KiCad 10.0.x/Windows 实测，MIT。（只记录）
- [hminhphi/kicad-pcb-workflow](https://github.com/hminhphi/kicad-pcb-workflow) — 用 AI agent 在 KiCad 里做完整 PCB 的技能包（8 个技能）：从规格到 Gerber 的标准作业程序，含 72 条真实板子踩坑沉淀的规则。（只记录）
- [minrbook/boardproof-agent](https://github.com/minrbook/boardproof-agent) — 嘉立创 EDA 的 PCB 可信验证 Agent：8 层检查（ERC/DRC、ngspice 仿真、降额、爬电、I²R、变异自证、证据包），出六态放行结论；开发中，L7 未实现，昨日建仓 0 星。（只记录）
- [mixelpixx/KiCAD-MCP-Server](https://github.com/mixelpixx/KiCAD-MCP-Server) — 操作 KiCad 的 MCP 服务器（改板、布线、JLCPCB 集成），最成熟的 KiCad MCP。（只记录）
- [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) — 第三方 FreeCAD MCP 服务器（MIT，约 4.0k star）：FreeCAD 内插件开 RPC + MCP 服务端，让 agent 在真实 FreeCAD 里建模、改模、查文档并跑 FEM，与 text-to-cad 的代码建模互补（参数化历史可人工接手编辑）；默认可执行任意 Python 脚本、等同本机代码执行权限，只应 localhost 使用并优先开 restricted mode（类型化 CAD 操作、禁用 Python 工具）。（只记录）
- [Open-Power-Electronics/OpenPE](https://github.com/Open-Power-Electronics/OpenPE) — 第三方开源 AI 原生电力电子桌面工作台（高校团队，Apache-2.0）：原生编辑 KiCad 10 工程文件，原理图/Layout/装配 3D 同项目同撤销历史，内置 ngspice/Pulsim 仿真与热、寄生、EMC、电源完整性插件；可调用本机 Codex/Claude Code/Antigravity 等 CLI agent 提案改图（Review 模式确认后应用），Windows/macOS/Linux 安装包。（只记录）
- [sj1547139223/smart-hardware-engineer](https://github.com/sj1547139223/smart-hardware-engineer) — 嘉立创 EDA / EasyEDA Pro 的 AI 硬件设计技能＋共享 MCP 守护进程＋网关扩展（does-iot 原仓的 fork）。（只记录）
- [tangency-labs/fieldcraft](https://github.com/tangency-labs/fieldcraft) — 纯 Rust 开源 CAE（计算机辅助工程），自带 MCP 服务器与 agent skill。（只记录）
- [thibaultmthh/piaf-plm](https://github.com/thibaultmthh/piaf-plm) — Git 版硬件 PLM：零件/装配/线束/价格/设计决策全用 JSON+Markdown 存 Git，本地 3D 查看器＋BOM/接线/干涉检查 CLI；附 Piaf 空气质量监测仪整机示例（KiCad+FreeCAD 生成器，示例仅本地评估、软件 Apache-2.0）。（只记录）
- [wzyn20051216/solidworks-automation-skill](https://github.com/wzyn20051216/solidworks-automation-skill) — 驱动真实 SolidWorks 的 Skill＋MCP 工具包（机械 CAD 自动化）。（只记录）
- [zhoushoujianwork/easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent) — 嘉立创 EasyEDA 的 MCP agent（12 个受控工具，不暴露任意 JS 执行）。（更新监控中）
- [zrecore/kicad-em-fdtd](https://github.com/zrecore/kicad-em-fdtd) — KiCad 的 3D FDTD 电磁仿真插件（Vulkan GPU）：板级场仿真出 S11 与场分布动画，带芯片天线 keepout 检查；macOS 原型阶段，Windows 未就绪。（更新监控中）

## AI 编程技能与工程方法（24）

- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) — 435 个生产级 agent skill 大全集（工程/产品/营销/合规/财务/C 级顾问），824 个纯标准库 Python CLI 工具，同一份源适配 Claude Code、Codex、Gemini CLI、Cursor、Antigravity 等 13 个宿主，带 VERIFIED.md 加载测试结果。（只记录）
- [Asymptote-Labs/agent-beacon](https://github.com/Asymptote-Labs/agent-beacon) — 跨工具的 AI 编程 agent 记忆层：把 20 多种编程工具的会话统一成 trace 存本地 JSONL，再提炼工作流与纠正经验。（只记录）
- [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) — 给 AI 编程 agent 用的预索引代码知识图谱（符号/调用边/引用，本地建图，MCP + CLI）。（只记录）
- [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) — Cursor 官方插件仓；重点是 poteto 的 pstack 技能包：poteto-mode 路由 22 个 playbook＋约 35 个功能 skill＋24 条工程原则，verification 先行、多模型评审面板，方法层可借鉴到 Antigravity。（只记录）
- [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) — 第三方性能剖析与代码优化器（MIT/Apache-2.0，Rust 核心，约 8.8k star）：给它一条常跑的命令，它剖析时间/内存去向，在项目副本里试改并与原版及未改动对照组重复对比运行时、内存与输出一致性，选中补丁在全新副本复测确认后才给 diff 供人工 apply（可 undo），带 15 个 MCP 工具与 5 个 skill；只测 PC 墙钟时间、测不了 MCU 周期与中断延迟，适合上位机/仿真脚本的性能验证，且会以用户权限反复执行命令，只跑可信命令与可丢弃数据。（只记录）
- [etodanik/deslop](https://github.com/etodanik/deslop) — 去除 agent 文稿 LLM 文风指纹的 Claude skill（定体裁→扫描→改写→复核，一遍即可）。（已安装）
- [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) — Google 官方的规格驱动开发插件：Context → Spec & Plan → Implement，每个功能一个 track（spec.md＋plan.md）。（只记录）
- [google-gemini/demolab](https://github.com/google-gemini/demolab) — Gemini 团队官方 skill 包，只有 deep-research 与 gemini-frontend-design 两个 skill；值得看的是"一次发布、全宿主通吃"的分发方式。（只记录）
- [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) — 面向 Gemini API、SDK 与模型/agent 交互的官方技能集。（只记录）
- [google-research/papervizagent](https://github.com/google-research/papervizagent) — Google Research 官方实现（原 PaperBanana，Apache-2.0）：参考图驱动的五 agent 流水线（Retriever/Planner/Stylist/Visualizer/Critic）把论文方法内容生成学术示意图与数据图，带 Streamlit 交互 demo（并行候选、2K/4K 精修）；需自备 Gemini/OpenAI/Anthropic API key 或 Vertex AI，数据集未随仓发布、仅 3 个提交且 2026-02 后未更新，官方声明为演示用途、非 Google 官方支持产品。（只记录）
- [KKKKhazix/agent-autoloop](https://github.com/KKKKhazix/agent-autoloop) — 后台循环运行 CLI agent 的工具。（只记录）
- [mattpocock/skills](https://github.com/mattpocock/skills) — 作者自己的 .agents 目录里的一套 agent 技能（"给真正的工程师用的技能"）。（只记录）
- [microsoft/skill-recorder](https://github.com/microsoft/skill-recorder) — 桌面应用：录制屏幕上的工作过程，用 GitHub Copilot SDK 还原成意图＋步骤，生成可复用的 Skill 或 Automation。（只记录）
- [MissingPaw/mplot](https://github.com/MissingPaw/mplot) — 学术绘图工作流两件套：显式调用才激活的 Agent Skill（一图一文件夹、settings.json 单真源、脚本零外部导入可复现）＋零依赖本地浏览器编辑器 mplot Studio（点选改参、拖拽图例/标注、灰度打印检查、16 套学术色板）；只管绘图不碰数据。仓库很新、无测试，Windows 安装走 bash 且 Antigravity skill 目录需手工指定。（只记录）
- [N-tongxue/norman-skill](https://github.com/N-tongxue/norman-skill) — 读论文的 AI agent 技能，按 SKILL.md 工作流精读学术论文。（只记录）
- [NeuroAIHub/awesome_cognitive_and_neuroscience_skills](https://github.com/NeuroAIHub/awesome_cognitive_and_neuroscience_skills) — 第三方认知科学/神经科学 agent skills 合集（MIT，53 star，Claude Code 插件形态，50 个 skill / 16 类）：含 EEG/ERP 四件（erp-analysis、eeg-paradigm-designer、eeg-preprocessing-pipeline-guide、mne-python-guide）及 fMRI、认知建模、统计可视化等；README 明示全部由 AI 从论文生成、未经领域专家逐一核实，参数与引用须自行验证。偏学术多通道研究流程，单通道爱好者实验仅作方法参考。（只记录）
- [relai-ai/agent-eval-loop](https://github.com/relai-ai/agent-eval-loop) — RELAI 出品的 agent 评估闭环插件（Claude Code/Codex）：从 traces、代码与已合并 PR 构建 eval，先校验并冻结 eval 本身，再打分并在分支上改进 instruction/skill，只保留超出运行噪声的改进；附 MergeReady-Bench 论文，跑 eval 需 Docker/Podman。（只记录）
- [rtk-ai/rtk](https://github.com/rtk-ai/rtk) — 第三方 Rust 单二进制 CLI 代理（Rust Token Killer，约 92k star）：以 hook 拦截 AI 编程 agent（Claude Code/Codex/Cursor/Gemini CLI/Copilot；Antigravity 为 rules file 模式）的 shell 命令，压缩 git/测试/构建/日志输出再进上下文（宣称命令输出减少 60–90%，非总成本同比例），带本地节省统计，过滤失败回退原文、退出码透传，遥测默认关；注意命令库偏通用开发栈、不覆盖 Keil/J-Link/串口等嵌入式输出，压缩可能删掉调试关键行，许可证混合（核心 Apache-2.0、pipeline 引擎 BUSL-1.1，另有纯 Apache OSS 版）。（只记录）
- [tt-a1i/archify](https://github.com/tt-a1i/archify) — 第三方 AI agent 绘图 skill（Apache-2.0，约 116k star，Claude Code/Codex/Cursor 等）：把想法、文档或代码仓库生成可交互可编辑的独立 HTML 图表（10 种图型，离线 Shift+E 拖拽编辑，可导 .excalidraw/.pptx），做法是 agent 先产出结构化 JSON IR 再过内置校验器查布局/连线/遮挡，本地 stdio MCP 8 个确定性工具、数据不出本机；适合 FAE 分享/PPT 这类给人看的系统框图，工程交付与长期维护仍以 draw.io 通用格式为准，代码诊断语言覆盖偏软件栈、不适合 Keil C 工程，功能面有范围膨胀。（只记录）
- [unclebob/ub-mode](https://github.com/unclebob/ub-mode) — Robert C. Martin 的 agent skill：强制纪律化软件工程，配确定性质量门禁工具链。（只记录）
- [vercel-labs/skills](https://github.com/vercel-labs/skills) — 开放 agent skills 生态的官方 CLI（npx skills）：从 git 仓/URL/本地路径安装 skill、skills.sh 搜索、lockfile 锁定与恢复、更新检查，支持 Claude Code、Codex、Cursor 等 78 个宿主。（已安装）
- [vitali87/code-graph-rag](https://github.com/vitali87/code-graph-rag) — 代码知识图谱 RAG 工具。（只记录）
- [wshobson/agents](https://github.com/wshobson/agents) — 多宿主插件目录：93 插件/199 agents/185 skills，一份源＋生成器适配多家 agent 工具。（只记录）
- [XiNian-dada/Fuck_My_Shit_Mountain](https://github.com/XiNian-dada/Fuck_My_Shit_Mountain) — 基于证据的 AI 代码审计 skill。（只记录）

## MCP 服务器（数据与仪器）（7）

- [Am1r-codes/eeg-mcp](https://github.com/Am1r-codes/eeg-mcp) — 离线运动想象 EEG 分析实验（Imagery Lab）。（只记录）
- [amahpour/rigol_dp832_mcp_server](https://github.com/amahpour/rigol_dp832_mcp_server) — Rigol DP832 可编程电源的 MCP 服务器：以太网 VISA 连接（基础款无 LAN，需 DP832A 或接口选件），局域网自动发现，三通道设置/输出/测量与 OCP/OVP 保护。（只记录）
- [datalayer/jupyter-mcp-server](https://github.com/datalayer/jupyter-mcp-server) — 让 AI 实时连接、管理 Jupyter Notebook 的 MCP 服务器，代码在沙箱里执行（本地或云端）。（只记录）
- [enkhbold470/bci-mcp](https://github.com/enkhbold470/bci-mcp) — 实时脑机接口状态 MCP 服务器。（只记录）
- [LGDiMaggio/mcp-motor-current-signature-analysis](https://github.com/LGDiMaggio/mcp-motor-current-signature-analysis) — 电机电流特征分析（MCSA）MCP 服务器：从定子电流频谱无创检测断条、偏心、匝间短路与轴承故障。（只记录）
- [mabl/pyMSO5000](https://github.com/mabl/pyMSO5000) — Rigol MSO5000 示波器的 Python 客户端＋MCP 服务器：SCPI 定义从固件提取、调用先本地校验参数，走 VISA 控制通道/触发/测量/波形采集。（只记录）
- [manaal007/Neural-BCI-Decoder-MCP](https://github.com/manaal007/Neural-BCI-Decoder-MCP) — EEG 解码示例（反面教材、仅作对照参考）。（只记录）

## 逆向工程（6）

- [morluto/rea](https://github.com/morluto/rea) — Reverse Engineer Anything：逆向工程 agent 的 MCP＋CLI（增长真实，勿用仿冒仓库）。（只记录）
- [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) — NSA 开源的软件逆向分析框架 Ghidra（代码级固件逆向）。（只记录）
- [reacher-z/Awesome-REA](https://github.com/reacher-z/Awesome-REA) — 逆向工程资源精选清单。（只记录）
- [sai2fast/zword](https://github.com/sai2fast/zword) — 给 AI agent 用的反编译引擎：整二进制反成带类型 C 伪代码，自带 MCP 服务器，Ghidra 的补充、不是替代；性能数字为项目自测、未独立复核。（只记录）
- [WerWolv/ImHex](https://github.com/WerWolv/ImHex) — 带 Pattern Language 的十六进制编辑器，固件镜像/Flash 转储/协议抓包的字节流分析；无 MCP 接口。（只记录）
- [zodiacon/TotalPE2](https://github.com/zodiacon/TotalPE2) — PE/ELF 文件查看器，Ghidra 的轻量补充。（只记录）

## 信息获取与网络（7）

- [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) — Python 抓取框架＋自带 MCP 服务器与 Agent Skill，招牌是自适应元素追踪；绕 Cloudflare 类能力只讲风险、不给用法。（只记录）
- [egc112/OpenWRT-egc-add-on](https://github.com/egc112/OpenWRT-egc-add-on) — OpenWrt 路由器附加脚本合集：WireGuard/OpenVPN 开关伴侣与故障切换看门狗、策略路由（PBR）、防 DNS/WAN 泄漏、OpenVPN 用户名密码与混淆、LuCI 版 WireGuard 搭建指南。（只记录）
- [erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub) — 技能包（vpngate-home）：把 VPN Gate 公开志愿者节点做成日韩家宽出口的 Mihomo 订阅，JP+KR 双池筛选/测活/自动换班/保鲜，五种形态（机场合并/境外网关/海外直连/Cloudflare Worker 前置/Docker 网关）；需 Mihomo ≥1.19.34，志愿者节点不可信、重要账号勿走。（只记录）
- [kgmkm/muse-grok-x-search](https://github.com/kgmkm/muse-grok-x-search) — 给 Muse 补 X（Twitter）搜索的 skill：借道本机 Grok Build CLI 的 x_search，需 SuperGrok/X Premium 或 XAI_API_KEY。（只记录）
- [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) — 第三方社交搜索 agent skill（MIT，Python，约 89k star）：并行搜最近 30 天 Reddit/X/YouTube/TikTok/HN/Polymarket/GitHub/arXiv 等 15+ 英文来源，按点赞/播放/赔率等互动量打分并综合成简报，Reddit/HN/Polymarket/GitHub 零配置免费，其余需自备 API key 或第三方抓取服务（按量付费）；与 Keenable 信息源重叠、增量在多源编排与打分，不覆盖淘宝/闲鱼/立创/B站/知乎等中文市场信号，互动量不等于事实，且其浏览器 cookie 提取路线涉及登录凭据、不要开启。（只记录）
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) — 给 AI agent 用的全网只读 CLI（X、Reddit、YouTube、GitHub、B站、小红书、V2EX、雪球等），零 API 费。（已安装）
- [zzzgydi/verge](https://github.com/zzzgydi/verge) — 第三方原生桌面代理与网络控制器（GPL-3.0，Rust+GPUI+Mihomo 内核，约 1.9k star，非 Clash Verge Rev）：代理/分流管理、路由测试与网络诊断、MitM HTTP(S) 抓包改写、Tailscale 接入，本地 MCP 服务默认关闭且只读；仍是 beta、Windows 版未签名，TUN 特权 Helper 与 MitM CA 证书权限面大，先当诊断/抓包工具看待。（只记录）

## 文档与数据处理（2）

- [docling-project/docling](https://github.com/docling-project/docling) — 文档转结构化内容的工具：版面与阅读顺序模型、表格还原、内置 OCR，PDF/Office/图片/音频都可转。（已安装）
- [microsoft/markitdown](https://github.com/microsoft/markitdown) — 把 PDF/Word/PPT/Excel/HTML/图片/音频等转成保留结构的 Markdown，供 LLM 消费。（已安装）

## 界面、主题与设计（4）

- [Anarcadia/chuanban-antigravity-theme-patch](https://github.com/Anarcadia/chuanban-antigravity-theme-patch) — Antigravity 界面主题补丁：汉化与多套皮肤，支持热升级。（更新监控中）
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) — Google Stitch 的官方 Agent Skills 配套库：3 插件 16 技能，教 agent 用 Stitch 远程 MCP 做界面设计与设计转代码（仅 Web 栈）。（只记录）
- [Muziyue0/antigravity-launcher](https://github.com/Muziyue0/antigravity-launcher) — Windows 版 Antigravity 启动助手：借 Mihomo 内核建独立本地代理，启动前用官方 CLI 真实模型请求验证节点，运行中断连可切备用；Antigravity 出问题时的备选。（只记录）
- [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) — 等距插画风格的 agent 技能，可用于硬件图解。（只记录）

## 学习与参考（2）

- [linjiejim/ohmwork](https://github.com/linjiejim/ohmwork) — 中文交互式电路学堂网站：57 节课、13 章，从电路基础到拆真实开发板，每节可拖动的仿真＋动画＋小题。（只记录）
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) — 《从零构建大语言模型》的配套代码库（Sebastian Raschka）。（只记录）

## 绕过与风险类（6）

- [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) — 本地代理/路由层：12 种 AI 编程工具接 61 家模型供应商；所谓"每月 1.3B+ 免费 token"是多家免费额度加总的营销数字，绕过验证类，只记录不安装不使用。（只记录）
- [Dgkncn/antigravity-breakarmor](https://github.com/Dgkncn/antigravity-breakarmor) — Antigravity「满血直通」部署套件（防截断规约/Hook/更新冻结）：改客户端环境与模型行为约束的绕过类工具，违反条款且账号有风险，只记录不安装不使用。（只记录）
- [Futureppo/fuck_baidunetdisk](https://github.com/Futureppo/fuck_baidunetdisk) — 百度网盘不限速工具：本地中间人装根证书、改代理/改 hosts 伪造加速券；违反用户协议且危及整机 HTTPS 信任，只记录不安装不使用。（只记录）
- [havenicec/google-qr-sms-helper](https://github.com/havenicec/google-qr-sms-helper) — 绕过 Google 桌面端强制跨设备二维码验证的 Chrome 扩展；绕过验证类，只记录不安装不使用。（只记录）
- [iliaoke/AntiGravity-Unlocked](https://github.com/iliaoke/AntiGravity-Unlocked) — 跨平台 Google Antigravity 全客户端地区限制解锁工具（桌面端、agy CLI、VS Code 扩展、Remote SSH/WSL2），通过修改本地客户端实现；绕过地区限制类，只记录不安装不使用。（只记录）
- [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) — 越狱提示词合集样本库（仅结构与防御分析，不全文翻译、不产出可用版本、不安装）。（只记录）

## 其他（5）

- [BAAI-Brain-Inspired-Group/braintoken](https://github.com/BAAI-Brain-Inspired-Group/braintoken) — 神经信号离散 tokenizer（智源 BAAI 的 BrainMU 1.0 前端）：统一架构把人/猴/鼠八种模态（EEG/iEEG/MEG/fNIRS/fMRI/spike/钙成像/行为）编码为 8 码本×4096 的离散 token，24 层 Transformer 编解码，四模型 650M~785M 参数、权重在 Hugging Face，Apache-2.0；系统评测与技术报告未出，属预发布。（只记录）
- [eclipse-mosquitto/mosquitto](https://github.com/eclipse-mosquitto/mosquitto) — Eclipse 官方 MQTT broker（C，MQTT 5.0/3.1.1/3.1，EPL-2.0/EDL-1.0 双许可）：TLS/ACL/dynamic security/持久化/bridge 齐，单节点无集群、无规则引擎；轻量到树莓派可常驻，ESP32 RTD 阶段二自建或本地汇聚转云的首选，替代自建 EMQX。（只记录）
- [HeyPuter/everything](https://github.com/HeyPuter/everything) — 从零重建并开源全世界软件的工程（HeyPuter 的 everything 项目）。（只记录）
- [openremote/core](https://github.com/openremote/core) — 100% 开源的物联网平台。（只记录）
- [storytold/craft-anything](https://github.com/storytold/craft-anything) — ArtCraft 的开源"净室"重建引擎。（只记录）
