# W132D_FnOS

中兴 W132D（RK3528 / 2GB LPDDR4X + 32GB eMMC）的 fnOS 刷机包、工具与刷机指引。

## 目录内容

| 路径 | 内容 |
|---|---|
| `flash/` | 刷机脚本、`loader.bin`、`image-head.bin`、`flash-manifest.json`、`SHA256SUMS`、`flash.py` 及 Linux/macOS 的 `rkdeveloptool` |
| `windows-tools/` | Windows 驱动 `DriverAssitant` 和 `RKDevTool` |
| `flash-guide.md` | R7 整盘刷写、首次启动和校验说明 |

固件版本：`20261217.fnos-rockchip.w132d.k736.r7`。

## 下载大文件 `image-system.bin`

GitHub 普通 Git 仓库不允许单文件超过 100 MB，约 6.99 GB 的完整系统镜像以**压缩分卷**方式放在 Releases：

**Release：** https://github.com/zhangyuxiang01/W132D_FnOS/releases/tag/r7-20261217

请把以下三个分卷下载到同一目录：

- `image-system.bin.gz.000`（700 MiB）
- `image-system.bin.gz.001`（700 MiB）
- `image-system.bin.gz.002`（567 MiB）

### Linux / WSL 合并与解压

```bash
cat image-system.bin.gz.00* > image-system.bin.gz
sha256sum image-system.bin.gz
# 062b686a664672e26e8b18948d69886babe08ea5933ebb2a44e4b73496ebeca8
gzip -d image-system.bin.gz
sha256sum image-system.bin
# 04dde6bb7ffd29de1a657177c1f9def626e5142c4bdedb9cb88c436b25bfdf99
```

### Windows PowerShell 合并与解压

```powershell
cmd /c copy /b image-system.bin.gz.000 + image-system.bin.gz.001 + image-system.bin.gz.002 image-system.bin.gz
$in  = [IO.File]::OpenRead('image-system.bin.gz')
$out = [IO.File]::Create('image-system.bin')
$gz  = [IO.Compression.GZipStream]::new($in, [IO.Compression.CompressionMode]::Decompress)
$gz.CopyTo($out); $gz.Dispose(); $out.Dispose(); $in.Dispose()
Get-FileHash image-system.bin -Algorithm SHA256
```

解压后的 `image-system.bin` 放入 `flash/` 目录，目录结构应与仓库一致。校验值：

```text
04dde6bb7ffd29de1a657177c1f9def626e5142c4bdedb9cb88c436b25bfdf99  image-system.bin
```

分卷 SHA-256 见 Release 说明和 `SHA256SUMS-release.txt`。完整刷机步骤见 [flash-guide.md](flash-guide.md)。