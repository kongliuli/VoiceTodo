# VoiceTodo — 项目长期记忆

> VoiceTodo：隐私优先、端侧离线的语音待办 + 健身间歇计时 App。
> .NET 10 · .NET MAUI · 双 TFM（`net10.0-android` / `net10.0-windows10.0.19041.0`）。
> 本文件只记「跨会话仍有效」的约定与铁律；流水账写当日日志。

## 一、构建与验证铁律

1. **XAML 必须以 Android TFM 验证。**
   `net10.0-windows` 构建 **不编译 XAML**，只有 `net10.0-android` 走 XamlC。
   → 凡改 `.xaml`，「Windows 0 错误」**不能**作为 XAML 正确的证据；必须跑 Android 构建。
   _（2026-09-14 打包时才由 XamlC 暴露出 Wave 1 遗留的 3 处错误。）_

2. **MAUI `Button` 没有 `HorizontalTextAlignment`。**
   该属性属于 `Label` / `Entry` / `Picker`（`Picker` 实现 `ITextAlignment`，合法）。
   按钮文字左对齐用 `ContentLayout="Left,0"`。

3. **XAML 编译错误格式**：`文件(行,列): XamlC error XC0009: No property, BindableProperty, or event found for "X"` —— 直接给出了行列，定位成本低，不必全仓搜。

## 二、打包 Android APK

4. 命令（Release、debug keystore 签名、可直接侧载）：
   ```
   dotnet publish src/VoiceTodo.Maui/VoiceTodo.Maui.csproj -f net10.0-android -c Release -p:AndroidPackageFormats=apk
   ```
   全量约 **3.5 分钟**。产物 `bin/Release/net10.0-android/com.voicetodo.app-Signed.apk`。
5. 交付惯例：复制到 `dist/VoiceTodo-<版本>.apk` 并删旧包。**`dist/` 在 `.gitignore` 中，APK 不入库**（98.6 MB）。
6. 版本号双写：`ApplicationDisplayVersion`（versionName）+ `ApplicationVersion`（versionCode）在 `src/VoiceTodo.Maui/VoiceTodo.Maui.csproj`，README 表格引用。每出一版验证包都要升号以便区分。
7. 包体构成：约 **98.6 MB**，其中 `assets/Resources/Models/asr/whisper-tiny/ggml-tiny.bin` 占 **74.1 MB**；ABI 含 `arm64-v8a` + `x86_64`。

## 三、仓库

8. `kongliuli/VoiceTodo`（**Public**），主分支 `master`，remote `origin` 走 **SSH over 443**（`~/.ssh/config` 里 `github.com` → `ssh.github.com:443`）。
9. 因是公开仓库：**任何 push 前先扫密钥**（`git grep` 查 `sk-*` / `ghp_*` / `AKIA*` / `PRIVATE KEY` / `api_key|password|secret` 赋值）。

## 四、与本机环境的交互（通用坑，详见全局 MEMORY.md）

10. bash 是 PortableGit shim：`ls`/`head`/`tail`/`find`/`mkdir`/`cp`/`date` 全部 `command not found` → 文件操作用 Glob/Read/Grep/Write/Edit，命令用 PowerShell。
11. PowerShell stdout 常不回显 → `Out-File` 到 `$env:TEMP` 再 Read。
12. `Add-Type` 被安全策略拦截 → 解析 zip/APK 用 Python `zipfile` 标准库。
13. 全仓 `Grep` 在含 bin/obj 的仓库会 30s 超时 → 用 `git grep`（只扫已跟踪文件）。
14. 子代理报错（如 429 限流）**不等于没干活** → 先 `git status` 审计工作区再决定是否重做。
