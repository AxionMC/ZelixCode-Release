# ZelixCode

ZelixCode 是一款面向编程与自动化任务的 **Agent 智能体** 产品，提供 CLI 命令行版本与 Windows 桌面版，帮助开发者在终端或桌面环境中使用智能体能力完成代码相关任务。

> 说明：Agent 可能会读取项目文件、生成代码或执行命令。请在可信项目中使用，并在执行高风险操作前人工确认。

## 功能定位

- **Agent 智能体**：围绕编程任务提供智能体交互与自动化能力
- **CLI 版本**：适合终端用户、服务器环境和自动化工作流
- **Windows 桌面版**：提供图形化安装包，适合桌面端直接使用
- **多环境安装**：国内用户可使用 npmmirror 镜像加速安装，海外用户可直接使用 npm 官方源

## 安装方式

### 1. CLI 版本（推荐开发者使用）

安装前请确保已安装 **Node.js** 与 **npm**。

#### 国内用户（使用 npmmirror 镜像）

```bash
npm install -g zelixcode-cli@latest --registry=https://registry.npmmirror.com
```

#### 海外用户

```bash
npm i zelixcode-cli
```

> 如需在海外环境全局使用 CLI 命令，可使用：
>
> ```bash
> npm i -g zelixcode-cli
> ```

### 2. Windows 桌面版

Windows 用户可直接下载桌面版安装包：

**下载地址：**

https://github.com/AxionMC/ZelixCode-Release/releases

进入 Releases 页面后，选择最新版本中的 Windows 安装包（如 `.exe` 或 `.msi`），下载后双击安装即可。

## 快速开始

### CLI 版本

安装完成后，在终端查看帮助信息：

```bash
Zelix --help
```

> 启动命令为 `Zelix`，注意首字母大写。具体参数与子命令以 `--help` 输出为准。

进入你的项目目录后，启动 Agent 智能体：

```bash
cd your-project
Zelix
```

### Windows 桌面版

1. 打开 [Releases 下载页面](https://github.com/AxionMC/ZelixCode-Release/releases)
2. 下载最新 Windows 安装包
3. 双击安装并启动 ZelixCode
4. 按桌面端界面提示配置并使用 Agent 智能体

## 验证安装

CLI 安装后可通过 npm 查看全局安装情况：

```bash
npm list -g zelixcode-cli
```

如果能看到 `zelixcode-cli` 版本号，说明安装成功。

然后运行：

```bash
Zelix --help
```

确认 CLI 启动命令可用。

## 常见问题

### 国内安装速度慢或失败？

请使用国内镜像命令：

```bash
npm install -g zelixcode-cli@latest --registry=https://registry.npmmirror.com
```

### 海外用户如何安装？

```bash
npm i zelixcode-cli
```

如需全局命令：

```bash
npm i -g zelixcode-cli
```

### Windows 桌面版在哪里下载？

请访问：

https://github.com/AxionMC/ZelixCode-Release/releases

选择最新 Release 中的 Windows 安装包下载。

### 安装后找不到 `Zelix` 命令？

请先确认 Node.js 与 npm 已正确安装，并检查 npm 全局 bin 目录是否已加入系统 `PATH`。然后运行：

```bash
Zelix --help
```

查看可用命令。注意命令为 `Zelix`，首字母大写。

## 相关链接

- Windows 桌面版下载：https://github.com/AxionMC/ZelixCode-Release/releases
- CLI 包名：`zelixcode-cli`
- CLI 启动命令：`Zelix`
- 国内 npm 镜像：https://registry.npmmirror.com

## 安全提示

ZelixCode 作为 Agent 智能体，可能在任务执行过程中访问项目文件、生成代码或调用命令。建议：

- 仅在可信项目与可信环境中使用
- 执行删除、覆盖、发布、部署等高风险操作前人工确认
- 不要将密钥、令牌等敏感信息直接写入提示词或公开仓库

## License

请以仓库实际 License 文件为准。
