# W132D_FnOS

中兴 W132D（RK3528 / 2GB LPDDR4X + 32GB eMMC）的 fnOS 刷机包、工具与刷机指引。

## 目录内容

| 路径 | 内容 |
|---|---|
| `flash/` | 刷机脚本、`loader.bin`、`image-head.bin`、`flash-manifest.json`、`SHA256SUMS`、`flash.py` 及 Linux/macOS 的 `rkdeveloptool` |
| `windows-tools/` | Windows 驱动 `DriverAssitant` 和 `RKDevTool` |
| `flash-guide.md` | R7 整盘刷写、首次启动和校验说明 |

固件版本：`20261217.fnos-rockchip.w132d.k736.r7`。

## 关于大文件 `image-system.bin`

GitHub 不支持在普通 Git 仓库中存放超过 100 MB 的单文件，因此约 6.99 GB 的完整系统镜像 `flash/image-system.bin` 未提交到本仓库，需单独获取后放入 `flash/` 目录。

获取后请校验 SHA-256：

```text
04dde6bb7ffd29de1a657177c1f9def626e5142c4bdedb9cb88c436b25bfdf99  image-system.bin
```

其余小文件（包括 `image-head.bin`、`loader.bin`、刷机脚本和 Windows 工具）均已包含在仓库中。完整刷机步骤见 [flash-guide.md](flash-guide.md)。