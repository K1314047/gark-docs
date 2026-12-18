# 每月约4块钱，手把手教你用阿里云搭建一台东京VPS

> 发布于 2026-11-19
> 作者：希平（原文发布于 X：@xiping_ai）
> 目标：低成本阿里云 ECS（东京抢占式实例）+ iPXE 装 Alpine + WARP 补 IPv4 出口 + sing-box（hysteria2 + Shadowsocks）

最近我的两台甲骨文都祭天了，我发现免费的东西是很昂贵的，所以就去寻找便宜好用的 VPS。

国外的 VPS，好的搬瓦工、DMIT 都很贵，但便宜的 RN、dedirock，晚上网络高峰期都是很卡。

我在阿里云国内站开了一台日本东京的抢占式实例，2 核、512 MB 内存，配了 1 GB 系统磁盘。按我下单时的价格，实例和系统盘每小时合计 0.005720 元，连续跑 30 天约 4.12 元。

注意的是，系统磁盘只有 1GB，仅适合挂个小网站，跑个小脚本。

但胜在网速快，这几天使用下来，我实测下载速度高达 400 Mbps，东京服务器平时延迟在 80ms 左右，哪怕到了晚高峰也没超过 130ms。

我把当时怎么选配置、装系统、从电脑登录的过程写了下来，最后再讲怎么查流量和账单。

目录：

一、准备账号，了解费用

二、创建东京服务器

三、配置公网 IP 和共享带宽

四、安装 Alpine 系统

五、连接服务器

六、查看流量和账单

---

## 一、准备账号，了解费用

