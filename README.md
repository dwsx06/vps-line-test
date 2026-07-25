# VPS线路测试怎么做？手把手教你从Ping到路由追踪，再用狗云实测给你看个明白

买VPS这事儿，价格看一年，线路看三年。

很多人挑VPS的时候，眼睛只盯着 CPU 核数、内存大小、带宽多少 Mbps、月付多少块钱。配置表一对比，挑便宜的下单，开开心心付款。结果服务器到手，ping 一测 280ms，晚上高峰期丢包 20%，建个小站动不动超时，远程桌面卡成 PPT。

为什么会这样？因为大家忽略了 VPS 选购里最关键、却最容易被忽视的一步——**VPS线路测试**。

这篇文章就聊聊线路测试这件事到底怎么搞，顺手拿狗云（DogYun）当样本，把测试方法、看数据的方法、套餐怎么选一次讲透。你不用是网络工程师，看完也能自己判断一台 VPS 的线路到底值不值。

---

## **一、为什么"VPS线路测试"是买服务器前必须做的功课**

VPS 这东西，配置高低决定它能干多少活，线路好坏决定它干得顺不顺。

简单说，线路就是数据从你这台机器出发，到国内用户之间走的"那条路"。同样是香港机房，有人走的 CN2 GIA 专线，几十毫秒稳得像本地局域网；有人走的国际公共线路，绕美国一圈再回来，ping 值能飙到 300+。

商家宣传页上写"香港直连""三网优化""CN2 线路"，听起来都挺美。但写归写，实际走的是哪条路，必须自己测了才算数。这就是 VPS线路测试存在的意义——**别信宣传页，信数据**。

测试要分两个方向：

- **去程**：从国内用户到 VPS 这段路，决定了访问网站/服务的体验
- **回程**：从 VPS 回到国内用户这段路，决定了你 SSH 操作、跑爬虫、下载文件的体验

很多商家只在去程做了优化（因为宣传好看），回程却绕路。真正良心的产品，去程回程都优化。

---

## **二、VPS线路测试的核心指标：看懂这四个就够了**

测试 VPS 线路，你不用搞懂 OSPF、BGP 这些复杂协议。盯死四个指标，基本就能判断。

**1. Ping 值（延迟）**

数据包从你这里发到服务器再回来的时间，单位毫秒。一般来说：

- 香港机房：30~60ms 算优秀，80ms 以内可接受
- 日本/韩国机房：50~80ms 算优秀
- 美国西海岸：150~180ms 算优秀，200ms 以上要警惕

但 ping 值低不等于线路好，还得看稳定性。

**2. 丢包率**

连续 ping 100 个包，丢了几个。丢包率超过 1% 就会影响体验，超过 5% 基本不能用。高峰期丢包尤其要警惕，很多线路白天稳如老狗，晚上八点准时拉胯。

**3. 路由追踪**

用 traceroute 或 mtr 看数据包经过哪些节点。这是判断线路类型的关键工具——

- 看到 `59.43.x.x` 这种 IP，是电信 CN2 GIA 专线，最优
- 看到 `202.97.x.x`，是电信 163 普通线路，高峰容易堵
- 看到 `218.61.x.x` 或 `219.158.x.x`，是联通 AS4837 或 AS9929
- 看到 `223.x.x.x`，是移动 CMI 直连

看路由不仅能判断线路优劣，还能揪出绕路问题。比如某香港 VPS 路由里出现洛杉矶节点，那就是经典的美西绕路。

**4. 带宽实测**

标称 100Mbps 不代表你能跑满。用 speedtest-cli 或者从国内节点下载测试，看实际能跑到多少。很多 VPS 高峰期只能跑出标称带宽的 30%。

---

## **三、VPS线路测试实用工具箱：在线派 + 命令行派**

测试工具分两类，建议两种都用，互相印证。

**在线测试工具（不用登录服务器就能测）**

- **itdog**（itdog.cn）：国内老牌测速站，输入 VPS 的 IP，能看全国各省三网到这台机器的 ping、丢包、路由，去程测试首选
- **ipip.net**：全球节点路由追踪，看回程路由很方便
- **ping.pe**：海外节点 ping 测试，看国际链路稳定性
- **boce.com**（博测）：三网丢包率测试，重点看晚高峰数据

