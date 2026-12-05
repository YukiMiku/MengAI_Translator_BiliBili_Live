# AI萌译酱 — 萌AIちゃん

[日本語](README.md) | **简体中文**

一款将bilibili直播弹幕**实时翻译成日语的Windows桌面应用**。

通过拼音注音辅助阅读中文弹幕，并在同一界面展示礼物、SC和入场通知。应用界面支持中文与日文切换。

[下载安装器](https://raw.githubusercontent.com/YukiMiku/MengAI_Translator_BiliBili_Live/main/install.bat) · [下载发布版](https://github.com/YukiMiku/MengAI_Translator_BiliBili_Live/releases/latest) · [查看源码](./AI萌译酱-1.5.3-源码/)

## 主要功能

- **实时翻译** — 支持DeepSeek、ChatGPT、OpenAI兼容API、Ollama等服务，也可翻译中日混合弹幕。
- **拼音注音** — 为中文正文和听众昵称添加拼音，辅助阅读。
- **礼物、SC与入场通知** — 与弹幕集中展示，并高亮舰长、提督、总督入场。
- **用语集与预设** — 登记专有名词译法，支持从弹幕自动录入词库，以及保存和切换设置。
- **适合直播的显示方式** — 可调整字号、主题和背景，也可通过OBS自定义浏览器停靠窗口查看。

## 运行环境

**Windows 10 / 11（64位）**。使用安装器时，无需另外安装Python。

翻译功能需要配置所选服务的API Key、登录网页版，或准备本地Ollama环境。

## 安装

1. 通过上方链接保存 **`install.bat`**，放在`D:\MengAI\`等仅含英文字母、数字的路径中。如果链接打开后显示文本，请使用浏览器的保存功能将其保存为文件。
2. 运行`install.bat`，安装器会从GitHub Releases下载程序，在同级目录下创建`萌AIちゃん`文件夹。
3. 通过安装器创建的**桌面快捷方式**启动。

更新时再次运行同一个`install.bat`即可。设置、词库等`data/`内容会保留，但重要数据仍建议提前备份。

## 开始使用

1. 选择翻译服务并填写所需连接信息。
2. 输入bilibili直播间房间号，点击“连接”。
3. 查看连接后收到的新弹幕。程序不会读取历史弹幕。

也可以先用“测试弹幕”检查显示和翻译流程。B站登录为可选项，但未登录时听众昵称可能被打码。

请勿向他人分享API Key或SESSDATA。翻译效果及连接情况会受到所选服务和bilibili平台规则、使用状况的影响。

## 许可证

[MIT License](LICENSE) · Copyright © 2026 YukiMiku

拼音数据使用pypinyin。第三方组件的许可请参阅各自随附的许可证文件。

## 源码版使用说明

### 所需环境

- Windows 10 / 11（64位）。
- python.org官方Python 3.9及以上。安装时勾选 **tcl/tk and IDLE** 和 **Add python.exe to PATH**。

### 启动步骤

1. 通过GitHub的 **Code → Download ZIP** 下载并解压，打开[`AI萌译酱-1.5.3-源码`](./AI萌译酱-1.5.3-源码/)文件夹。
2. **双击`start.bat`**。也可以在该文件夹中打开终端并运行：

   ```bat
   python app.py
   ```

3. 配置翻译服务，输入房间号并点击“连接”。

### 自检方法

运行同一文件夹中的 **`check.bat`**，或在终端执行：

```bat
python selfcheck.py
```

如果出现`[FAIL]`，请检查对应项目和错误内容。

### 排错方法

- **找不到Python**：检查Python是否已安装，以及PATH是否正确配置。
- **无法导入tkinter**：使用官方Python安装器补装tcl/tk组件。
- **文件缺失或启动后立即退出**：请解压完整文件夹，包括`lib/`、`public/`和`data/`，不要只复制`app.py`。查看`start.bat`窗口保留的错误和自检结果。
- **翻译或连接失败**：检查API地址、模型名、密钥、房间号和网络；使用网页版时，还需检查专用浏览器中的登录状态。

### 其他补充说明

- pypinyin已随源码附带，基本运行不需要额外执行pip安装。Pillow为可选组件，用于支持部分背景图片格式等功能。
- 设置、用语集、预设等保存在`data/`中，更新或迁移前请备份。加密保存的API Key和登录信息在更换Windows用户或电脑后需要重新输入。
- 更多内容请参阅[源码版中文README](./AI萌译酱-1.5.3-源码/README.md)。