打开[阿里云官网](https://www.aliyun.com/)，登录账号，完成实名认证，然后点击右上角"控制台"，进入控制台页面。

这次创建时，系统要求账号最低的额度是 100 元，我充值后才继续。这个 100 元是账户要求的额度门槛，不代表服务器每个月要收 100 元。

费用主要看三项：

| 项目 | 这次怎么配置 |
|---|---|
| 服务器和系统盘 | 抢占式实例，按小时计费；创建时报价折算约 4.12 元／30 天 |
| 公网 IPv4 | 单独申请 EIP，直接绑定 ECS，并核对保有费减免条件 |
| 公网流量 | 服务器选择境外，比如香港、东京、新加坡，使用普通 BGP、CDT 计费，每个账号每月可享 200GB 免费流量 |

此外，看到阿里云推送的 ECS 权益弹窗，选择不再提示，然后点击右上角的关闭。

---

## 二、创建东京服务器

### 1. 进入 ECS，选择抢占式实例

控制台左上角点击"☰"，找到"计算"→"云服务器 ECS"。

进入实例列表，点击"创建实例"。

按照以下进行配置实例：

① 付费类型：抢占式实例

② 地域：建议选亚洲，比如日本（东京）、香港、新加坡。如果你想建立多个地域，那么就可以一个地域一个实例，这些实例都是共享 200G 免费流量的。

③ 网络及可用区：我这次使用东京可用区 C，默认选择专有网络和交换机。

④ 规格搜索框输入：`ecs.e-c4m1.large`，核对下方选中的是经济型 e、2vCPU、0.5GiB。

页面往下滑，还需要继续选择：

⑤ 实例使用时长：设定实例使用 1 小时。

⑥ 出价：使用自动出价。

⑦ 中断模式：节省停机。

这里的 1 小时是保护期，不是只能用一小时。节省停机时，保留的云盘等资源仍可能收费。

### 2. 选择镜像和系统盘

为了用上 1GiB 的小系统盘，这次采用 iPXE 网络引导，再安装 Alpine。

① 镜像：社区镜像

② 镜像 ID：根据前面选择的地域，输入对应的镜像 ID。

- 地域选日本东京，就输入 `m-6webrkhehe5jridjjcv7`
- 地域选中国香港，就输入 `m-j6cdhfgbe8u596f6lcrv`
- 地域选新加坡，就输入 `m-t4ng20l0qfv65pi5stn4`

如果你输入以上的镜像 ID 被提示出错，那么就在新标签页打开镜像页 [https://ecs.console.aliyun.com/image/region/ap-southeast-1/publicImageList](https://ecs.console.aliyun.com/image/region/ap-southeast-1/publicImageList)

先在顶部选择服务器所在地域，再搜索 ipxe。找到 Fen Systems Ltd 发布的、名称为 ipxe-日期、系统架构为 64 位、启动方式为 BIOS。名称不要选带有 uefi、arm64 或 ipxetest。

系统盘选择 ESSD 云盘，容量填 1GiB，性能 PL0，不添加数据盘；

取消额外的文件备份。

这个容量只适合轻量用途，后面不装管理面板，也别往里面堆文件。

想装更多服务，可以加大磁盘，但费用要重新算。

### 3. 设置网络和安全组

取消分配公网 IPv4 地址，下一步再单独申请 EIP。

安全组选普通安全组。只从电脑登录服务器，勾选 SSH 就够了。截图里还勾选了 HTTP 和 HTTPS，需要对外提供网站访问时再按需开放。

| 协议和端口 | 用途 |
|---|---|
| TCP 22 | SSH 登录，来源优先限制为自己的公网 IP |
| TCP 80 | HTTP 网站访问 |
| TCP 443 | HTTPS 网站访问 |

登录凭证选创建后设置。

此外，如果你点击普通安全组，看到以下界面，就这样选：

| 当前选项 | 怎么选 |
|---|---|
| SSH 远程连接 Linux 实例 | 勾选 |
| RDP 远程连接 Windows 实例 | 取消勾选 |
| Web HTTPS 流量访问 | 按需勾选，对应 TCP 443 |
| Web HTTP 流量访问 | 按需勾选，对应 TCP 80 |

### 4. 核对报价后创建

提交前核对：

| 检查项 | 本次配置 |
|---|---|
| 地域 | 日本（东京），可用区 C |
| 机型 | ecs.e-c4m1.large，2 核、512MiB |
| 计费 | 抢占式，自动出价，节省停机 |
| 镜像 | BIOS 版 iPXE 网络引导镜像 |
| 磁盘 | ESSD PL0，1GiB，无数据盘 |
| 网络 | 不分配固定公网 IPv4，之后绑定 EIP |
| 其他 | 不额外开通备份服务 |

我下单时的实例价格为 0.004928 元／小时，磁盘为 0.000792 元／小时。

如果价格不变，运行 30 天约 4.1184 元，31 天约 4.25568 元。这是当前抢占式报价的折算，不是固定月租，自动出价会随市场价格变化。

如果你看到的价格不同，以自己的购买页为准。

确认后创建。

实例列表出现新机器，就可以继续配置网络；此时还没安装正式系统。

---

## 三、配置公网 IP 和共享带宽

这一步要完成两件事：让服务器拥有公网地址，再把它接入本次使用的 CDT 共享带宽。

### 1. 创建共享带宽

在控制台搜索共享带宽，切换到日本（东京），点击购买。

| 选项 | 本次选择 |
|---|---|
| 计费方式 | 按量付费，按主流量计费，使用 CDT 结算 |
| 地域 | 日本（东京） |
| 线路 | 普通 BGP（多线） |
| 带宽峰值 | 999Mbps |
| 数量 | 1 |

核对费用后开通。999Mbps 只是峰值上限，不代表测速就能跑到这个数，也不需要为了复现教程强行选到这么高。

"按主流量"是每小时比较入站和出站，取较大的方向计费，比如这一小时入站 2GB、出站 3GB，就按 3GB 计算。

老账号如果仍使用旧的共享带宽计费，要先确认是否已升级到 CDT，不能只凭产品名称判断。

### 2. 申请 EIP，直接绑定服务器

在控制台搜索弹性公网 IP，切换到东京，创建一个 EIP：

- 线路选普通 BGP（多线）。
- 计费选按量付费、按使用流量。
- 本次初始带宽峰值为 200Mbps，数量 1。

创建后，在 EIP 列表找到刚申请的地址，点击"绑定资源"，资源类型选云服务器 ECS，选择刚才创建的东京实例并确认。

回到列表，核对状态为"已分配"，绑定资源是自己的 ECS。

本次 EIP 未绑定时，购买页显示保有费 0.030 元／小时。

符合条件的按流量 EIP，直接绑定 VPC 类型 ECS，且主账号 EIP 配额不超过 2000，可免配置费；这里看的是配额，不是当前实际持有几个 IP。

绑定和减免条件都要核对，别把 EIP 长期闲置。

### 3. 将 EIP 加入共享带宽

在 EIP 列表找到"带宽包"或"加入共享带宽"入口，选择刚才创建的东京共享带宽，确认加入。

最后核对三项：EIP 已直接绑定 ECS、EIP 已关联共享带宽、流量使用 CDT 结算。

进入"云数据传输 CDT"控制台查看免费额度和用量。免费额度用完后会产生费用，并不会自动停止计费。

---

## 四、安装 Alpine 系统

### 1. 填入网络引导脚本

回到 ECS 实例详情页，停止刚创建的这台实例，安装期间使用普通停机模式。

找到"全部操作"→"实例设置"→"设置用户数据"，填入下面的脚本：

```text
#!ipxe
set base-url https://dl-cdn.alpinelinux.org/alpine/v3.23/releases/x86_64/netboot-3.23.8
kernel ${base-url}/vmlinuz-virt console=tty0 modules=loop,squashfs quiet nomodeset alpine_repo=https://dl-cdn.alpinelinux.org/alpine/v3.23/main modloop=${base-url}/modloop-virt
initrd ${base-url}/initramfs-virt
boot
```

kernel 开头那一整行是一条命令，粘贴时不要在中间手动回车。这里固定为本次使用的 Alpine 3.23.8，文件来自 [Alpine 官方镜像目录](https://dl-cdn.alpinelinux.org/alpine/v3.23/releases/x86_64/netboot-3.23.8/)。

保存后启动实例，点击"远程连接"，进入 VNC。看到 Alpine 登录提示后，输入 root，进入临时安装环境，再执行：

```sh
setup-alpine
```

### 2. 跟着安装向导填写

下面把需要填写的地方集中放在一起，其余按向导默认选项继续：

| 向导项目 | 填写方式 |
|---|---|
| 键盘布局 | 本次使用默认 none |
| 主机名 | 例如 tokyo |
| 网络接口 | eth0 |
| IP 地址 | dhcp |
| 额外手动配置网络 | n |
| root 密码 | 自己设置，再输入一次确认 |
| 时区 | Asia/Shanghai |
| HTTP／FTP 代理 | none |
| NTP | 本次使用默认 busybox |
| 软件源 | 选择可正常连接的镜像源，本次默认 1 |
| 普通用户 | 本文统一用 aliyun，设置该用户自己的密码 |
| 普通用户 SSH 公钥 | 先选 none，下一步再添加 |
| SSH 服务 | openssh |
| 安装磁盘 | 确认是这台新实例的系统盘 vda |
| 磁盘用途 | sys |

root 和 aliyun 是两个账号，各自使用对应的密码，需要保管好密码。

安装到磁盘时会要求确认清空磁盘。核对是本次新建的空服务器，再输入 y；已有数据的机器不要照抄这一步。

出现 Installation is complete. Please reboot. 后，执行：

```sh
reboot
```

重启后，在 VNC 用 root 和刚设置的密码登录。

看到 Welcome to Alpine! 和命令提示符，说明已经进入系统，不用再次运行安装向导。

如果 VNC 直接粘贴不方便，可以用上方"复制命令输入"发送文字，再点终端按回车。密码仍由自己输入。

---

## 五、连接服务器

接下来在自己电脑上生成 SSH 密钥，把公钥放到服务器，私钥留在电脑上。

### 1. 在 PowerShell 生成密钥

打开 Windows PowerShell 5.1，执行下面这段。名称统一用 Aliyun，无需替换成自己的名字：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
if ((Test-Path "$env:USERPROFILE\.ssh\Aliyun") -or (Test-Path "$env:USERPROFILE\.ssh\Aliyun.pub")) {
    Write-Host "发现同名密钥，未覆盖。请先确认是否使用已有密钥。"
} else {
    ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\Aliyun" -C "Aliyun" -N '""'
}
```

生成不带口令的密钥。无 .pub 后缀的是私钥，有 .pub 后缀的是公钥。

接着复制公钥：

```powershell
try {
    Get-Content "$env:USERPROFILE\.ssh\Aliyun.pub" -ErrorAction Stop | Set-Clipboard -ErrorAction Stop
    Write-Host "公钥复制成功，请添加到服务器。"
} catch {
    Write-Host "复制失败：$($_.Exception.Message)"
}
```

### 2. 在 VNC 添加公钥

回到刚才的 root VNC 终端。

将下面的 粘贴完整的一行公钥 替换为剪贴板里的内容。

公钥应该以 ssh-ed25519 开头，保留外层的单引号，再执行整条命令：

```sh
mkdir -p /home/aliyun/.ssh && chmod 700 /home/aliyun/.ssh && printf '%s\n' '粘贴完整的一行公钥' >> /home/aliyun/.ssh/authorized_keys && chown -R aliyun:aliyun /home/aliyun/.ssh && chmod 600 /home/aliyun/.ssh/authorized_keys
```

这里添加的是公钥，不能粘贴没有 .pub 后缀的私钥文件内容。

只有在前面确实创建了 aliyun 用户时，才使用这个目录。

### 3. 从自己电脑登录

复制 EIP 的公网地址，也就是服务器公网 IP。

在 PowerShell 执行，替换下面的占位文字：

```powershell
ssh -i "$env:USERPROFILE\.ssh\Aliyun" aliyun@服务器公网IP
```

第一次连接会询问是否信任主机密钥。可以先在 root VNC 执行下面这条，查看服务器的 Ed25519 主机指纹：

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

与 PowerShell 显示的指纹核对一致后，输入 yes 并回车。

看到 Alpine 欢迎信息，以及类似 tokyo:~$ 的命令提示符，就说明 SSH 登录成功。

---

## 六、查看流量和账单

登录成功后，先回到阿里云控制台，查两处。

1. 搜索 云数据传输 CDT，查看本月公网流量明细和剩余免费额度。东京、香港、新加坡的实例共用这 200 GB。比如东京用了 150 GB，香港用了 30 GB，当月就只剩 20 GB。额度用完后，超出部分会继续计费。
2. 搜索 账单详情，分别看 ECS 实例、系统盘、弹性公网 IP 和共享带宽的费用。开头算的 4.12 元只包含实例和系统盘。

如果只是想试一试，用完先备份要留的文件。

再到控制台逐项检查实例、磁盘、EIP 和共享带宽，把确定不用的资源释放掉。

只关机，保留的资源仍可能产生费用。

---

## 相关阅读

- [纯 IPv6 VPS 部署 sing-box（WARP + hysteria2）](/guide/ipv6-vps-singbox)：WARP 的 IPv6 Endpoint 修复、NAT66 动态地址与 iplinks 查链接的更多踩坑细节。