**命令行测试脚本（登录服务器后跑）**

登录 VPS 后，几个一键脚本能帮你快速摸清底细：

bash
# 三网回程路由测试脚本（最常用）
wget -qO- https://raw.githubusercontent.com/Chennhaoo/SSH-Script-Best/main/bash/test_routesh.sh | bash

# LemonBench 综合测试
wget -qO- https://wangchong.info/bash/LemonBench.sh | bash

# superbench 性能 + 网络综合测试
wget -qO- https://down.vpsaff.net/script/superbench.sh | bash


跑完脚本会输出三网回程走的线路、各个节点延迟、丢包情况，一目了然。

> 一个小提醒：测路由别用 traceroute 命令本身，它的中间节点经常不回应，看到一堆 `* * *` 别慌。用 `mtr` 命令更靠谱，它会持续发包，统计每一跳的丢包率。

---

## **四、看懂线路标签：CN2 GIA、BGP、CMI 到底啥区别**

商家宣传里这些词满天飞，搞清楚含义，测试结果才看得明白。

| 线路类型 | 全称 | 特点 | 适用场景 |
|---------|------|------|---------|
| CN2 GIA | 电信下一代承载网精品线路 | 延迟低、稳定性高、晚高峰不堵 | 建站、跨境电商、对稳定性要求高 |
| CN2 GT | 电信下一代承载网普通线路 | 比 163 好一点，高峰仍可能堵 | 一般用途 |
| 163 | 电信普通骨干网 | 高峰期拥堵严重 | 预算极紧 |
| AS9929 / AS4837 | 联通优质线路 | 比 163 强，比 CN2 弱 | 联通用户为主 |
| CMI | 移动国际直连 | 移动用户访问好，电信联通一般 | 移动用户为主 |
| BGP | 边界网关协议多线 | 三网自动选路，整体均衡 | 不挑运营商 |

> BGP 多线听着像万金油，但实际质量取决于商家怎么配。同样是 BGP，有人三网都走 CN2 GIA + AS4837 优质组合，有人却把电信走 163 塞进 BGP 里凑数。

所以看到 BGP 别盲目下单，还是要 traceroute 看实际走的路。

---

## **五、用狗云做样本：一条线路体系怎么测才算全面**

光说不练假把式。拿狗云（DogYun）做样本——这家是 2019 年成立的小众云服务商，主打香港、日本、韩国、美国机房，按小时计费的弹性云和按月付的经典云两条产品线并行，套餐多到能从 7.5 元/月排到几千元/月，正好用来演示线路测试怎么落地。

狗云自营香港机房接入了相当多的运营商线路：除了精品套餐里包含的 CN2+CU+CMI 三网优化，还接入了 HKIX、EIE、TPIX、NTT、HE、Telstra、Retn、Cogent、GSL、Voxility。这种"线路大杂烩"的设计，意味着不同套餐走不同路，必须分开测。

按第三方测评站点 digvps 的实测数据，狗云几个主力机房的线路走向大致如下：

**香港-MG-BGP 系列**（弹性云，BGP 多线）：

- 电信去程：CN2
- 移动去程：CMI
- 联通去程：AS4837
- 回程三网：10099（联通精品）
- 简评：少数香港原生 IP 产品之一，单线程可满速，但偶有路由切换

**香港-MG-GB 系列**（大带宽弹性云）：

- 电信去程/回程：163（普通骨干）
- 移动：CMI/CMI
- 联通：AS4837/AS4837
- 简评：移动访问体验最佳，电信高峰期可能拥堵

**香港-EQ 系列**（AMD EPYC 7003 平台）：

- 电信去程：CN2，回程：CMI
- 联通：AS4837/AS4837
- 简评：硬件性能强，线路去程精品、回程 CMI，IP 质量好

**香港-KC 系列**（经典云，可加高防 IP）：

- 电信：CN2/CN2
- 移动：CMI/CMI
- 联通：AS4837/AS4837
- 简评：三网优化最均衡，CPU 已升级 EPYC

**日本-CMI 系列**：

- 走移动 CMI 直连，延迟较低
- 简评：CMI 线路绕道较少，适合移动用户为主的场景

**韩国经典云**：

