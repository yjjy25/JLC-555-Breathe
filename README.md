# 555 呼吸灯板

用一块小板验证嘉立创 EDA 专业版 CLI 的器件检索、原理图、PCB 和制造文件导出流程。目标是单节锂离子电池供电，通过 USB Type-C 从 5 V 充电，红灯亮度连续起伏。使用硬件定时器，无需写入固件。

这是[报名前的 CLI 练习](https://oshwhub.com/activities/ai-hardware-tool-ecosystem)，与正式参赛项目分开记录。每个功能在完成并检查后提交。当前状态见[目标验收表](docs/acceptance.md)。

## 环境自检

1. 安装 [嘉立创 EDA 专业版桌面客户端](https://lceda.cn/page/download) 和 Python 3.10 或更新版本。此次采用 Windows x64 专业版 4.1.128。
2. 若用智能助手操作，按[官方 CLI Skill](https://github.com/easyeda/easyeda-cli-skill) 的说明安装并运行自带的探测脚本。
3. 打开客户端，在项目根目录执行下面的命令。脚本仅读取帮助和连接状态。若客户端未在 PATH 中，可用参数指定可执行文件。

~~~powershell
python tools/check_cli.py
python tools/check_cli.py --exe "D:/EDA/lceda-pro.exe"
~~~

预期打印客户端版本、运行模式与连接状态。版本至少 4.1.118 且编辑器已连接、版本匹配时退出码为 0。安装后若旧终端找不到命令，可重开终端或使用探测脚本返回的实际路径。

## 电池使用边界

仅考虑带过充、过放和过流保护的单节 4.20 V 锂离子电池组。接电池前须核对正负极、充电规格和保护板。未经实物验证的工程请勿直接批量生产。

#嘉立创EDA AI生态热身赛
## USB-C 供电与充电

下载整个仓库，用专业版打开 [硬件工程](hardware/JLC-555-Breathe.eprj3)，保留同级目录。查看[原理图](outputs/schematic.svg)和[从原理图导出的 Protel2 网表](outputs/schematic.net)。当前提交先完成电源部分，PCB 尚未布局。

~~~powershell
python -m unittest discover -s tests -p "test_power.py" -v
~~~

只需 Python 标准库。预期 4 项通过。依次核对 USB-C 正反插所需的两个独立下拉、充电与指示灯、供电切换，以及故意断开 CC2 的反例。检查直接读取网表，若编辑原理图，应先重新导出 Protel2 网表再运行。

- J1 用于 5 V 输入。R1 和 R2 分别将 CC1 和 CC2 经 5.1 kΩ 下拉，无数据及 PD 功能。F1 为输入自恢复保险丝。
- U1 选用 [MCP73831T-2ACI/OT](https://ww1.microchip.com/downloads/aemDocuments/documents/APID/ProductDocuments/DataSheets/MCP73831-Family-Data-Sheet-DS20001984H.pdf)。按手册第 5 章公式，12 kΩ 对应标称恒流 1000 / 12 ≈ 83 mA。J2 的 1 脚为 BAT 正极，2 脚为 GND。黄灯 D2 指示充电状态。
- 参考 [Microchip AN1149](https://ww1.microchip.com/downloads/en/AppNotes/01149c.pdf) 的分流供电电路。正常接入 5 V 后由 D1 供灯，Q1 截止。拔线后 R5 拉低栅极，Q1 导通。SW1 仅切换灯光。这个电路没有电芯温度检测，没有反接保护。不要使用裸电芯，也不要仅凭插头形状判断极性。
