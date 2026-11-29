# Sengo ChatGPT Connector

这是 Chrome 扩展 [WhatsApp & Teams Translator](https://chromewebstore.google.com/detail/lblfdchlhephmpjhaoealdncgifphkco) 的登录组件，用于连接符合条件的 ChatGPT 账号。使用 API Key 翻译时，只安装 Chrome 扩展即可。

## Mac 安装

支持 macOS 13.5 及以上，适用于 Apple 芯片和 Intel Mac。

1. 从 [GitHub Releases](https://github.com/sengozhao/whatsapp-teams-translator-downloads/releases/tag/v3.0) 下载 `sengo-chatgpt-connector-3.0-macos-universal.zip`，解压后双击 **Sengo ChatGPT Connector.app**。
2. 在安装界面选择 **安装或更新**。组件会为当前 Mac 用户完成安装。
3. 回到 Chrome 扩展的 **模型与连接**，选择 **ChatGPT 订阅**，点击 **继续使用 ChatGPT** 完成登录。

### macOS 提示无法验证 App

3.0 使用 Apple Development 证书签名，尚未经过 Apple 公证。仅当你已确认文件来自本仓库、并核对下载页的 SHA-256 后，再决定是否允许打开。看到「无法验证」时，可以按以下步骤操作。

1. 在拦截弹窗点击 **完成**。
2. 打开 **系统设置 → 隐私与安全性**，向下滚动到 **安全性**。
3. 找到 **Sengo ChatGPT Connector.app** 的拦截提示，点击 **仍要打开（Open Anyway）**。
4. 按系统提示验证身份，再确认打开。进入安装界面后点击 **安装或更新**。

「仍要打开」通常在最近一次尝试启动后约一小时内出现。若过时，重新双击 App 后回到系统设置查看。受组织管理的 Mac 可能由管理员限制此选项。遇到明确的恶意软件警告时，应停止安装。[Apple 官方说明](https://support.apple.com/zh-cn/guide/mac-help/mh40617/mac)

可用 `shasum -a 256 文件名.zip` 查看 ZIP 的 SHA-256，并与同版本下载页的 `.sha256` 文件比对。

### 卸载

如需撤销账号授权，先到扩展的 **模型与连接** 点 **断开连接**。然后打开 **Sengo ChatGPT Connector.app**，选择 **卸载**。

## Windows

现有 Chrome 商店版本在 Windows 上提供 API Key 翻译。Windows 的 ChatGPT 订阅连接需要同时更新扩展和登录组件。

## 反馈

欢迎在 [GitHub Issues](https://github.com/sengozhao/whatsapp-teams-translator-downloads/issues) 反馈。请注明系统版本、Chrome 扩展版本、组件版本，以及看到的错误文字。请勿附上 API Key、登录凭据或私人聊天内容。