- 电信去程 CN2、回程 163
- 移动 CMI/CMI
- 联通 AS4837/AS4837
- 简评：稀有的韩国直连线路之一，IP 干净

看出来没？同样是狗云香港机房，KC 系列电信双向 CN2，GB 系列电信双向 163，EQ 系列去程 CN2 回程 CMI——**不分别测根本不知道买的是哪条线**。这就是为什么 VPS线路测试必须落到具体套餐，不能笼统说"这家机房线路好"。

---

## **六、狗云全套餐对比表：线路 + 配置 + 价格一次看清**

为了帮你做选择，下面这张表把狗云目前官网在售的全部套餐列了出来。价格、配置、带宽、计费周期一目了然，购买链接都直接指向对应套餐的下单页。

### **香港机房**

| 套餐名 | CPU | 内存 | 硬盘 | 带宽 | 计费周期 | 价格 | 购买 |
|--------|-----|------|------|------|---------|------|------|
| HK.MG.IPV6 | 1核 | 1G | SSD 20G | 500Mbps | 半年付 | ¥45 |  [下单](https://vm.dogyun.com/server/create/96?ref=vipgo) |
| HK.MG.GB.S | 1核 | 1G | SSD 20G | 500Mbps | 半年付 | ¥65 |  [下单](https://vm.dogyun.com/server/create/93?ref=vipgo) |
| HK.MG.GB.M | 2核 | 2G | SSD 40G | 750Mbps | 季付 | ¥65 |  [下单](https://vm.dogyun.com/server/create/94?ref=vipgo) |
| HK.MG.GB.XM | 2核 | 4G | SSD 60G | 1Gbps | 月付 | ¥30 |  [下单](https://vm.dogyun.com/server/create/97?ref=vipgo) |
| HK.MG.GB.L | 4核 | 4G | SSD 80G | 1.5Gbps | 月付 | ¥40 |  [下单](https://vm.dogyun.com/server/create/98?ref=vipgo) |
| HK.MG.BGP.S | 1核 | 1G | SSD 20G | 100Mbps | 月付 | ¥25 |  [下单](https://vm.dogyun.com/server/create/100?ref=vipgo) |
| HK.MG.BGP.M | 2核 | 2G | SSD 40G | 200Mbps | 月付 | ¥45 |  [下单](https://vm.dogyun.com/server/create/101?ref=vipgo) |
| HK.MG.BGP.XM | 2核 | 4G | SSD 60G | 300Mbps | 月付 | ¥65 |  [下单](https://vm.dogyun.com/server/create/102?ref=vipgo) |
| HK.MG.BGP.L | 4核 | 4G | SSD 80G | 400Mbps | 月付 | ¥80 |  [下单](https://vm.dogyun.com/server/create/114?ref=vipgo) |
| HK.MG.BGP.XL | 4核 | 8G | SSD 120G | 500Mbps | 月付 | ¥110 |  [下单](https://vm.dogyun.com/server/create/115?ref=vipgo) |
| HK.MG.BGP.XXL | 8核 | 8G | SSD 160G | 500Mbps | 月付 | ¥140 |  [下单](https://vm.dogyun.com/server/create/148?ref=vipgo) |
| HK.MG.BGP.XXXL | 8核 | 16G | SSD 240G | 500Mbps | 月付 | ¥200 |  [下单](https://vm.dogyun.com/server/create/124?ref=vipgo) |
| HK.ST.S | 1核 | 1G | HDD 250G | 1Gbps | 月付 | ¥40 |  [下单](https://vm.dogyun.com/server/create/150?ref=vipgo) |
| HK.ST.M | 2核 | 2G | HDD 500G | 2Gbps | 月付 | ¥80 |  [下单](https://vm.dogyun.com/server/create/151?ref=vipgo) |
| HK.ST.L | 4核 | 4G | HDD 1000G | 3.5Gbps | 月付 | ¥140 |  [下单](https://vm.dogyun.com/server/create/152?ref=vipgo) |
| HK.ST.XL | 8核 | 8G | HDD 2000G | 5Gbps | 月付 | ¥260 |  [下单](https://vm.dogyun.com/server/create/153?ref=vipgo) |
| HK.CLD.S | 1核 | 1G | SSD 20G | 50Mbps | 月付 | ¥25 |  [下单](https://vm.dogyun.com/server/create/36?ref=vipgo) |
| HK.CLD.M | 1核 | 1G | SSD 30G | 60Mbps | 月付 | ¥35 |  [下单](https://vm.dogyun.com/server/create/55?ref=vipgo) |
| HK.CLD.L | 1核 | 2G | SSD 40G | 70Mbps | 月付 | ¥50 |  [下单](https://vm.dogyun.com/server/create/38?ref=vipgo) |
| HK.HIGH.S | 2核 | 4G | SSD 60G | 80Mbps | 月付 | ¥80 |  [下单](https://vm.dogyun.com/server/create/52?ref=vipgo) |
| HK.HIGH.M | 4核 | 8G | SSD 120G | 80Mbps | 月付 | ¥150 |  [下单](https://vm.dogyun.com/server/create/53?ref=vipgo) |
| HK.HIGH.L | 8核 | 16G | SSD 180G | 80Mbps | 月付 | ¥250 |  [下单](https://vm.dogyun.com/server/create/54?ref=vipgo) |
| HK.KC.S | 1核 | 1G | SSD 20G | 25Mbps | 月付 | ¥35 |  [下单](https://vm.dogyun.com/server/create/141?ref=vipgo) |
| HK.KC.M | 2核 | 2G | SSD 40G | 30Mbps | 月付 | ¥60 |  [下单](https://vm.dogyun.com/server/create/136?ref=vipgo) |
| HK.KC.XM | 2核 | 4G | SSD 60G | 35Mbps | 月付 | ¥90 |  [下单](https://vm.dogyun.com/server/create/137?ref=vipgo) |
| HK.KC.L | 4核 | 4G | SSD 80G | 40Mbps | 月付 | ¥100 |  [下单](https://vm.dogyun.com/server/create/138?ref=vipgo) |
| HK.KC.XL | 4核 | 8G | SSD 120G | 45Mbps | 月付 | ¥150 |  [下单](https://vm.dogyun.com/server/create/139?ref=vipgo) |
| HK.KC.XXL | 8核 | 8G | SSD 160G | 50Mbps | 月付 | ¥180 |  [下单](https://vm.dogyun.com/server/create/140?ref=vipgo) |
| HK.KC.XXXL | 8核 | 16G | SSD 240G | 50Mbps | 月付 | ¥260 |  [下单](https://vm.dogyun.com/server/create/142?ref=vipgo) |
| HK.EQ.S | 1核 | 1G | NVMe 20G | 50Mbps | 月付 | ¥35 |  [下单](https://bit.ly/Dogyun) |
| HK.EQ.M | 2核 | 2G | NVMe 40G | 75Mbps | 月付 | ¥60 |  [下单](https://bit.ly/Dogyun) |
| HK.EQ.L | 4核 | 4G | NVMe 80G | 100Mbps | 月付 | ¥120 |  [下单](https://bit.ly/Dogyun) |
| HK.EQ.XL | 8核 | 8G | NVMe 160G | 125Mbps | 月付 | ¥220 |  [下单](https://bit.ly/Dogyun) |
| HK.MINI | 1核 | 0.75G | SSD 15G | 30Mbps | 年付 | ¥150 |  [下单](https://vm.dogyun.com/server/create/83?ref=vipgo) |
| HK.SMALL | 1核 | 1G | SSD 25G | 30Mbps | 年付 | ¥276 |  [下单](https://vm.dogyun.com/server/create/39?ref=vipgo) |
| HK.MEDIUM | 1核 | 2G | SSD 50G | 30Mbps | 年付 | ¥396 |  [下单](https://vm.dogyun.com/server/create/40?ref=vipgo) |
| HK.LARGE | 2核 | 4G | SSD 80G | 30Mbps | 年付 | ¥780 |  [下单](https://vm.dogyun.com/server/create/41?ref=vipgo) |

### **日本 / 韩国 / 美国 / 重庆机房**

| 套餐名 | 位置 | CPU | 内存 | 硬盘 | 带宽 | 计费周期 | 价格 | 购买 |
|--------|------|-----|------|------|------|---------|------|------|
| JP.CMI.S | 日本 | 1核 | 1G | SSD 20G | 100Mbps | 月付 | ¥30 |  [下单](https://vm.dogyun.com/server/create/87?ref=vipgo) |
| JP.CMI.M | 日本 | 1核 | 2G | SSD 40G | 200Mbps | 月付 | ¥45 |  [下单](https://vm.dogyun.com/server/create/88?ref=vipgo) |
| JP.CMI.L | 日本 | 2核 | 4G | SSD 60G | 300Mbps | 月付 | ¥80 |  [下单](https://vm.dogyun.com/server/create/89?ref=vipgo) |
| KR.S | 韩国 | 1核 | 1G | SSD 20G | 30Mbps | 月付 | ¥25 |  [下单](https://bit.ly/Dogyun) |
| KR.M | 韩国 | 1核 | 2G | SSD 40G | 30Mbps | 月付 | ¥40 |  [下单](https://bit.ly/Dogyun) |
| KR.L | 韩国 | 2核 | 2G | SSD 60G | 30Mbps | 月付 | ¥50 |  [下单](https://bit.ly/Dogyun) |
| SJ.CU.A | 美国 | 1核 | 0.375G | SSD 10G | 500Mbps | 月付 | ¥25 |  [下单](https://vm.dogyun.com/server/create/33?ref=vipgo) |
| SJ.CU.B | 美国 | 1核 | 0.5G | SSD 15G | 1000Mbps | 月付 | ¥40 |  [下单](https://vm.dogyun.com/server/create/34?ref=vipgo) |
| CQ.V6.A | 重庆 | 1核 | 1G | SSD 20G | 25Mbps | 季付 | ¥30 |  [下单](https://vm.dogyun.com/server/create/90?ref=vipgo) |
| CQ.V6.B | 重庆 | 1核 | 2G | SSD 40G | 25Mbps | 季付 | ¥45 |  [下单](https://vm.dogyun.com/server/create/91?ref=vipgo) |
| CQ.V6.C | 重庆 | 2核 | 4G | SSD 60G | 50Mbps | 月付 | ¥30 |  [下单](https://vm.dogyun.com/server/create/92?ref=vipgo) |
| CQ.S | 重庆 | 2核 | 4G | SSD 60G | 50Mbps | 月付 | ¥100 |  [下单](https://vm.dogyun.com/server/create/84?ref=vipgo) |
| CQ.M | 重庆 | 4核 | 8G | SSD 120G | 75Mbps | 月付 | ¥180 |  [下单](https://vm.dogyun.com/server/create/85?ref=vipgo) |
| CQ.L | 重庆 | 8核 | 16G | SSD 180G | 100Mbps | 月付 | ¥280 |  [下单](https://vm.dogyun.com/server/create/86?ref=vipgo) |

> 部分套餐在 digvps 等第三方测评站和 vpshub 的报价页面中显示"缺货"状态，下单前以官网实时库存为准。EQ 系列在 digvps 实测数据时间较老，建议购买前先用在线测速工具核查 IP 段。

---

## **七、狗云最新优惠码与活动：2026 年 7 月周年庆**

写测评不谈优惠码等于没写。狗云近期的促销信息如下，实测可用：

**7 周年庆活动（2026 年 7 月 21 日 - 7 月 27 日）**

- **充值返赠**：单笔充值每满 100 元送 10 元
- **幸运大转盘**：每日抽取 5 折码、流量包、余额等奖品
- **等级福利**：LV2 及以上用户可免费随机续期一台经典云（最高三个月）；LV1 用户可免费领弹性云通用流量包（最高 600G）

**长期可用优惠码**

- `丙午`：新开弹性云 7 折，新开经典云 8 折（特价机除外），续费同价
- `2026`：弹性云 7 折，经典云 8 折（同上）
- `jian100`：新开独立物理服务器立减 100 元

> 优惠码叠加规则需要以下单页面显示为准，部分特价套餐不参与折扣。如果想直接用上面这些码下单，可以走 👉 [狗云官网入口](https://bit.ly/Dogyun) 注册并使用。

狗云还有个挺有意思的"机龄计划"：弹性云服务器使用时间越长，月费越低，等于用得越久越便宜。对于长期挂站、跑服务的用户，这一点比单纯的折扣更划算。

---

## **八、实测流程演示：拿到狗云 VPS 后该怎么测**

下单之后服务器开通，别急着部署业务，先用 30 分钟做一轮完整测试。

**第一步：基础延迟测试**

登录服务器，执行：

bash
ping -c 100 www.baidu.com


看平均延迟、最小延迟、最大延迟、丢包率。再用 itdog 输入你的服务器 IP，看全国各省三网去程延迟。

**第二步：三网回程路由**

bash
mtr -n -c 100 --report 114.114.114.114
mtr -n -c 100 --report 223.5.5.5


第一条测电信回程，第二条测联通回程。重点看是否出现 `59.43.x.x`（CN2 GIA）、`218.61.x.x`（AS4837）等优质节点。

**第三步：移动 CMI 回程**

bash
mtr -n -c 100 --report 211.136.17.107


看是否走 CMI 直连，是否绕道。

**第四步：带宽实测**

bash
wget -qO- https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py | python3


或者用国内节点测速，看实际能跑到多少 Mbps。

**第五步：晚高峰复测**

晚上 8 点到 10 点之间，重复一遍 ping 和 mtr，对比白天的数据。如果晚高峰丢包率突然飙到 5% 以上，那这条线路就属于"白天好晚上烂"的类型，建站要慎用。

把五步数据汇总到一张表，你这台 VPS 的真实线路画像就清晰了。

---

## **九、选购建议：根据测试目的挑套餐**

测了一圈下来，怎么挑？给你几个具体场景的建议：

**场景一：建站 / 跨境电商 / 企业官网**

稳定性 > 极致低延迟。优先选 👉 [HK.KC 系列](https://vm.dogyun.com/server/create/141?ref=vipgo) ——三网双向 CN2/CMI/AS4837 优化，原生 IP 解锁好，CPU 已升级 EPYC，价格从 35 元/月起。年付预算更紧的话，HK.MEDIUM（396 元/年）也是经典云三网优化套餐。

**场景二：移动用户为主的轻量应用**

走 CMI 直连最稳。👉 [JP.CMI 系列](https://vm.dogyun.com/server/create/87?ref=vipgo) 日本 CMI 直连延迟较低，HK.MG.GB 大带宽系列回程也是 CMI，移动用户访问体验最佳。

**场景三：大带宽 / 跑流量场景**

追求高带宽低单价。👉 [HK.ST 大盘系列](https://vm.dogyun.com/server/create/150?ref=vipgo) 给到 5Gbps 带宽 + 40T 月流量，做图床、视频中转、大文件分发再合适不过。

**场景四：临时性 / 短期测试需求**

按小时计费的弹性云更划算。狗云弹性云起步 29.52 元/月，按小时折算后用一两天销毁，成本极低，适合跑爬虫、做技术验证。走 👉 [狗云弹性云入口](https://bit.ly/Dogyun) 可以自定义配置下单。

**场景五：硬件性能优先**

跑编译、跑数据库、跑 AI 推理的，CPU 和磁盘 IO 是关键。👉 [HK.EQ 系列](https://bit.ly/Dogyun) 用 AMD EPYC 7003 + DDR4 + NVMe SSD，是这个价位里少有的高性能组合。

---

## **十、写在最后：测了再买，买了再测**

VPS线路测试这件事，本质就是"用数据驱动作决定"。

下单前测，能避免花冤枉钱买到绕路机器；下单后再测，能确认这台机器实际表现符合预期；用一段时间后定期测，能发现线路是否被商家悄悄调整。狗云这类多机房、多套餐、多线路的产品尤其如此——同样是香港机房，KC、MG-BGP、MG-GB、EQ、CLD 五个系列线路走向各不相同，不分开测根本没法对比。

记住一句话：**宣传页上的"三网优化"是营销语言，traceroute 里的 `59.43` 才是真相**。

把这篇文章里的测试方法、工具、判断标准用起来，再结合上面的套餐表挑一个适合自己场景的，基本就不会踩坑了。如果你想直接看看狗云当前在售的套餐和优惠，可以走 👉 [狗云官网入口](https://bit.ly/Dogyun) 查看实时库存和价格。

祝各位测试顺利，买到走 CN2 GIA 不绕路的好机器。
