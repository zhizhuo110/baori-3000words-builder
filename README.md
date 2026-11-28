# 百日三千词 · 公开构建仓

![Build](https://github.com/zhizhuo110/baori-3000words-builder/actions/workflows/build.yml/badge.svg)

这个仓库**不放 App 源码**，只放 GitHub Actions 打包流程。

- 私有源码仓：`zhizhuo110/baori-3000words-swift`（私有）
- 公开构建仓：`zhizhuo110/baori-3000words-builder`（公开，本仓库）

## 工作方式

1. 公开仓的 macOS runner 通过只读 Deploy Key 拉取私有源码。
2. 安装 `xtool`，执行 `xtool dev build`。
3. 上传**未签名**的 `Bairi3000.app.zip` 和 SHA-256 校验文件。
4. 不登录 Apple 账号，不签名，不生成 IPA，不上 TestFlight。

## 触发方式

- 私有源码仓 `main` 有新提交时，私有仓的 `Trigger public builder` workflow 会自动向本仓库推一个空提交，触发构建。
- 手动：Actions → `Build SwiftUI app (unsigned)` → Run workflow
- 定时：每天 UTC 20:00（北京时间次日 04:00）
- 本仓库 `main` 自身有提交时

> 自动触发链路需要私有仓 Secret `PUBLIC_REPO_DEPLOY_KEY`，对应本仓库一个**可写** Deploy Key。

## 重要限制

- 产物是**模拟器/未签名** `.app`，不能直接安装到 iPhone。
- Artifact 对公开仓可见，任何人拿到后都可能分析二进制；源码文件本身不在公开仓，但无法保证二进制不可逆向。
- 真机安装仍需要 Mac + Xcode/xtool + Apple ID 签名，或付费开发者账号走 TestFlight。
- 私有仓的 Deploy Key 是**只读**的；即使泄露也不能改私有仓代码。

## 需要的仓库 Secret

- 本仓库：`PRIVATE_REPO_SSH_KEY`，私有源码仓只读 Deploy Key 的私钥。
- 私有仓：`PUBLIC_REPO_DEPLOY_KEY`，本仓库可写 Deploy Key 的私钥，仅用于推空提交触发 CI。
