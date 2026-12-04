# Claude 桌面端安装：照着做即可

更新：2026-12-04。已根据同事反馈成功的安装过程补充 PowerShell 步骤。
适用：Windows 11 x64，已有可用的 Claude CLI 和 CC Switch。
安装版本：Claude Desktop 4.23118.1.0；配套运行文件 2.1.321。无需重装原 CLI。

## 第一步：解压文件

右键下载的 ZIP，选择“全部解压缩”。把里面的 Claude-Desktop-Colleague 文件夹放到 E 盘根目录。

打开文件夹后，应能看到：

E:\Claude-Desktop-Colleague\scripts\01-Install-Desktop.ps1
E:\Claude-Desktop-Colleague\scripts\02-Repair-Runtime.ps1
E:\Claude-Desktop-Colleague\installers\Claude-4.23118.1.0-x64.msix
E:\Claude-Desktop-Colleague\runtime\ClaudePayload-2.1.321.zip

不要在 ZIP 预览窗口里运行，也不要多套一层同名文件夹。没有 E 盘可放到其他盘，但下面 cd 命令需改成实际路径。

## 第二步：打开 PowerShell，检查脚本策略

开始菜单搜索 Windows PowerShell，正常打开即可，使用自己平时工作的账号，不需要切换到管理员账号。

下面每个代码框都可以整体复制，粘贴进 PowerShell 后按回车。不要复制 PS E:\...> 等提示符。

```powershell
cd 'E:\Claude-Desktop-Colleague'
Get-ExecutionPolicy -List
```

如果 MachinePolicy 和 UserPolicy 都是 Undefined，继续执行：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

这只在当前 PowerShell 窗口临时允许运行脚本，关闭窗口后失效，不永久修改系统策略。此窗口暂时不要关。若中途关闭后重新打开，需要再次进入文件夹、检查策略并执行这条临时命令。

本次成功电脑的五个 Scope 全部为 Undefined；这种情况下 Windows 默认仍会禁止脚本，所以必须补上这一小步。

如果 MachinePolicy 或 UserPolicy 不是 Undefined，不套用本步骤放行；把策略输出交给 IT 确认。若临时命令报错，也先停止并保留报错。

## 第三步：安装桌面程序

在同一个 PowerShell 窗口执行：

```powershell
& '.\scripts\01-Install-Desktop.ps1'
```

等待完成，期间不要关闭窗口。然后执行：

```powershell
Get-AppxPackage -Name Claude | Select-Object Name, Version
```

应显示 Claude，版本 4.23118.1.0。已安装这个版本时，脚本会直接提示，无需重复安装。若显示其他版本或出现红字错误，先停止，不强制降级。

## 第四步：在已有 CC Switch 中配置桌面端

1. 打开 CC Switch。
2. 选择“Claude Desktop”页面，注意不是“Claude / Claude Code”页面。
3. 使用“从 Claude Code 导入供应商”功能；如果已经存在相同供应商，直接选择它。
4. 检查接口、API Key、模型名与自己原先能用的 CLI 配置一致。DeepSeek / GLM 等模型启用“模型映射”。
5. 点击“切换”，确认供应商显示“使用中”，路由服务显示运行中。

默认桌面端连接本机 http://127.0.0.1:15721/claude-desktop，再由 CC Switch 转发到公司模型。不要把别人的密钥复制过来。

如果找不到 Claude Desktop 页面，先检查 CC Switch 的应用显示设置；版本确实不支持时停止，联系提供安装包的人确认，不在离线电脑盲目更新。

## 第五步：补齐桌面运行文件

先保存工作，退出所有正在运行的 Claude CLI 会话。若桌面端已打开，完全退出桌面端：右下角托盘图标也退出，不能只关闭窗口。CC Switch 保持运行。

回到第二步的 PowerShell 窗口执行：

```powershell
& '.\scripts\02-Repair-Runtime.ps1'
```

看到 SUCCESS 表示脚本执行成功。它会校验文件、执行配套程序的 --version，然后安装到当前用户的缓存目录。已有缓存会备份，原 CLI 不替换。

这一部解决 Host Claude Code binary not available。只安装桌面 MSIX、不补齐运行文件，在不能联网的电脑上可能一直报下载失败。

## 第六步：打开并测试

1. 从开始菜单打开 Claude。
2. 进入 Code，选择本地会话。
3. 选择自己的测试文件夹，例如 E:\ClaudeWork（没有就先在资源管理器中创建）。
4. 发送：请在当前文件夹新建 test.md，写入“桌面安装测试成功”，然后读回来。
5. 自己打开文件夹，确认文件存在且内容正确。

能够正常对话、执行本地操作并读回文件才算验收成功。只给对话自动命名不算成功。

这里测试的是 Code 本地模式。Chat / Cowork 的 Linux 沙盒或虚拟机不在本包范围；遇到沙盒下载失败，先确认没有选错模式。模型仍需公司内网，不是完全断网推理。

## 常见报错，按这几条处理

- “在此系统上禁止运行脚本”：返回第二步。临时放行必须和安装脚本在同一个 PowerShell 窗口执行。
- “路径不存在”：检查是否真正解压，以及是否多套了一层 Claude-Desktop-Colleague 文件夹。
- “Quit Claude ...”：先保存并退出桌面、托盘和 CLI，再重跑第五步，不需要重装桌面。
- “Host Claude Code binary not available”：确认第五步成功，桌面版本必须是 4.23118.1.0。
- 401 / 403 / 404 或模型拒绝：检查 CC Switch 的桌面供应商、凭据和模型映射；切换后完全退出并重开桌面。
- 签名、部署策略、缺依赖等其他红字：保留完整报错，不禁用签名检查、不修改公司安全策略。

完成后可关闭 PowerShell，临时脚本策略自动失效。

## 文件来源

MSIX 与以下官方地址返回文件的 SHA256 一致，Windows 安装时仍执行系统签名检查：
https://downloads.claude.ai/releases/win32/x64/4.23118.1/Claude-e071e72f72fe1f56124e3c8a0096f4d75510060a.msix

配套运行文件原始来源：
https://downloads.claude.ai/claude-code-releases/rc/08fd8c1cd064feda0fe1217f382b1ac0ce0dec2e/2.1.321/win32-x64/claude.exe.zst

本包把已解压 exe 重新封装成 ZIP，避免额外安装 zstd。修复脚本按该固定版本的缓存格式工作，不用于其他版本。包内不含账号、密钥、公司资料或模型权重；第三方软件权利归原作者，本包不是官方发行。
