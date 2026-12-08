# prism-sb-bin

prism-sb 预编译产物，面向 **ZTE ZX279133（ZTE F7005MV3）** / aarch64 / ImmortalWrt 25.12 云编译直接调用。

## 下载直链（公开，无需令牌）

| 文件 | 直链 |
| --- | --- |
| `sing-box-stream` | https://github.com/shehuangnidaye/prism-sb-bin/releases/download/v2.0.0-r4/sing-box-stream |
| `luci-app-prism-sb-2.0.0-r4.apk` | https://github.com/shehuangnidaye/prism-sb-bin/releases/download/v2.0.0-r4/luci-app-prism-sb-2.0.0-r4.apk |

固定版本前缀（建议云编译写死，避免 latest 漂移）：

```sh
BASE=https://github.com/shehuangnidaye/prism-sb-bin/releases/download/v2.0.0-r4
```

## 校验值（SHA256）

```
eba2ce3a1883d151678cbf912957e96d073c1e2cbab3d05fd1a3c97049293137  sing-box-stream
93d934a0c881f3e2b57733348e6b16264d999be19633255bdf4ad207cd8c1e9f  luci-app-prism-sb-2.0.0-r4.apk
```

## 云编译里直接用

```sh
BASE=https://github.com/shehuangnidaye/prism-sb-bin/releases/download/v2.0.0-r4

wget -q -O files/sing-box-stream        "$BASE/sing-box-stream"
wget -q -O files/prism-sb.apk           "$BASE/luci-app-prism-sb-2.0.0-r4.apk"

echo "eba2ce3a1883d151678cbf912957e96d073c1e2cbab3d05fd1a3c97049293137  files/sing-box-stream" | sha256sum -c -
echo "93d934a0c881f3e2b57733348e6b16264d999be19633255bdf4ad207cd8c1e9f  files/prism-sb.apk" | sha256sum -c -
chmod 755 files/sing-box-stream
```

如果镜像里没有 `wget`（只有 `curl`）：

```sh
curl -fL -o files/sing-box-stream "$BASE/sing-box-stream"
```

## 文件说明

- `sing-box-stream`：ELF64 AArch64 **静态**链接（CGO_ENABLED=0，go1.26.11），不依赖固件的 libc（musl），可直接丢到 `/usr/bin/`。tags 含 `with_quic` / `with_utls` / `with_clash_api` / `with_gvisor`，内置 `zte/zx279133sec` 硬件加解密模块，运行时依赖 `/dev/zx279133-sec`、`/dev/zx279133-ctl`。
- `luci-app-prism-sb-2.0.0-r4.apk`：LuCI 应用包，**v3 ADB 格式**。若 `apk add` 报格式错误，用 `apk extract --allow-untrusted --destination / <pkg>.apk` 手工落地。
- 该 apk 声明依赖：`kmod-nft-core kmod-nft-socket kmod-nft-tproxy kmod-npu-tun libc luci-base nftables-json rpcd uclient-fetch ucode ucode-mod-fs ucode-mod-uci`。其中 `kmod-npu-tun` / `kmod-nft-tproxy` / `kmod-nft-socket` 必须在**编译内核/镜像时**进 `.config`，装包补不上；SEC 驱动同理。缺这些就只能当普通 tun 用，NPU 卸载完全用不上。

## 备注

- 二进制来自 GPL 项目（sing-box），仅作本机/自用固件的预编译分发。
- release 资产与本地原件逐字节一致（上传后 GitHub 返回的 digest 与上表 SHA256 相同）。
