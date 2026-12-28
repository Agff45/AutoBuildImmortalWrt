# 斐讯 N1：Honk 稳定版集成说明

本目录让 N1 的 24.10.x 工作流使用 **Linux 6.12.65（Flippy）+ 官方 Honk 稳定通道发布版**。Honk 目前仍标记为 alpha。

## 为什么必须换内核

- Honk 稳定版要求 Linux **6.12+**。
- N1 原先默认的 Flippy 6.6.93 内核配置为 `CONFIG_DEBUG_INFO_NONE=y`，没有 BTF，Honk 无法加载 CO-RE eBPF。
- 已核验 Flippy 6.12.65 的配置包含 `CONFIG_DEBUG_INFO_BTF=y`、`CONFIG_DEBUG_INFO_BTF_MODULES=y`、`CONFIG_BPF_SYSCALL=y`、`CONFIG_BPF_JIT=y`、`CONFIG_CGROUP_BPF=y`、`CONFIG_NET_XGRESS=y`，以及 `sch_ingress`、`cls_bpf`、`act_bpf`、`veth`、`nft_queue`、`nfnetlink_queue`、`tun` 模块。
- 该内核未开启可选的 `CONFIG_FUNCTION_TRACER`，因此 Honk 的 UDP 接收追踪回退会降级；这不影响 TC 数据面启动。

## 单网口限制

Honk 官方明确不支持“LAN 和 WAN 共用同一接口/网桥”的单臂网关。N1 只有一个网口，因此默认配置 **只代理 N1 自身发起的流量**，不会代理同一网口下其他局域网设备。

要让 N1 代理局域网客户端，请增加一个 USB 网卡，把它作为独立 LAN（或 LAN 网桥），再将 `/etc/honk/config.dae` 中的 `lan_interface` 指向该接口。不要同时把 `eth0` 写成 `lan_interface` 和 `wan_interface`。

## 固件内的文件

- `/usr/bin/honk-core`：Honk v0.1.0-beta.8，aarch64 musl，`stock-full`（内嵌 eBPF、原生 API、Doona UI，系统分配器更适合小内存设备）。
- `/etc/honk/config.dae`：仅本机、直连兜底、面板仅监听 `127.0.0.1:9527`。
- `/etc/init.d/honk`：procd 服务；默认安装但 **不自动启用**。
- `/usr/sbin/honk-check`：检查内核、BTF、cgroup v2、bpffs 和内核模块。

## 首次使用

```sh
honk-check
vi /etc/honk/config.dae          # 添加 node {} / group {}，并把 routing 的 fallback 改为 proxy
/etc/init.d/honk enable
/etc/init.d/honk start
logread -e honk
```

面板只监听 N1 本机回环地址，可临时通过 SSH 端口转发访问：

```sh
ssh -L 9527:127.0.0.1:9527 root@<N1的IP>
```

然后在本机浏览器打开 `http://127.0.0.1:9527/ui/`。首次进入按 Doona 提示创建管理员账号。

## 注意

- 24.10 rootfs 只负责用户态；镜像打包时 Flippy 会替换 `/lib/modules`。请不要再用 24.10 软件源单独安装或升级 `kmod-*`，否则可能换入与 6.12.65 内核不匹配的模块。
- 当前二进制版本和 SHA-256 固定在 `n1/build.sh`。升级时同步更新版本号、归档名和校验值。
- 透明代理会接管网络流量，首次测试请保留带外管理方式（例如 N1 的 U 盘启动，或直接接显示器/串口）。
