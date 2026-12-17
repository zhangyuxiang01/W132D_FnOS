# W132D fnOS R7 刷机指引

适用：中兴 W132D（RK3528 / 2GB + 32GB eMMC）。

- 固件版本：`20261217.fnos-rockchip.w132d.k736.r7`
- 固件目录：`flash\`
- Windows 工具：`windows-tools\`

> `flash\image-system.bin` 约 6.99 GB，因 GitHub 单文件限制未直接放进仓库，请按根目录 `README.md` 的说明单独获取并校验后再刷写。

> 本刷机包从内部 eMMC 扇区 0 开始整盘重写，会清空原有系统和配置；外接存储盘及原来的 `/vol1` 数据盘不会被刷写。可当作一台新设备首次初始化。
>
> R7 使用已验证可启动的 7.3.6 内核，暂不包含 H.264 硬件编码。已经内置权限兼容修复库和回收站处理逻辑；默认不启动缺少 `/dev/trim-trashbin` 的 `trim_trashbind.service`。

## 一、进入 MASKROM

1. 安装驱动：运行 `windows-tools\DriverAssitant\DriverInstall.exe`（如果之前装过，可先卸载再安装）。
2. 设备断电。
3. 按住 USB3.0 口旁的 Reset 针孔，接通电源，并用 USB 数据线连接电脑后置 USB2.0 口。
4. 约 5 秒后松开 Reset。

## 二、RKDevTool 整盘刷写

1. 打开 `windows-tools\RKDevTool\RKDevTool.exe`，确认界面显示“发现一个 MASKROM 设备”。
2. 进入“高级功能”，Boot 文件选择：
   `flash\loader.bin`
   点击“下载”。
3. 进入“下载镜像”，清空默认表格，只保留以下两行（存储均选 `EMMC`）：

| 地址（LBA） | 名字 | 文件 |
|---|---|---|
| `0x00000000` | head | `flash\image-head.bin` |
| `0x00002800` | system | `flash\image-system.bin` |

4. 底部 Loader 选择 `flash\loader.bin`，勾选“强制按地址写”，点击“执行”。
5. 执行时确认日志包含：

```text
Download image-head at 0x00000000...
Download image-system at 0x00002800...
```

6.99 GB 大约需要 10–20 分钟，过程中不要断开 USB 或断电。

> `0x2800` 是 LBA 扇区号（10240 × 512 = 5 MiB 偏移），不要填成字节偏移 `0x00500000`。

## 三、首次启动

1. 刷写完成后断开 USB，重新上电，接好网线。
2. 等待 1–3 分钟，让系统完成首次启动和分区扩容。
3. 在路由器中查看设备新 IP。
4. 浏览器访问 `http://<设备IP>:5666`，按 fnOS 向导初始化管理员账号和存储空间。

## 四、固件校验值

- `image-head.bin`：
  `0dbde37d8c17e796c24ff551265fcf77ec8c61fa3bc7fd5d274e878107b6ca31`
- `image-system.bin`：
  `04dde6bb7ffd29de1a657177c1f9def626e5142c4bdedb9cb88c436b25bfdf99`
- `loader.bin`：
  `a9d99d180c193d9c168d34bf58a6952b1cdba5bc667a05db04d4c2268895062b`

Linux 环境可进入 `flash\` 目录执行：

```bash
python3 flash.py --dry-run
python3 flash.py --yes
```