# DMIT Traceroute 完整指南：怎么测路由、怎么读结果、怎么选机房套餐

DMIT traceroute 这个词被搜索，通常是两种情况：一是买之前想摸清线路走向，二是买了之后发现速度不对劲想排查。

这两件事我都碰到过。先说结论：DMIT 官方提供 Looking Glass 工具，地址是 **lg.dmit.sh**，洛杉矶、香港、东京三个机房全覆盖，可以直接在机房端跑 traceroute、ping、MTR，不需要自己先买机器再测。

本文把整个测试流程从头走一遍，把各机房的测试 IP 和线路实情都说清楚，最后给一个选购建议。

---

## 什么是 Traceroute？测 DMIT 之前先搞清楚这件事

Traceroute（路由追踪）就是让你看清楚数据包从哪出国、经过哪些节点、最后怎么进机房。一条正常的跨太平洋连接会经过 10–15 个节点，你能从这里面看出：

1. **出国用的是哪条线**——CN2 GIA、163 骨干、CMIN2 各有各的节点 IP 特征
2. **有没有绕路**——理想情况是直线出国，绕日本再入香港就是绕远了
3. **高延迟节点在哪**——哪一跳突然跳了几十毫秒，那里就是瓶颈

看 traceroute 结果，回程比去程重要。去程是你的网络决定的，DMIT 控制不了；回程是机房出去的线路，才是你付钱买的东西。

---

## DMIT Looking Glass 工具：官方 Traceroute 怎么用

DMIT 官方的 Looking Glass 地址是 **lg.dmit.sh**，支持从机房端发起 ping、traceroute 和 MTR。

### 进去之后怎么操作

1. 打开 lg.dmit.sh
2. 顶部选节点（洛杉矶 Pro、洛杉矶 EB、香港、东京等几个分区都有）
3. 输入你本地的 IP（或者你想测的目标 IP）
4. 选命令类型：traceroute 看路由路径，MTR 看丢包，ping 看延迟
5. 点 Run，等几秒出结果

MTR 是 ping 和 traceroute 的合体，能持续测每个节点的丢包率，推荐买之前用这个测，数据比单次 traceroute 更准。

### 反向也可以测

Looking Glass 是从机房往外测。如果你想测**从本地到机房**（去程路由），直接在本地命令行跑：

bash
# Windows
tracert 154.17.2.2

# Linux / macOS
traceroute 154.17.2.2


