<div align="center">

# 签名工具 · Android 签名证书与云端加固打包工作台

**by 老谭**

[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024%2B)-0F766E?style=flat-square&logo=android)](https://developer.android.com)
[![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%2B%20Material%203-14B8A6?style=flat-square&logo=jetpackcompose)](https://developer.android.com/jetpack/compose)
[![Language](https://img.shields.io/badge/Kotlin-100%25-7F52FF?style=flat-square&logo=kotlin)](https://kotlinlang.org)
[![CI/CD](https://img.shields.io/badge/Cloud%20Build-GitHub%20Actions%20%26%20Releases-1F2937?style=flat-square&logo=github)](https://docs.github.com/actions)

一款面向 Android 开发者的全链路移动工作台：在手机端即可完成 **JKS / PKCS#12 签名证书生成与验真**、**Base64 证书无损转换**、**GitHub Actions 云端自动编译打包**、**三层 APK 防火墙加固** 以及 **GitHub Releases 一键发版**。

</div>

---

## 核心工作流一览

> 从 **本地生成证书** → **Base64 / 端到端加密托管** → **云端防火墙混淆加壳编译** → **一键拉取工作流产物并发布 GitHub Release**，全程无需搭建本地复杂编译环境，也不必用手机流量反复上传体积庞大的 APK 安装包。

```mermaid
flowchart LR
    A[1. 签名文件<br/>生成/导入 JKS & PKCS#12<br/>硬件密钥库加密保管] --> B[2. Base64 转换<br/>CI 环境变量无缝编解码<br/>SHA-256 一致性校验]
    B --> C[3. 云端打包 APK<br/>Libsodium 加密写入 Secrets<br/>三层 APK 防火墙按需加固]
    C --> D[4. 发布管理<br/>Room 持久化构建历史<br/>直拉 Actions 产物发布 Release]
```

---

## 四大功能模块介绍

### 1. 签名文件管理与本地安全保险库（「签名文件」页）

- **双格式支持**：支持现代推荐的 **PKCS#12**（`.p12` / `.keystore`）与兼容传统工程的 **JKS**（`.jks`），同时兼容 `RSA 2048/4096` 与 `ECDSA P-256` 密钥算法。
- **真实真机级验签**：内置 `apksig` (`ApkSigner` / `ApkVerifier`) 与 `BouncyCastle`，生成或导入外部证书后即可在本地直接校验其 **v1 (JAR) / v2 / v3** APK 签名兼容性，并展示证书指纹（SHA-1 / SHA-256）与有效期。
- **可开关硬件安全防护**：
  - **硬件加密保险库**：利用 Android Keystore (`AES-GCM`) 对敏感签名文件与凭据进行静态加密保护。
  - **防截屏/防录屏**：按需开启窗口安全标志（`FLAG_SECURE`）防隐私泄露。
  - **运行时环境风控检测**：实时监测 Root / 调试器 / 异常注入状态，敏感数组使用后执行内存零化（`zeroize`）。

### 2. Base64 双向无损转换（「Base64」页）

- **一键编码 CI 凭据**：直接选取应用内保存的签名证书或任意本地文件，生成 **单行连续模式**（适合 GitHub Actions / CI Secrets）、**76 列 MIME 换行模式** 或 **Raw 格式** 的 Base64 文本。
- **无损解码还原**：粘贴 Base64 文本即可反向校验合法性、自动识别证书文件类型并导出还原为 `.jks` / `.p12` 二进制文件。
- **往返一致性校对**：自动执行解码回环对比并展示完整 **SHA-256** 摘要，避免复制遗漏字符导致云端签名失败。

### 3. 云端自动打包与三层「APK 防火墙」（「打包 APK」页）

无需在手机或电脑配置 Android SDK / JDK / NDK，直接将源码推送至你的 GitHub 仓库触发 Actions 云端构建：

- **双源码来源**：支持导入本地 Android 工程 `.zip` 压缩包，或直接输入任意公开 GitHub 仓库地址（`owner/repo`）自动解析 Gradle 模块与 JDK 版本。
- **零明文泄露签名**：通过 **Libsodium SealedBox** 非对称端到端加密，将证书 Base64 与密码直接加密写入仓库 **GitHub Actions Secrets**，绝不写入 Git 提交历史。
- **Token 辅助工具箱**：
  - 支持 **权限检测**：逐项检测 `Contents`、`Workflows`、`Actions`、`Secrets` 等读写权限（以 `✓ / ✗` 清单直观提示缺失项）。
  - 支持 **获取仓库** 与 **一键新建打包仓库**，支持 Token 本地加密记忆与随时 **清除 Token**。
- **后台保活与监控重连**：推送和云端监控期间自动拉起前台保活通知防系统杀后台；若遇网络波动断连，点击 **「监控重连」** 即可无缝恢复同步 GitHub Runner 步骤与日志诊断。

#### APK 防火墙 · 三层防护架构与快捷方案

在打包页第 4 项提供可视化三层防护开关（也可全部关闭以裸包编译），支持 **折叠展开** 与 **一键应用推荐防护方案**：

| 防护方案 | 包含防护层 | 核心策略说明 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **高度防护** *(全三层 · 推荐全开)* | 第一层 + 第二层 + 第三层 | 开启 `R8` 代码混淆 + 通用 `-keep` 规则 + `StringFogPro v2.3.0` 字符串加密 + `AndResGuard` 资源混淆（已内置防丢桌面图标与启动闪退兼容策略）+ `Shellsmith` 核心 DEX 加壳 + 反调试 | 正式对外分发版本、商业/核心产品防止逆向与静态分析 |
| **中度防护** *(均衡兼容)* | 第一层 + 字符串加密 + 独立反调试 | 开启 `R8` 混淆、`-keep` 规则、`StringFog` 及独立运行时 `AntiDebug` Provider；关闭资源混淆与 DEX 加壳 | 强调极高机型/ROM 兼容性、同时需要保护核心字符串与防调试 |
| **轻度防护** *(基础极速)* | 仅第一层基础加固 | 仅开启 Release `R8` 代码混淆压缩与 `-keep` 防误删规则 | 日常测试包、快速回归验证或对编译耗时极度敏感的场景 |

> 所有第三层核心加密引擎支持按需切换（默认优先选用原生 Linux CLI 免编译、适配更佳的 **Shellsmith**，亦可选用 **XopProtector**），且在 Debug / Release 模式下均会自动完成 `zipalign` 16KB 页对齐与重签名校验。

### 4. 构建历史追踪与 GitHub Releases 一键发版（「发布」页）

每次云端打包成功完成后，应用会自动将构建元数据记录至本地 **Room 数据库**：

- **构建档案一览**：集中查看历史生成的 APK 文件名、安装包大小、来源与推送仓库（`owner/repo`）、Actions `Run ID`、Commit SHA、构筑类型（Release / Debug）、所用防火墙策略摘要及签名验证状态。
- **同步历史工作流**：支持直接在发布页 **拉取仓库**、**新建仓库**，并从目标仓库同步最近成功的 Actions 构建记录（最多获取 5 条成功构建记录，自动过滤失败与无效任务）。
- **无需手机重复上传，一键直发 Release**：
  1. 在列表中点击对应构建记录后的 **「发布」** 按钮；
  2. 确认或自定义 Release `Tag`（如 `v1.0.<runId>`）、版本标题、更新日志（自动附带构建参数与防护配置说明）及 Pre-release 标记；
  3. 应用自动从对应 GitHub Actions Workflow Run **直接拉取 Artifact 中的 APK 产物** → **创建 GitHub Release** → **上传 APK 安装资产**，全流程进度可视化，完成后支持一键浏览器打开 Release 下载页。

---

## 技术栈架构

| 领域 | 实现技术 |
| :--- | :--- |
| **界面与导航** | Kotlin + Jetpack Compose + Material Design 3 + Navigation Compose (Type-Safe Routes) |
| **本地持久化** | Room Database（含无损版本迁移 `MIGRATION_1_2`）+ Preferences DataStore |
| **密码学与验签** | BouncyCastle + Android `apksig` (`ApkSigner` / `ApkVerifier`) + Libsodium SealedBox + Android Keystore AES-GCM |
| **云端通信与 CI/CD** | OkHttp + `kotlinx.serialization` + GitHub REST API (Git Data / Actions / Secrets / Artifacts / Releases) |
| **后台与保活** | Kotlin Coroutines / Flow + Foreground Service (`PackagingKeepAliveService`) |
| **本地测试** | JUnit 4 + Bash/YAML 语法静态校验 + 真实 APK 签名校验 |

---

## GitHub Token 权限指引

若需完整使用云端推送、Actions 打包及 Releases 发版功能：

- **Classic Personal Access Token**：勾选 `repo`（读写私有/公开仓库代码、Secrets 与 Releases）与 `workflow`（更新 `.github/workflows/` 自动打包脚本）。
- **Fine-grained Personal Access Token**：对目标仓库开启以下 **Read and write** 权限：
  - `Contents`（推送源码、创建 Release 与上传安装资产）
  - `Workflows`（生成并更新云端打包工作流）
  - `Actions`（触发编译任务、读取运行状态与拉取 APK Artifact）
  - `Secrets`（端到端加密写入签名证书与密码）

可在应用「打包 APK」页第 3 步粘贴 Token 后点击 **「权限检测」** 一键核对全部必需权限。
