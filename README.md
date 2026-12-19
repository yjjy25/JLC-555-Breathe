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