或者用 [itdog.cn](https://www.itdog.cn/traceroute/) 这类在线工具，可以选不同运营商节点出发，覆盖全国。

---

## 各机房测试 IP 汇总

拿到这张表直接用，不用每次去官网找：

| 机房 | 线路系列 | 测试 IP | Looking Glass 节点 |
|------|---------|---------|-------------------|
| 洛杉矶 LAX | Premium（CN2 GIA） | `154.17.2.2` | lg.dmit.sh → LAX Pro |
| 洛杉矶 LAX | Eyeball（CMIN2） | `154.17.226.2` | lg.dmit.sh → LAX EB |
| 香港 HKG | Premium（CN2 GIA） | `103.117.100.2` | lg.dmit.sh → HKG Pro |
| 香港 HKG | Tier 1（国际线路） | `154.3.34.2` | lg.dmit.sh → HKG T1 |
| 东京 TYO | Premium（CN2 GIA） | `169.197.142.2` | lg.dmit.sh → TYO |

**买之前**：用这些 IP 在本地直接 ping，看平均延迟和有没有丢包，5 分钟搞定，比什么测评文章都准。

晚高峰（21:00-23:00）测一次，白天再测一次，两次延迟差超过 50% 就要注意拥塞。

---

## 读懂 DMIT Traceroute 结果：各机房线路实情

### 洛杉矶 Premium（LAX.Pro）——三网 CN2 GIA

电信去程走 163 骨干，在第 6-9 跳会进入 CN2 节点（AS4809 就是 CN2 的标识），然后一路干净地到洛杉矶。回程强制走 CN2 GIA，不绕路，节点数控制在 10 跳左右。

联通去程走 AS9929 或 AS10099，这两个都是联通的精品线路，质量远超普通 169 骨干。移动去程走 CMI（AS58807），国际出口直连，基本不绕路。

三网回程统一 CN2 GIA。这是 Premium 系列贵的地方——去程因地制宜，回程有保障，晚高峰延迟基本稳在 150-170ms 之间。

### 洛杉矶 Eyeball（LAX.EB）——CMIN2 三网回程

线路结构：电信联通去程走 CN2 或 AS9929，移动走 CMIN2，三网回程都是 CMIN2。

CMIN2 是移动专门为了和电信 CN2 GIA 抗衡推出的高端国际线路，DMIT 是早期商用 CMIN2 的服务商之一。实际表现比 T1 强很多，比 Premium 稍低一档。

从北京电信 ping 洛杉矶 EB 测试 IP，平均延迟在 140-180ms，晚高峰丢包通常低于 5%。对于跑博客、搭代理、做跨境业务这些场景，完全够用。

测试命令：

bash
# ping 测延迟
ping 154.17.226.2 -t          # Windows
ping -c 20 154.17.226.2       # Linux/macOS

# traceroute 看路由路径
tracert 154.17.226.2          # Windows
traceroute 154.17.226.2       # Linux/macOS


### 香港 Premium（HKG.Pro）——延迟最低，价格最贵

物理距离就是优势。香港节点国内延迟通常在 10-30ms，比洛杉矶的 140-180ms 少了将近一个数量级。

traceroute 结果很干净——国内出口，几跳直接到香港机房，路径短，节点少。HKG.Pro 三网精品线路：电信 CN2 GIA，联通 AS9929，移动 CMI。晚高峰测下来延迟波动小，丢包率极低。

代价是价格。入门的 TINY 套餐月付 $39.90，流量只有 500GB，换算下来接近 300 元人民币一个月。如果你只是个人用途，这个价格多数情况下没必要。

### 东京 Premium（TYO.Pro）——介于香港和洛杉矶之间

延迟大概在 50-80ms 左右，线路配置和香港 Premium 类似：电信 CN2 GIA，联通 AS9929，移动 CMI。

日本东京比较适合需要日本本地 IP 的场景，比如日区流媒体相关业务，或者分散节点部署的需求。

顺便提一嘴：东京 Eyeball 系列已经下架（目前官网看不到），现在只有 Premium 和 Tier 1 可选，如果之前看过有 TYO.EB 的文章，参考价格可能已经失效了。

### 香港/东京 Tier 1（T1）——注意，这里有个坑

T1 是国际线路，没有专门针对中国大陆的优化。

香港 T1 的 traceroute 结果通常是先出到日本 NTT 骨干，再兜一圈回来进中国，电信联通可能绕路，延迟反而比洛杉矶 Premium 高。实测某些情况下上海电信 ping 香港 T1 要跑到 150ms+，明显不正常。

**如果你买 DMIT 是为了连中国大陆，不要买香港 T1 或东京 T1。** 离得近不代表路由近，这是买 HKG T1 最常见的坑。

---

## DMIT 套餐对比表

以下是现有套餐的主要配置，价格均为官网标价，实际结合优惠码可能有折扣：

| 套餐系列 | 代表套餐 | vCPU | 内存 | 存储 | 月流量 | 回程线路 | 价格 | 购买 |
|--------|--------|------|------|------|--------|---------|------|------|
| LAX Pro（CN2 GIA）| AN5.Pro.TINY | 1核 | 2GB | 20G SSD | 1TB | CN2 GIA | $9.99/月 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832&pid=188) |
| LAX Eyeball（CMIN2）| AN4.EB.WEE | 1核 | 1GB | 20G SSD | 1TB | CMIN2 | $39.9/年 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |
| LAX Tier 1 | AN5.T1.WEE | 1核 | 1GB | 20G SSD | 2TB | 国际线路 | 年付起 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |
| HKG Premium | AS3.Pro.TINY | 1核 | 1GB | 20G SSD | 500GB | CN2 GIA | $39.90/月 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |
| HKG Eyeball | AS3.EB | 1核 | 1GB | 20G SSD | 1TB | CMI | $29.90/月 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |
| HKG Tier 1 | AS3.T1.WEE | 1核 | 1GB | 20G SSD | 1TB | 国际线路 | $36.90/年 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |
| TYO Premium | AS3.Pro | 1核 | 1GB | 20G SSD | 500GB | CN2 GIA | $39.90/月 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |
| TYO Tier 1 | AS3.T1.TINY | 1核 | 1GB | 20G SSD | 1TB | 国际线路 | $36.90/年 |  [选购此方案](https://www.dmit.io/aff.php?aff=13832) |

> 注：LAX AN4 系列已陆续下架，目前最新为 AN5 平台（EPYC 9005 处理器）。香港和东京部分套餐库存紧张，建议实时查看官网。

👉 [查看 DMIT 当前全部套餐与实时库存](https://www.dmit.io/aff.php?aff=13832)

---

## 官方优惠码（目前可用）

DMIT 官方公开的促销码，可在结账时填入：

- **LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF**：洛杉矶 Eyeball 系列，季付及以上享循环 8 折（续费同价）
- **202510_HKG_TYO_PRO_20OFF_RECURRING**：香港/东京 Premium，季付及以上享循环 8 折
- **202510_HKG_TYO_T1_30OFF_RECURRING**：香港/东京 T1（不含 WEE），季付及以上享循环 7 折
- **2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF**：东京 T1 TINY 及以上，季付享循环 7 折
- **2025-TYO-T1-HI-GSL-MONTHLY-10OFF**：东京 T1 TINY 及以上，月付享 9 折

几个使用细节：结账时找 "Apply Promo Code" 输入框，**建议复制粘贴不要手打**，注意大小写。大部分循环折扣码续费价格与首次相同，没有"首年低价陷阱"。

---

## 根据需求选线路

说实话，DMIT 的产品线看起来复杂，但逻辑其实很清楚。

**需要国内连接速度 + 有预算**：选洛杉矶 Premium（CN2 GIA）或香港 Premium。电信用户首选 Pro 系列，延迟和丢包都有保障，晚高峰不拉胯。

**想要国内优化但预算有限**：洛杉矶 Eyeball 是性价比最高的选择。CMIN2 线路比 T1 强，比 Premium 便宜，加上 8 折循环码，年付下来不算贵。

**大流量业务，国际线路能接受**：洛杉矶 T1 系列。AN5 平台 EPYC 9005 处理器，流量超额后不关机，改成限速继续用，跑 CDN 源站、国际建站都合适。

**极低延迟 + 钱不是问题**：香港 Premium。10-30ms 延迟是这一价位段做不到的。

不确定怎么选，先用测试 IP 在晚高峰 ping 一遍，数据摆眼前，比看文章靠谱。

---

## 几个实用细节

**流量超额不断网**：T1 系列流量用完后限速到 50Mbps（香港/东京）或 100Mbps（洛杉矶），继续跑不关机，个人用户基本不会突然断线。

**IP 被墙可以换**：每 15 天可以免费申请更换一次。Pro 和 EB 系列付费换不需要人工审核，T1 系列只能付费换（需要审核）。遇到 IP 被封，至少有个明确的处理方式。

**退款政策**：3 天内退款不超过 30GB 用量，可全额退；30 天内可按比例退款。想先测试再决定的，拿入门套餐跑个几天，不合适就退，这个政策用起来挺灵活。

**支付方式**：支持支付宝、微信、PayPal，国内用户付款没有障碍。

---

## FAQ

**Q：DMIT traceroute 测试入口在哪里？**  
A：官方 Looking Glass 地址是 lg.dmit.sh。进去之后选对应机房节点，输入你本地 IP，选 traceroute 或 MTR 命令跑即可。不需要已经购买 DMIT 的机器，任何人都可以直接用。

**Q：怎么判断路由结果显示的是 CN2 GIA 还是普通线路？**  
A：traceroute 结果里找节点的 AS 号。AS4809 是电信 CN2 的标识，AS9929 / AS10099 是联通精品线路，AS58807 是 CMIN2，AS4134 是普通电信 163 骨干。出现 AS4809 就是走了 CN2，没出现就没有。

**Q：洛杉矶 Eyeball 和 Premium 用 traceroute 测出来区别在哪？**  
A：回程节点不同。Premium 回程走 CN2 GIA（AS4809），Eyeball 回程走 CMIN2（AS58807）。去程两者可能差异不大（都有优化），关键看回程路径——这是你买到的东西。

**Q：香港 T1 和香港 Premium traceroute 结果差多少？**  
A：差别挺大。Premium 回程直走 CN2 GIA 进国内，节点干净延迟低；T1 是国际线路，电信联通回程可能绕日本 NTT，多走几个节点，延迟反而比洛杉矶 Premium 高。买之前用测试 IP 自己验证一下。

**Q：用什么工具配合 DMIT Looking Glass 做完整测试？**  
A：ITDog（itdog.cn）可以从全国多个运营商节点发起 traceroute，覆盖电信/联通/移动三网，配合 lg.dmit.sh 一个测去程一个测回程，基本把线路情况摸清楚了。

---

买 DMIT 之前把测试工作做扎实，traceroute 的结果摆在那里，自己的网络和线路匹不匹配一目了然，事后不会后悔。

👉 [前往 DMIT 查看全部套餐，对比线路选最适合的方案](https://www.dmit.io/aff.php?aff=13832)
