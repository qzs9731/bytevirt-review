# ByteVirt 靠谱吗：会不会跑路、便宜有没有代价、第一次该买哪一档？（附全套餐价格表与退款条款逐条核对）

ByteVirt 靠谱吗？就目前能公开查到的信息看，它没有明显的跑路迹象：2023 年成立，运营主体是注册在美国密苏里州 Harrisonville 的 ByteVirt LLC，实际团队是国人，工单和 Telegram 都用中文，官方 FAQ 明列支付宝、银联（云闪付）和 USDT。同时它有三个能查实的短板：成立才三年、官方不承诺 SLA、2025 年 5 月有过一次约 5 小时的美西断电记录（第三方记录，受影响机房和补偿方案未核实）。

这篇不重复商家介绍，只回答三件事：便宜的价格背后有哪些具体代价，退款条款到底卡在哪几个条件上，以及第一次买该买哪一档。所有价格来自官网产品页和第三方自费实测，变化很快，下单前请以结算页显示为准。

> **大多数人第一次买，从这三档里挑就够了**
> - 只想花十几美元试水、做落地或跑脚本：香港 Lite 512MB，**$12/年**；美国标准 512MB 也是 **$12/年**。
> - 要国内访问质量、搭梯子或建小站：洛杉矶 CN2 GIA 512MB，**$66/年**（这一档只有年付）。
> - 要香港住宅 IP 做社媒或流媒体：香港 ISP 512MB，**$5.50/月**起。
>
> 👉 [打开 ByteVirt 套餐页核对当前库存与价格](https://bytevirt.com/aff.php?aff=2324)

## 全套餐价格表：按线路分五组

官方选购页把线路按回国优先程度排了序，原文是 **CN2 GIA > Elite > Signature > China Optimized > Standard > Lite**。这个排序比价格表更有用，因为它直接告诉你哪些系列是给国内访问优化的，哪些不是。

### 洛杉矶 CN2 GIA：唯一在页面上写明线路名的系列

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-CN2 GIA-LA | 1核 / 512MB / 15GB SSD | 500GB @ 100Mbps | **$66.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-CN2 GIA-LA | 1核 / 1GB / 20GB SSD | 1TB @ 300Mbps | **$12.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-CN2 GIA-LA | 2核 / 2GB / 40GB SSD | 2TB @ 500Mbps | **$24.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-3072-KVM-CN2 GIA-LA | 3核 / 3GB / 60GB SSD | 3TB @ 500Mbps | **$36.30/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-CN2 GIA-LA | 4核 / 4GB / 100GB SSD | 4TB @ 500Mbps | **$48.40/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G100G1T-CN2 GIA-LA | 4核 / 8GB / 100GB SSD | 1TB @ 500Mbps | **$27.50/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8C16G100G10T-CN2 GIA-LA | 8核 / 16GB / 100GB SSD | 10TB @ 500Mbps | **$242.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |

512MB 那档只提供年付，想先月付试一个月的人得从 1GB 的 $12/月起步。4核8G 和 4核4G 两档价格倒挂（$27.50 比 $48.40 便宜），因为前者流量只有 1TB，后者给到 4TB，买之前看清楚自己要的是内存还是流量。

### 洛杉矶 Elite 与 Signature：便宜一档的回国线路

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-1024-KVM-Elite-LA | 1核 / 1GB / 20GB SSD | 1TB @ 500Mbps | **$5.50/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Elite-LA | 2核 / 2GB / 40GB SSD | 2TB @ 800Mbps | **$13.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Signature-LA | 2核 / 2GB / 20GB SSD | 2TB @ 800Mbps | **$80.00/年**（原价 $96） | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-3072-KVM-Signature-LA | 3核 / 3GB / 30GB SSD | 3TB @ 800Mbps | **$120.00/年**（原价 $144） | [购买](https://bytevirt.com/aff.php?aff=2324) |

Elite 1GB 月付 $5.50，和 CN2 GIA 512MB 年付折算下来差不多，但计费周期短、可以先试。Elite 的回程按第三方测评站内的记录是移动 CMIN2 加联通 9929 组合，这个系列还没有公开的实测数据，下单前建议问客服确认具体机型走哪条回程，开通后用 NextTrace 或 backtrace 自己验一遍。

### ISP 住宅 IP：香港与日本

| 套餐 | 地区 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-ISP-HK | 香港 | 1核 / 512MB / 15GB SSD | 500GB @ 500Mbps | **$5.50/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-ISP-HK | 香港 | 1核 / 1GB / 20GB SSD | 1TB @ 500Mbps | **$8.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-ISP-JP | 日本 | 1核 / 512MB / 15GB SSD | 500GB @ 300Mbps | **$25.00/季** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-ISP-JP | 日本 | 1核 / 1GB / 20GB SSD | 1TB @ 300Mbps | **$10.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |

这组卖的是 IP 属性，不是线路。做 TikTok、注册社媒账号、看地区限定内容的人买它；拿来建站或搭梯子属于浪费钱。**

### 亚太精品：东京与新加坡

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-KVM-Premium-JP | 1核 / 512MB / 15GB SSD | 500GB @ 500Mbps | **$16.88/半年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Premium-JP | 1核 / 1GB / 30GB SSD | 1TB @ 800Mbps | **$15.00/季** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-JP-KVM-DC3（东京 NTT） | 1核 / 1GB / 10GB SSD | 750GB @ 500Mbps | **$22.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Premium-SG | 2核 / 2GB / 50GB SSD | 1.5TB @ 1Gbps | **$15.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |

DC3 的 $22/年 是全表里性价比最突出的一档，1GB 内存、年付二十多美元。它的上游是 DMIT 的 NTT 线路（第三方转述），联通方向体验口碑好，但这也意味着上游波动会直接传到你机器上。

### LITE：低价落地机，不是回国线路

| 套餐 | 地区 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| VPS-512-KVM-Lite-HK | 香港 | 1核 / 512MB / 5GB NVMe | 1.5TB @ 500Mbps | **$12.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Lite-HK | 香港 | 1核 / 1GB / 10GB | 2.5TB @ 500Mbps | **$6.00/季** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Lite-HK | 香港 | 2核 / 2GB / 20GB NVMe | 5TB @ 500Mbps | **$2.50/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-KVM-Lite-HK | 香港 | 2核 / 4GB / 40GB | 15TB @ 800Mbps | **$10.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-KVM-Lite-HK | 香港 | 4核 / 8GB / 60GB | 20TB @ 1Gbps | **$20.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-Lite-TW | 台湾 | 1核 EPYC / 512MB / 10GB NVMe | 1TB @ 500Mbps | **$11.00/半年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Lite-TW | 台湾 | 1核 EPYC / 1GB / 10GB NVMe | 2TB @ 800Mbps | **$9.00/季** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Lite-TW | 台湾 | 2核 EPYC / 2GB / 20GB NVMe | 20TB @ 1Gbps | **$25.00/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-SG | 新加坡 | 1核 / 512MB / 8GB SSD | 500GB @ 500Mbps | **$16.88/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-US | 美国 | 2核 / 2GB / 20GB SSD | 5TB @ 600Mbps | **$2.50/月** | [购买](https://bytevirt.com/aff.php?aff=2324) |

这组里最容易买错的是香港 Lite。它的 IPv4 是美国原生 IP，IPv6 才是香港原生，本质是一台落地机；台湾 Lite 的 IPv4 也不是台湾本地原生。想要本地 IP 的，往上走 ISP 或 Premium 系列。

### 标准款：美国、日本、新加坡、土耳其

| 套餐 | 地区 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| VPS-512-US | 美国 | 1核 / 512MB / 5GB SSD | 1.5TB @ 500Mbps | **$12.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-US | 美国 | 1核 / 1GB / 10GB SSD | 2.5TB @ 500Mbps | **$24.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-US | 美国 | 2核 / 4GB / 40GB SSD | 15TB @ 800Mbps | **$100.00/年起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-US | 美国 | 4核 / 8GB / 80GB SSD | 15TB @ 800Mbps | **$210.00/年起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-JP | 日本 | 1核 / 512MB / 8GB NVMe RAID1 | 500GB @ 500Mbps | **$16.88/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-JP | 日本 | 1核 / 1GB / 10GB NVMe RAID1 | 750GB @ 500Mbps | **$22.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-JP | 日本 | 2核 / 2GB / 15GB NVMe RAID1 | 1TB @ 500Mbps | **$8.00/季起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2560-JP | 日本 | 2核 / 2.5GB / 20GB NVMe RAID1 | 1.5TB @ 500Mbps | **$3.50/月起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-JP | 日本 | 2核 / 4GB / 40GB NVMe RAID1 | 2TB @ 500Mbps | **$6.00/月起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-JP | 日本 | 4核 / 8GB / 60GB NVMe RAID1 | 2.5TB @ 800Mbps | **$12.00/月起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-SG | 新加坡 | 1核 / 512MB / 8GB NVMe RAID1 | 500GB @ 500Mbps | **$16.88/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-SG | 新加坡 | 1核 / 1GB / 10GB NVMe RAID1 | 750GB @ 500Mbps | **$22.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-SG | 新加坡 | 2核 / 2GB / 20GB SSD | 1TB @ 500Mbps | **$8.00/季起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-SG | 新加坡 | 2核 / 4GB / 40GB NVMe RAID1 | 2TB @ 500Mbps | **$5.00/月起** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-TR | 土耳其 | 1核 / 512MB / 6GB SSD | 750GB @ 500Mbps | **$14.00/年** | [购买](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-TR | 土耳其 | 1核 / 1GB / 12GB SSD | 1.5TB @ 500Mbps | **$20.00/年起** | [购买](https://bytevirt.com/aff.php?aff=2324) |

官方另有 NAT 年付 $8.80 起的产品线，以及德国 NAT 款（$4/年起）。同系列更高的档位和部分库存紧张的档位页面标价会变动，官方 ToS 写明价格随库存调整、仅对新订单有效，看表不如看结算页。

## ByteVirt 靠谱吗：能查到的正面证据和负面证据

先说正面的四条。

运营主体可查。官网页脚地址 ByteVirt LLC, Harrisonville, MO，与 LLC 注册州一致，域名多年续费，产品线从最早的 NAT 小鸡扩到标准 KVM、CN2 GIA、ISP 家宽，Telegram 频道保持活跃、经常补货。第三方测评站对它的评价是“比纯野鸡靠谱”。

线路信息透明度高于同价位。官方 Looking Glass 列出 18 个节点：香港 3 个（含 HK Cable TV 原生宽带）、东京 5 个（含 IIJ 原生宽带）、新加坡 2 个、台北 1 个、洛杉矶 5 个、盐湖城 1 个，全部给 IPv4，其中 16 个另有 IPv6。每个产品页直接挂对应 LG 入口，下单前可以自己 ping、跑 mtr，这一点在几十美元一年的价位里不常见。

有明确的服务协议和退款条款。白纸黑字写在 ToS 里，条件苛刻但规则清楚，不是“看心情退”。

退款处理有正面记录。第三方评测站提到，圣何塞 ISP IP 上线后用户对 IP 段不满意，商家给所有用户全额退款。这条来自单一来源，未经独立核实，只能作为参考。

再看负面的四条。

成立时间只有三年。2023 年起步意味着没有跨经济周期、跨上游变更的长期运行样本。第三方测评给的建议直白：不要把关键业务全押上去。这句话我认同。

2025 年 5 月有过一次约 5 小时的美西断电。第三方博客记录 2025-05-06 美西大断电，断线商家名单里包含 bytevirt，受影响的具体机房、恢复时间和是否补偿都没有核实。这条记录本身不能说明服务质量，但它说明一件事：出问题时你没法拿 SLA 去要赔偿。

官方不承诺 SLA。ToS 里没有可用率承诺，也没有响应时限承诺。官方另设了状态页 kk.bytevirt.net（Uptime Kuma 搭的），按亚太、北美分组监控 HK1-5、JP3-10、SG、TW、LA-CN2 等节点，能看到历史状态，但没有赔付机制。

部分线路依赖上游。东京 DC3 走上游的 NTT、CN2 GIA 走电信出口，上游抖一下你就跟着抖。这不是 ByteVirt 独有的问题，所有做中转线路的商家都一样，但预算有限的用户容易忽略。

结论是“靠谱但有边界”：它不像临时起意圈钱跑路的站，也不像能托管生产环境的服务商。把它放在备用机、落地机、个人梯子、测试环境这个层级，风险可控；把唯一的生产数据库放上去，是在赌。

## 退款条款：三个条件同时满足才成立

这是前排文章最容易写错的部分。官方 ToS 的 Money Back Guarantee 要求同时满足两个前提：**从账户注册起 7 天内提出**，且**是新客户的首个服务**。注册超过 24 小时才申请，要扣 $1 手续费。

几个容易踩的点：

- 退款只覆盖 VPS 方案本身，cPanel、DirectAdmin 这类控制面板加购不退。
- **TW-ISP 产品页单独标注了「No refunds for this product」**，这类明确写死不退的，别抱侥幸。
- 带随机配置的特别款同样不支持退款。
- **USDT（TRC20）付款的订单不可退款**，这是官方 ToS 写明的。用 USDT 图方便的人，等于主动放弃了退款窗口。
- 是否全额退、退到哪个账户，官方条款没有写清楚。

换句话说，“7 天退款”这个说法只对了一小半。第二个服务不适用，第七天之后不适用，USDT 付的不适用，TW-ISP 不适用。买之前先想清楚这一单是不是“试试看”，如果是，就用支付宝或银联付款，在 24 小时内决定去留最省钱。

👉 [在结算页确认当前退款条款与支付方式](https://bytevirt.com/aff.php?aff=2324)

另外两条写在条款和产品页里、但很少有人提的规则：

**超流量限速到 1Mbps，不会停机。** 官方原文是「Port speed limited to 1Mbps after traffic exceeded」。500GB 流量跑完不会断网，但速度掉到 1Mbps 之后基本只能应急。买之前算一下自己的月流量：一个人搭梯子，500GB 通常够；跑下载或者多人共用，直接看 2TB 起步的档位。

**服务是 unmanaged。** ToS 第 4 条写明只提供与服务器运行相关的硬件支持，除下单时选择的安装项外不提供软件支持，也不对客户自行配置导致的宕机负责。翻译过来就是：系统装不上、面板配不通、被自己 iptables 锁在外面，这些都得自己解决。工单和 Telegram 群是中文的，沟通没障碍，但别指望有人帮你调环境。所有套餐标配 3 个快照位和 1 个备份位、KVM 虚拟化，出了问题先靠快照回滚。

## 第三方实测数据：洛杉矶 CN2 GIA 512MB

以下数据来自第三方测评站自费购买的洛杉矶 CN2 GIA 512MB（$66/年那台），不是本文实测。测试机是 AMD EPYC 7702P 单核、512MB 内存、15GB 硬盘、Ubuntu 22.04 开 BBR，2025 年 10 月和 2026 年 2 月测了两次，第二次时已连续运行 120 天。

| 项目 | 结果 |
| --- | --- |
| 三网回程 | 北京、上海、广州、成都三网 12 个节点全部走电信 CN2，两次测试一致 |
| 全国平均延迟 | 163ms（电信 157 / 联通 175 / 移动 158），最快上海电信 130ms |
| 丢包 | 约 0.5%，14 个节点里 12 个为 0% |
| CPU 跑分 | sysbench 单核 1625，内存写入 5331.88 MiB/s |
| 磁盘 | bench.sh 平均 953.7 MB/s，fio 4K 随机读写各约 6780 IOPS |
| 到苏州 | 上传 379 / 下载 510 Mbps |
| 流媒体 | Netflix、Disney+、Prime Video 美区解锁，TVBAnywhere+ 可用 |
| AI 服务 | ChatGPT、Claude 可用，**Gemini 不可用** |
| IP 属性 | 原生 IP，注册地和使用地均为美国；IP2Location 3、ipapi 0.05%、AbuseIPDB 0，五个数据库都标为机房 IP |

两点值得单独说。这台的 IP 是原生 IP，但五个数据库全部标为机房类型，做 TikTok 这类需要住宅 IP 的用途，得走 ISP 系列。Gemini 在这台上不可用，需要 Gemini 的人开通后自己再测一次，或者单独配一台。

除了这个系列，Elite、Signature、亚太精品、LITE 都没有公开的完整实测样本。它们的线路参数只能从官方档位排序和产品页推断，不要拿 CN2 GIA 的成绩套到别的系列上。

## 按场景选：五个判断规则

**一个人搭梯子、看 YouTube、偶尔下载。** 洛杉矶 CN2 GIA 512MB，$66/年，折合每月 $5.50。这台有人连续跑了 120 天、三网回程全 CN2、丢包 0.5%，是目前证据最充分的一档。500GB 流量一个人够用。

**要建站、跑宝塔面板或数据库。** 从 1GB 起步，512MB 装面板加 MySQL 会非常紧。CN2 GIA 1GB 是 $12/月，2GB 是 $24/月，后者流量翻倍到 2TB。预算卡得紧、访客主要在国内的，可以先看 Elite 1GB（$5.50/月），但它的回程没有实测数据，开通后自己验一遍。

**只要一台便宜的落地机、跑脚本、做中转。** 香港 Lite 512MB $12/年，或者美国标准 512MB $12/年。这两档的定位是“能用就行”，不要指望国内访问速度。第三方测评的原话值得抄下来：LITE 的月价和 Elite 很接近，但线路完全不同，访客在国内的网站别把 LITE 当回国线路买。

**做社媒、需要香港或日本本地 IP。** 香港 ISP 512MB $5.50/月，日本 ISP 512MB $25/季。开通第一件事是用 IP 质量检测脚本查 IP 类型和风险分，确认无误再登录正式账号。

**日本、东南亚方向业务。** 东京 DC3 $22/年，1GB 内存年付二十多美元；新加坡 Premium 2核2GB $15/月，1Gbps 端口。这两档适合面向日本、东南亚用户的站点，回国不是它们的强项。

**不适合谁。** 需要托管型技术支持的人（官方明示 unmanaged）、需要 SLA 和赔付条款的人（官方不承诺可用率）、需要 8 核 16G 以上大内存的人（$242/月这档已经进入大厂高配区间，没有价格优势）、需要美国住宅 IP 的人（洛杉矶系列是机房 IP，住宅 IP 要找 ISP 系列的其他地区）。

## 下单前最后确认三件事

第一，确认你要的档位还有货，以及结算页的最终价格。官方写明价格随库存调整、只对新订单有效，第三方整理的优惠码时效性很差，正确做法是在结算页的 Promo Code 框里逐个试，页面提示有效再用。官网的 Special Offers 页和结算页常年有循环折扣活动，循环折扣的特点是续费同享，不是首单优惠，这一点比一次性折扣实在。

第二，确认支付方式。支付宝、银联（云闪付）、USDT 是官方 FAQ 明列的，第三方记录里还有 PayPal 和信用卡。如果你有可能在 7 天内退款，别用 USDT。

第三，确认线路。买之前打开对应机房的 Looking Glass 自己 ping 和 mtr，开通后用 NextTrace 或 backtrace 复查回程，每隔一段时间再看一次。上游会变，别人三个月前的测试结果不代表你今天拿到的机器。

👉 [按上面的档位去 ByteVirt 选一台](https://bytevirt.com/aff.php?aff=2324)
