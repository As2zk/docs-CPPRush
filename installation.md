# 📥 安装说明

::: warning 免责声明
⚠️ 本项目仅用于学习和研究，不得用于商业用途。使用本工具产生的任何问题与作者无关。

⛔ 未经许可，请勿在各大社交平台媒体传播、倒卖或用于商业用途

🚫 **严禁任何人在官方和社团面前跳脸**，否则我们保留追究法律责任的权利。
:::

## 💻 选择平台与架构

CPPRush 提供 Windows、macOS 和 Linux 发行版，每个平台均提供 amd64（x86_64）和 arm64 文件。请根据自己的操作系统和处理器架构下载，系统版本要求以发行说明为准。

| 操作系统 | amd64（Intel / AMD 64 位） | arm64（ARM 64 位） |
|----------|--------------------------|-------------------|
| Windows | [CPPRush-windows-amd64.exe](https://github.com/As2zk/CPPRush/releases/latest/download/CPPRush-windows-amd64.exe) | [CPPRush-windows-arm64.exe](https://github.com/As2zk/CPPRush/releases/latest/download/CPPRush-windows-arm64.exe) |
| macOS | [CPPRush-macos-amd64](https://github.com/As2zk/CPPRush/releases/latest/download/CPPRush-macos-amd64) | [CPPRush-macos-arm64](https://github.com/As2zk/CPPRush/releases/latest/download/CPPRush-macos-arm64) |
| Linux | [CPPRush-linux-amd64](https://github.com/As2zk/CPPRush/releases/latest/download/CPPRush-linux-amd64) | [CPPRush-linux-arm64](https://github.com/As2zk/CPPRush/releases/latest/download/CPPRush-linux-arm64) |

普通 Intel / AMD 电脑选择 amd64；Apple 芯片（M 系列）Mac 和其他 ARM 设备选择 arm64。上述链接指向最新发行版的对应文件。

## 📦 下载安装

CPPRush 当前为闭源软件，仅公开发布发行版。请从 [GitHub Releases](https://github.com/As2zk/CPPRush/releases) 下载程序，并阅读对应版本的发布说明。

::: warning 使用前须知：云控与数据上报
CPPRush、XM_Ticket、qigumi-ticket 和 BiliRush 均已统一接入云控与数据上报功能，会接收云端控制信息并向服务端上报数据。请在运行任一项目前阅读[用户协议](/privacy/eula)和[隐私政策](/privacy/policy)。如不接受上述功能，请勿启动或继续使用程序。
:::

<div class="steps-container">
  <div class="step-item active">
    <div class="step-number">1</div>
    <div class="step-title">查看发行版</div>
  </div>
  <div class="step-item">
    <div class="step-number">2</div>
    <div class="step-title">下载程序</div>
  </div>
  <div class="step-item">
    <div class="step-number">3</div>
    <div class="step-title">运行程序</div>
  </div>
</div>

### 下载程序

1. 打开[发行版页面](https://github.com/As2zk/CPPRush/releases)，在 **Assets** 中选择与系统和架构匹配的可执行文件，也可使用上表中的下载链接。
2. 将文件放入有读写权限的独立文件夹，便于保存配置和日志。
3. 按下面对应平台的步骤启动程序，无需安装开发环境或自行编译。

### 自助授权

自助授权地址：[https://cppticketpolicy.ahanszkmiku.com/](https://cppticketpolicy.ahanszkmiku.com/)。请按照授权页面的提示完成操作。

### Windows

双击下载的 `CPPRush-windows-amd64.exe` 或 `CPPRush-windows-arm64.exe` 即可启动。如果窗口打开后立即关闭，可在文件所在目录打开 PowerShell 运行，以查看错误信息。例如 amd64 版本：

```powershell
.\CPPRush-windows-amd64.exe
```

arm64 版本请使用 `CPPRush-windows-arm64.exe`。

### macOS

在文件所在目录打开终端，添加执行权限后运行。Apple 芯片（M 系列）Mac 使用：

```bash
chmod +x ./CPPRush-macos-arm64
./CPPRush-macos-arm64
```

Intel Mac 请将两条命令中的文件名替换为 `CPPRush-macos-amd64`。

### Linux

在文件所在目录打开终端，添加执行权限后运行。amd64 版本使用：

```bash
chmod +x ./CPPRush-linux-amd64
./CPPRush-linux-amd64
```

ARM 64 位设备请将两条命令中的文件名替换为 `CPPRush-linux-arm64`。

<style scoped>
/* 步骤指示器样式 */
.steps-container {
  display: flex;
  justify-content: space-between;
  margin: 2rem 0;
  position: relative;
}

.steps-container::before {
  content: '';
  position: absolute;
  top: 20px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--vp-c-divider);
  z-index: 1;
}

.step-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  z-index: 2;
  flex: 1;
}

.step-number {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: var(--vp-c-default-3);
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
  color: var(--vp-c-text-2);
  margin-bottom: 8px;
}

.step-title {
  font-size: 0.9rem;
  text-align: center;
}

.step-item.active .step-number,
.step-item.complete .step-number {
  background-color: var(--vp-button-brand-bg);
  color: #fff;
}

</style>
