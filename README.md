# openstack-trove-images

Trove 的全部制品流水线,与 VM 操作系统镜像(`openstack-cloud-images`)分开维护。

Trove 代码来自 fork [`fivetime/openstack-trove`](https://github.com/fivetime/openstack-trove)
的 `master` 分支(fork 只有这一条工作分支:原来的 `master-fivetime` 已于 2026-10-10 在 5da7e09b 合入 `master` 并删除;基于上游 master 而非 stable/2026.1,因为上游 datastore 的工作都落在 master;同步上游用 opendev 的 openstack/trove)。这个 fork 按容器架构重新移植了 2020 年
`aa1d4d22 Datastore containerization` 删掉的 datastore,因此**guest 镜像、数据库镜像、
备份镜像都必须和 fork 配套**,不能用上游 tarballs / quay 上的现成品。

| 目录 | 制品 | 去向 | 状态 |
|---|---|---|---|
| `guest/` | guest 虚机镜像(Ubuntu noble + docker + trove-guestagent) | Glance | ✅ 流水线已建 |
| —— | 各数据库的容器镜像 | 不用构建:官方镜像经 harbor 代理缓存拉取 | ✅ |
| `backup/` | 各数据库的备份容器镜像 | ghcr.io,guest 经 harbor 代理缓存拉取 | ✅ 流水线已建 |

## guest 镜像

工作流 `.github/workflows/build-guest-image.yaml`。

**为什么必须从 fork 构建:** guest agent 的源码在构建时烤进镜像(`/opt/guest-agent`,
装进 `/opt/guest-agent-venv`),它和控制面(taskmanager/conductor)走 RPC。上游镜像里的
agent 不认识 fork 新增的 datastore。

**怎么保证同一 commit:** 直接用 fork 里的 `integration/scripts/trovestack build-image`
和它自带的 dib elements,不做改动。guest-agent element 通过 dib 的 source-repositories
取源码,流水线用 `DIB_REPOLOCATION_guest_agent` / `DIB_REPOREF_guest_agent` 把它指到
刚检出的那个 commit。构建完挂载镜像核对 `/opt/guest-agent` 的 HEAD,不等就失败。

**触发:** 每天 03:00 UTC 定时 + 手动(可指定 `trove_ref`、`force`)。每次先比较分支
头 commit 和 Glance 上最新 guest 镜像的 `trove_commit` 属性,相同就跳过。

**Glance 里的形态:**

- 名字 `trove-guest-ubuntu-noble-fivetime`,标签 `trove` + `fivetime`
- `raw` 格式 —— Glance 默认存储是 RBD,Cinder/Nova 只对 raw 做 COW 克隆
- `private`,owner = `service` 项目 —— Trove 用 service 项目的 trove 用户建实例,租户看不到
- 属性 `trove_commit=<sha>`、`hypervisor_type=qemu`(混合云调度需要)、`hw_rng_model=virtio`
- 只保留最近 3 版;还被 RBD 克隆占着的旧版删不掉,会跳过

datastore version 按**镜像标签**注册,不按 ID,新构建自动被新实例使用:

```bash
openstack datastore version create <版本> <datastore> <manager> "" \
    --image-tags trove,fivetime --active
```

### 构建期间优先 IPv4(`guest/elements/build-prefer-ipv4`)

构建在 chroot 里用 apt 和 pip 装包,二者都按 `getaddrinfo` 返回的顺序逐个试地址,IPv6 在前。
构建机的 IPv6 出网不通时,每个连接都要先等超时才轮到 IPv4。2026-09-29 实例:正常 15 分钟的构建,
在"装 guest agent 依赖"这一步卡到 90 分钟上限被取消,日志里全是
`ReadTimeoutError("HTTPSConnectionPool(host='pypi.org' ...` 后重试,平均每个请求 4 分钟。

**构建机自己配了优先 IPv4 也没用** —— chroot 里有它自己的 `/etc/gai.conf`。

这个元素在 `pre-install.d` 往 chroot 的 `/etc/gai.conf` 加一行优先 IPv4,在 `finalise.d` 删掉,
成品镜像和不带这个元素构建出来的一样;流水线挂载镜像核对时会确认这一行没有留下。
通过 master 的 trovestack 提供的 `DIB_LOCAL_ELEMENTS_PATH` + `TROVE_DIB_EXTRA_ELEMENTS` 接入,不改 fork 里的元素。

**怎么判断是不是这个问题**:手动跑 `Probe runner egress` 工作流(`.github/workflows/probe-egress.yaml`)。
它对 pypi.org、files.pythonhosted.org、opendev.org、archive.ubuntu.com 的**每一个地址**分别发请求。
2026-09-29 的结果:所有 IPv4 地址 200,**所有** IPv6 地址连接超时(不是部分地址)。
只发一个请求看通不通是不够的:各个客户端各自挑地址,一个通了不代表其它地址也通。

> 根因在网络侧(runner 所在租户网段的 IPv6 出网),不在这个仓库。这里只是让构建不受它影响。

### 构建期间用就近的 Ubuntu 源(`guest/elements/build-mirror`)

debootstrap 和 chroot 里的 apt 都从 `DIB_DISTRIBUTION_MIRROR` 取包,dib 的 `ubuntu-minimal` 会把这个地址原样写进
镜像的 `/etc/apt/sources.list`。2026-10-07 实例:默认源 http://archive.ubuntu.com/ubuntu 从构建机下载只有 30 KB/s,
debootstrap 每个包要 30 秒到 4 分钟,连续两次构建(正常 13 分钟)在 90 分钟上限被取消;同一时刻
http://ftp.jaist.ac.jp/pub/Linux/ubuntu 有 1.2 MB/s。

流水线现在把 `DIB_DISTRIBUTION_MIRROR` 设为 jaist(仓库变量 `DIB_DISTRIBUTION_MIRROR` 可覆盖),这个元素在 `finalise.d`
把 `sources.list` 的每一行 `deb` 改回 `DIB_BUILD_MIRROR_IMAGE`(默认 http://archive.ubuntu.com/ubuntu),并删掉从构建源
取来的包列表,成品镜像和用默认源构建出来的一样;流水线挂载镜像核对时会确认 `sources.list` 只剩默认源。

### 需要的仓库配置

Secrets(和 `openstack-cloud-images` 相同):`OS_AUTH_URL` `OS_USERNAME` `OS_PASSWORD`
`OS_PROJECT_NAME` `OS_PROJECT_DOMAIN_NAME` `OS_USER_DOMAIN_NAME` `OS_REGION_NAME`。
需要 admin 权限:把镜像 owner 设成 service 项目只有 admin 能做。

Variable:`OS_GATEWAY_VIP` —— runner 解析不了 `*.openstack.svc.cluster.local`,
流水线把 keystone/glance 的名字写进 `/etc/hosts` 指到网关 VIP(网关按 Host 头路由,
所以 URL 里必须保留名字,不能直接换成 IP)。

Runner:`self-hosted`(RaaS)。构建要 sudo、loop/nbd 设备和 debootstrap。

## OCI 系统容器的 guest 镜像(Incus、Kata)

工作流 `.github/workflows/build-guest-oci-image.yaml`(只手动触发,输入 `platform` 选
`incus` 或 `kata`),共用配方 `guest/oci/Containerfile`;每个平台一个目录
`guest/<platform>/`:基础层摘要 `pins.env`,只有该平台才要的文件 `files/`(`setup` 在构建
最后一步执行,`verify` 在工作流的验证步骤里进镜像执行)。

**是什么:** Trove 跑在 OCI 系统容器上时用的 guest,是一个 OCI 镜像而不是 qcow2:从
openstack-cloud-images 的 oci-system 流水线出的平台层按摘要 `FROM`,加 Ubuntu 归档快照里的
docker.io/containerd/runc/apparmor/iptables 和 guest agent。遵守两个驱动对派生镜像的规则:
不改 CMD/ENTRYPOINT/USER/WORKDIR/ENV/STOPSIGNAL(验证步骤逐项和基础层比),软件以 systemd
单元启用,不放密钥和 machine-id。

* **Incus**(nova-compute-incus,Flavor 授予 nesting):**Incus 层**
  `ghcr.io/fivetime/oci-system/incus`(带 fuse4fs)。Cinder 卷只能经 fuse4fs 挂,所以
  `files/setup` 写 `zz-incus-guest.conf`(`mount_options` 带 `allow_other`、`nofail`),并装
  `trove-data-volumes.service`:容器里没有 udev,fstab 挂载由它在 Docker 之前做,挂前先
  `e2fsck -p`(拦截挂载不做检查)。派生规则见 openstack-incus `doc/source/oci_system_images.rst`。
* **Kata**(nova-compute-kata,kata-worker):**Kata 层** `ghcr.io/fivetime/oci-system/kata`
  (PID 1 是 `/usr/libexec/nova-kata-init`)。Kata 是有自己内核的虚机,Cinder 卷由客户机内核
  直接挂 ext4,Kata 层在 `local-fs.target` 之前挂 fstab 条目(nova-kata-fstab),所以
  `files/setup` 什么都不加,挂载选项、开机挂载和 KVM 一样。契约见 openstack-nova-kata
  `doc/source/system_image_contract.rst`。

**guest agent 和 KVM 镜像是同一份:** 工作流检出 fivetime/openstack-trove 的同一个 commit
(带历史,pbr 要),在第一阶段用编译器装进 `/opt/guest-agent-venv`,只把 venv 和源码
(去掉 `.git`,commit 记在 `/opt/guest-agent/.commit` 和
`/usr/share/oci-system/trove-guest-commit`)拷进最终镜像;单元文件取自同一检出的
guest-agent dib element。镜像的 `ubuntu` 用户(基础镜像自带)有免密 sudo 和 docker 组,
没有密码。

**推到哪:** `ghcr.io/fivetime/trove/guest-<platform>:<trove commit 前 7 位>-<基础层快照>`
和 `:latest`,工作流摘要里打印 manifest 摘要。**不推 Glance**,发布在各自驱动的门禁之后手动做:

* Incus:在有合格 Incus 客户端的主机上跑 openstack-incus 的
  `tools/publish-incus-oci-system-image.py`(`--source ghcr:fivetime/trove/guest-incus@sha256:<摘要>`),
  它把 OCI 镜像规范化成 Incus unified 镜像,写 `hypervisor_type=lxd`、
  `hw_incus_data_volume_fuse=fuse4fs`、`trait:CUSTOM_INCUS_SYSTEM_CONTAINER=required` 等属性。
  镜像打标签 `trove-incus` + `fivetime`。
* Kata:`guest/kata/oci-archive.sh ghcr.io/fivetime/trove/guest-kata@sha256:<摘要> <目录>`
  写出未压缩的 OCI layout tar `system.oci.tar` 和 `glance-properties.json`
  (`disk_format=raw`、`container_format=bare`、`hw_kata_containerd_digest`、`os_admin_user`),
  上传时再加 `hypervisor_type=kvm`、`trait:CUSTOM_KATA_HOST=required`(只调度到 kata-worker 的
  隔离聚合),标签 `trove-kata` + `fivetime`。

标签都**不是** `trove`:datastore version 按"同时带全部标签的最新镜像"找图,带 `trove` 会被
KVM 的版本选中。各平台的 datastore version 用对应的 `image_tags` 注册(`-incus`、`-kata`
版本),镜像加 `trove_commit`。部署与测试记录见 OpenStack-Helm-Deploy.md §8.3.4.100 起。

## 数据库镜像

数据库本身用各家**官方镜像**,不需要构建。guest 虚机里的 docker 按
`[<datastore>] docker_image` + `:<datastore 版本号>` 拉取,指到 harbor 的代理缓存即可(匿名可拉):

| datastore | `docker_image` |
|---|---|
| mysql | `harbor.tue.jp/cache-dockerhub/library/mysql` |
| mariadb | `harbor.tue.jp/cache-quay/openstack.trove/mariadb`(上游自建,见 trove `playbooks/images/mariadb/`) |
| postgresql | `harbor.tue.jp/cache-dockerhub/library/postgres` |
| redis | `harbor.tue.jp/cache-dockerhub/library/redis` |
| percona | `harbor.tue.jp/cache-dockerhub/percona/percona-server` |
| pxc | `harbor.tue.jp/cache-dockerhub/percona/percona-xtradb-cluster` |
| mongodb | `harbor.tue.jp/cache-dockerhub/library/mongo`(⚠ 8.0 系列在 6.19+ 内核上拒绝启动 `SERVER-121912`,注册 8.2) |
| cassandra | `harbor.tue.jp/cache-dockerhub/library/cassandra` |
| couchdb | `harbor.tue.jp/cache-dockerhub/library/couchdb` |
| couchbase | `harbor.tue.jp/cache-dockerhub/library/couchbase`(社区版的 tag 是 `community-7.6.2`,⚠ 无前缀的 `7.6.2` 是企业版;Trove 拿**版本号**当 tag,所以 `--version-number community-7.6.2`) |
| vertica | `harbor.tue.jp/cache-dockerhub/opentext/vertica-k8s`(官方已不出 CE 镜像,用 k8s 镜像;tag 带 `-minimal`,版本号注册成 tag 如 `25.4.0-0-minimal`;⚠ 26.1 起不再接受镜像自带的 CE license,要用 `vertica_license` 模块装正式 license) |
| db2 | `harbor.tue.jp/cache-icr/db2_community/db2`(icr.io 的代理缓存,10-01 新建;社区版镜像,装 IBM 发的 license 即升级为对应版本,同一个镜像) |
| valkey | `harbor.tue.jp/cache-dockerhub/valkey/valkey` |
| keydb | `harbor.tue.jp/cache-quay/openstack.trove/keydb`(Docker Hub 上的 tag 是 `x86_64_v6.3.3` 这种带架构前缀的,对不上版本号;上游重打过 tag 放在 quay) |

**datastore 的版本号就是镜像 tag**(Victoria 起的规矩):注册 `7.2` 这个版本,拉的就是 `redis:7.2`。
上表每一行都用表里的版本实测过匿名拉取(2026-09-29);新增版本前先验证 tag 存在。

## 备份镜像

工作流 `.github/workflows/build-backup-images.yaml`,矩阵在 `backup/images.json`。

guest agent 做备份/恢复时,在这个镜像里执行 `python3 main.py --driver=<备份策略> ...`,所以镜像里
必须是 **fork 的** `backup/` 代码 —— 上游镜像不认识 fork 新增的驱动。tag 同样是 datastore 版本号。

- 产物:`ghcr.io/fivetime/trove/db-backup:1`(矩阵里 datastore 为 `none` 的一项),不带任何数据库的工具,
  用工作流自带的 token 经 `skopeo copy` 推送,不需要额外凭据
- guest 侧配置:`backup_docker_image = harbor.tue.jp/cache-ghcr/fivetime/trove/db-backup@sha256:...`(按摘要钉住),
  工具在 `backup_tool_image` 里跑(数据库自己的镜像,MySQL 系用 `percona-xtrabackup`),2026-12-08 trove rev 217 起
- 以前按数据库、按版本构建的 `db-backup-<datastore>:<版本>` 只给 rev 217 之前建的实例用(guest 配置在创建时写死)。
  一个版本最后一个这样的实例删掉后,就从矩阵里去掉、删包。2026-12-08 只剩 `postgresql 19`(一个集群在用)
- 在 GitHub 托管的 runner 上构建(只是 `docker build`,不需要 RaaS)
- 每天 03:30 UTC 定时 + 手动;只有 fork 的 `backup/` 目录自上次构建后有改动才重建
  (镜像标签 `jp.tue.trove.backup-revision` 记着构建时 `backup/` 的最后一个 commit)
- 推送前验证:按该 datastore 的默认备份策略,在镜像里照 `main()` 的顺序解析参数并导入驱动类
  (`backup/smoke.py`);同时确认一个不存在的驱动名会被拒绝

> 验证不能用 `main.py --driver=X --help`:`--help` 在校验驱动名之前就退出了,传一个不存在的驱动也返回 0。

> 首次推送后实测(2026-09-29):`ghcr.io/fivetime/trove/db-backup-redis:7.2` 直接匿名拉取 200,
> 经 `harbor.tue.jp/cache-ghcr/...` 匿名拉取也是 200,没有做任何可见性设置。
> 以后新增的镜像如果拉取返回 401/404,先到 GitHub 的 Packages 页面看这个包是不是 private。

新增 datastore 或版本:有 `backup_tool_image` 的 6 种(mysql/percona/pxc/mariadb/postgresql/mongodb)不需要备份镜像,
只要工具镜像有这个版本的标签;其余的用 tar,也不需要。下面是以前往矩阵加一行时的规则,改 `none` 那一项时仍然适用:`strategy` 填 guest agent 实际传给 `--driver` 的值,
即该 datastore 的 app 类 `get_backup_strategy()` 的返回值 —— **不一定等于** `[<datastore>] backup_strategy` 的默认值:
MySQL 和 Percona 的默认值是 `innobackupex`,实际永远返回 `xtrabackup`(`trove/guestagent/datastore/mysql/service.py`)。
第一版流水线从配置默认值取策略名,结果对 mysql 镜像验证的是 guest 不会用的驱动。

## 单元测试

`tools/run-unit-tests.sh <trove 检出目录> [flake8 路径...]` —— 在和服务镜像相同的 Python(3.12)与
约束文件下,跑 Trove 单元测试、备份容器单元测试和 flake8。先把检出目录复制一份再跑,
不会在源码树里留下 `.stestr`、`trove_test.sqlite` 之类;未提交的改动也会被带上。

测试**串行**执行:这些测试共用一个 sqlite 文件,并发跑会随机报 `database is locked`,
而且失败的用例每次都不一样,很容易被误判成代码问题。

