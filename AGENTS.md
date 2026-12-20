# Tandem（同驾）· 项目说明

## 仓库与发布

- GitHub 仓库为私有 `Petterpx/Tandem`（GPL-3.0）。未经用户明确同意，不要将仓库改为公开。
- 发布 CI（`.github/workflows/release.yml`）运行在 `runs-on: xcode-27`（避免旧版 Xcode 26.6 在 Release WMO 构建时崩溃）；构建前执行 `scripts/fetch-vendor.sh` 拉取 `adb` 与 `scrcpy-server`。
- 应用为 ad-hoc 签名，未做 notarization；README 需保留首次启动绕过 Gatekeeper 的说明。
- 无须发版即可试跑 CI：`gh workflow run release.yml -f tag=<commit sha>`（跳过上传步骤）。

## 本地测试注意

- App 测试请使用独立派生目录，避免落在 `~/Documents` 下每次构建因 ad-hoc 签名变化触发 macOS 文件夹权限弹窗：
  `-derivedDataPath "$HOME/Library/Developer/Xcode/DerivedData/Tandem-tests"`（不要使用 `.build/xcode`）。
- 运行 `xcodebuild test` 前先提醒用户：曾出现导致用户本机运行中的 Tandem 实例退出的情况。
- 本机真机调试路径、测试设备与个人提交邮箱配置见未入库的 `AGENTS.local.md`（若存在）。
