# MobileNetV4: Universal Models for the Mobile Ecosystem
## 组会 PPT 逐页细节与台词

**论文信息**

- 团队：Google（Danfeng Qin、Chas Leichner、Manolis Delakis 等 14 人）
- 平台：ECCV 2024（Springer LNCS 15098，pp. 78–96）
- DOI：[10.1007/978-3-031-73661-2_5](https://doi.org/10.1007/978-3-031-73661-2_5)
- arXiv：[2404.10518](https://arxiv.org/abs/2404.10518)

**使用方式**

- 主稿 15 页，附录 2 页。
- 每页有版式建议、上屏内容、台词和备注。
- 讲稿按 20 分钟控制；15 分钟版可以把 V1–V3 压成两页。

---

## Slide 1｜论文信息与汇报重点

**版式：** 标题页。左侧放论文标题，右侧或下方放信息栏，底部一行“汇报重点”。

**上屏内容：**

- MobileNetV4: Universal Models for the Mobile Ecosystem
- Google（Danfeng Qin、Chas Leichner 等 14 人）
- ECCV 2024（LNCS 15098，pp. 78–96）
- DOI：10.1007/978-3-031-73661-2_5
- arXiv：2404.10518
- 汇报重点：UIB、Mobile MQA、Roofline、NAS、蒸馏

**台词：**

标题就按 V4 的论文名来。论文是 Google 团队的，发表在 ECCV 2024，DOI 和 arXiv 都在这一页。汇报先用 V1 到 V3 的演化线铺垫，后面重点看 V4 的 UIB、Mobile MQA、Roofline、NAS 和蒸馏。

---

## Slide 2｜大背景：高效视觉骨干网络

**版式：** 左侧放“约束”，右侧放“研究空间”，底部放范围限定。

**上屏内容：**

- 视觉模型越来越多地部署在边缘、移动、车载、机器人等资源受限平台。
- 这些场景通常需要低时延、较高准确率，同时受算力、内存和功耗约束。
- 高效视觉骨干网络：在目标平台上用更少资源满足任务精度。
- 本次聚焦：模型与计算层的轻量化架构设计。
- 边界条件：输入表示、部署系统。
- 横切维度：训练与数据、任务与评价。
- 范围：严格 vision backbone，不含 neck、head、后处理和解码。

**台词：**

背景其实不复杂。视觉模型现在要落到边缘、移动、车载这些平台上，算力、内存、功耗都有限，但任务又要求低时延和一定精度。高效视觉骨干网络就是在这个约束里做取舍。今天主要讲模型与计算层的轻量化架构，输入和部署作为边界，训练和评价作为横切。范围限定在 backbone，neck、head 和后处理不展开。

---

## Slide 3｜调研路径：为什么从 MobileNet 系列切入

**版式：** 横向时间线，四个节点分别标 V1、V2、V3、V4，节点下方放影响来源关键词。

**上屏内容：**

- 调研线：高效骨干网络 → 轻量化架构设计 → MobileNet V1–V4
- 2017 V1：Sifre、Xception、Inception
- 2018 V2：V1、ResNet、Xception
- 2019 V3：V2、MnasNet、NetAdapt、SENet
- 2024 V4：V2、ConvNeXt、ViT/FFN、MQA、TuNAS
- 参考价值：问题递进完整；能看出设计对象和评价口径的变化；能看到手工设计、NAS、压缩和训练蒸馏的融合。

**台词：**

我在调研高效骨干网络时，沿着轻量化架构这条线读了 MobileNet 系列。V1 是算子，V2 是块，V3 是搜索，V4 是跨硬件和训练协同。四代的问题递进比较完整，能看出一条线怎么从手工设计走到搜索和硬件协同，也能看到评价口径慢慢从乘加量转到延迟、内存和多设备帕累托。下面先过 V1 到 V3，然后到 V4。

---

## Slide 4｜MobileNetV1：把卷积拆开

**版式：** 左侧放标准卷积与深度可分离卷积对比图，右侧放公式、α/ρ 和结果。

**上屏内容：**

- 深度可分离卷积：3×3 depthwise + 1×1 pointwise
- 计算量：标准卷积降到 `1/N + 1/Dk²`，3×3 时约 8–9 倍
- 1×1 占约 95% 乘加量、75% 参数
- 宽度乘子 α：控制通道
- 分辨率乘子 ρ：控制输入分辨率
- 结果：1.0-224，70.6%、569M 乘加量、4.2M 参数
- 影响来源：Sifre 2014、Xception 2016、Inception 系列；相关：Flattened Networks、Factorized Networks、SqueezeNet

**台词：**

V1 最核心的是深度可分离卷积，把一次 3×3 卷积拆成 depthwise 和 pointwise。计算量降到原来的 1/N + 1/Dk²，3×3 大概 8 到 9 倍。这里有个细节，1×1 占了 95% 的乘加和 75% 的参数，所以它把计算放到了 GEMM 友好的 1×1 上。再用 α 和 ρ 控制通道和分辨率，就能按资源调模型。1.0-224 是 70.6%、569M、4.2M。

影响上，V1 直接用了 Sifre 的 depthwise separable，Xception 和 Inception 这条线也有影响；同期还能看到 Flattened Networks、Factorized Networks 和 SqueezeNet。

---

## Slide 5｜MobileNetV2：线性瓶颈与倒残差

**版式：** 左侧放经典残差块与倒残差块对比图，右侧放 ReLU6、线性投影和结果。

**上屏内容：**

- 问题：低维瓶颈经过 ReLU 容易损失信息
- 做法：低维投影层不加非线性；扩张层内部仍用 ReLU6
- 倒残差：1×1 扩张（t=6）→ 3×3 depthwise → 1×1 线性投影
- 短接连在窄瓶颈之间
- 结果：72.0%、300M 乘加量、3.4M 参数；Pixel 1 上 75ms
- 附带收益：峰值内存更低
- 影响来源：V1 的 DW+PW、ResNet 的残差、Xception 的深度可分离卷积；同期：ShuffleNet、NASNet、Deep Pyramidal Residual Networks

**台词：**

V2 还是 DW+PW，改的是块里的信息流。低维瓶颈过 ReLU 容易丢信息，所以投影层不放非线性；扩张层里还是 ReLU6。结构就是 1×1 扩张、3×3 depthwise、1×1 线性投影，短接连在瓶颈之间。主模型 72.0%、300M、3.4M，Pixel 1 上 75ms。影响主要来自 V1、ResNet 和 Xception，同期可以提 ShuffleNet、NASNet。

---

## Slide 6｜MobileNetV3：搜索、激活与真实延迟

**版式：** 左侧放 V3 的 bneck 和尾部结构，右侧放搜索流程和两档模型结果。

**上屏内容：**

- 平台感知 NAS 找块级结构，NetAdapt 调逐层通道
- V3-Large 复用 MnasNet-A1 作为种子；V3-Small 从零搜索
- 延迟权重从 -0.07 调到 -0.15
- 手工改造：SE、h-swish、h-sigmoid、移动端尾部结构、stem 32→16
- h-swish 只用在网络后半段
- V3-Large：75.2%、219M、5.4M、Pixel 1 上 51ms
- V3-Small：67.4%、66M、2.9M、15.8ms
- 影响来源：V2、MnasNet、NetAdapt、SENet、Swish/SiLU

**台词：**

V3 把搜索放进来了。块级结构用平台感知 NAS，逐层通道用 NetAdapt。V3-Large 用 MnasNet-A1 当种子；V3-Small 从零搜，延迟权重也调了。手工部分有 SE、h-swish、h-sigmoid、尾部结构，stem 从 32 个滤波器减到 16 个。h-swish 只在后半段用。V3-Large 75.2%、219M、5.4M、51ms；Small 67.4%、66M、2.9M、15.8ms。影响来源是 V2、MnasNet、NetAdapt、SENet 和 Swish/SiLU。

---

## Slide 7｜V1–V3 的转折：为什么还需要 V4

**版式：** 三行表格：V1、V2、V3 的“解决了什么”和“留下了什么”。

**上屏内容：**

- V1：算子级优化，解决卷积计算贵
- V2：块级信息流优化，解决低维表示和内存
- V3：网络级搜索、硬件特定优化，解决真实设备延迟
- V3 主要面向手机 CPU；SE、h-swish 在 DSP、GPU、加速器上未必友好
- 下一个问题：能否让同一组模型在差异很大的硬件上都接近帕累托前沿？

**台词：**

V1 到 V3 先到这里。V1 是算子级，V2 是块级，V3 是网络搜索和硬件特定优化。V3 主要面向手机 CPU，SE、h-swish 在 DSP、GPU 或者加速器上不一定友好。所以下面看 V4：能不能让一组模型在多类硬件上都接近帕累托前沿。

---

## Slide 8｜V4 总览：Universal Models for the Mobile Ecosystem

**版式：** 四个关键词卡片，下方放多设备结果或论文图 1；右侧补一行影响来源。

**上屏内容：**

- 目标：一组模型在多种设备上尽量靠近帕累托前沿
- 四个关键词：UIB、Mobile MQA、NAS、蒸馏
- 分析工具：Roofline / ridge point
- 覆盖：CPU、DSP、GPU、Apple Neural Engine、EdgeTPU
- 影响来源：V2 的 IB、ConvNeXt、ViT/FFN、MQA、PVT/SRA、TuNAS、Patient Teacher
- 相关对照：EfficientNet、MnasNet、NetAdapt、Roofline

**台词：**

V4 的标题是 Universal Models for the Mobile Ecosystem。它想让一组模型在多种设备上都尽量靠近帕累托前沿。四个关键词：UIB、Mobile MQA、NAS、蒸馏；另外还有 Roofline。影响来源上，块结构来自 V2 的 IB、ConvNeXt、ViT/FFN；注意力来自 MQA 和 PVT/SRA；搜索来自 TuNAS；蒸馏来自 Patient Teacher。

---

## Slide 9｜Roofline：为什么低 MACs 不等于低延迟

**版式：** 放 V4 论文图 2 或图 3 的 Roofline 图，旁边放脊点公式和两条解释。

**上屏内容：**

- 脊点：`RP = Peak MACs / Peak Memory Bandwidth`
- 低 RP 设备（CPU）：更容易受计算限制
- 高 RP 设备（加速器）：更容易受内存带宽限制
- 只优化 MACs ≈ 假设 RP=0，会忽略数据搬运
- V4：开头大卷积换容量，结尾固定 FC 换精度；两种成本不会在同一硬件上同时拖累

**台词：**

Roofline 这页主要讲为什么低 MACs 不一定低延迟。脊点是峰值 MACs 除以峰值内存带宽。低脊点的 CPU 更容易受计算限制，高脊点的加速器更容易受内存带宽限制。V4 把大卷积放开头、FC 放结尾，让两类硬件各自承担一部分成本，不会同时被两头拖累。

---

## Slide 10｜UIB：把多个块家族放进一个搜索空间

**版式：** 左侧放 UIB 四种实例的图，右侧放四种组合表和 UIB vs IB 结果。

**上屏内容：**

| 扩张前 DW | 扩张后 DW | 对应结构 |
|---|---|---|
| 否 | 是 | 标准倒残差块（IB） |
| 是 | 否 | ConvNeXt 式结构 |
| 是 | 是 | ExtraDW |
| 否 | 否 | 前馈网络（FFN） |

- UIB 覆盖 V2 的 IB、ConvNeXt 的空间混合、ViT 的 FFN、ExtraDW
- 搜索空间共享扩张和投影参数，实例间共享超过 95% 参数
- FusedIB：k×k 卷积接 1×1 卷积
- 论文表 1：相近 MACs 和延迟下，UIB 83.3%，标准 IB 82.3%

**台词：**

UIB 在 V2 的倒残差块上加了两个可选的深度卷积。扩张前可以有一个，扩张后、投影前那个也可以去掉。四种组合对应 IB、ConvNeXt 式结构、ExtraDW 和 FFN。这样 UIB 把之前几种块放进同一个搜索空间。参数也共享，实例之间共享超过 95%。论文表 1 里，UIB 在相近 MACs 和延迟下 83.3%，标准 IB 82.3%。

---

## Slide 11｜Mobile MQA：为移动端重写注意力

**版式：** 左侧放 MQA 的 Q/K/V 结构图，右侧放共享 K/V、空间降采样和加速结果。

**上屏内容：**

- 注意力放在后期低分辨率、高维度阶段
- MQA 共享所有头的 key 和 value，只保留多个 query 头
- K/V 空间降采样：步长 2 的 3×3 深度卷积代替平均池化
- 相比 MHSA：EdgeTPU 和三星 S23 GPU 上提速超过 39%
- 精度变化约 -0.03%
- 原因：后期 token 少、特征维度高、batch 常为 1，共享 K/V 降低内存带宽需求

**台词：**

Mobile MQA 放在后期低分辨率、高维度阶段。它共享所有头的 key 和 value，只留多个 query 头；K/V 用步长 2 的 3×3 深度卷积做空间降采样。论文里相对 MHSA，注意力块在 EdgeTPU 和三星 S23 GPU 上提速超过 39%，精度变化大约 -0.03%。后期 token 少、维度高、batch 常为 1，共享 K/V 对内存带宽更友好。

---

## Slide 12｜NAS 与蒸馏：V4 的搜索与训练

**版式：** 上半部分画 NAS 两阶段流程，下半部分画蒸馏数据混合和结果。

**上屏内容：**

- NAS 两阶段：
  - 固定扩张因子 4 和 3×3 DW，搜索滤波器大小
  - 搜索两个 DW 是否存在，核大小 3×3 或 5×5
- NAS 训练使用 JFT 上的离线蒸馏数据，训练到 750 epoch
- 蒸馏：动态混合数据 + 类别均衡 JFT 子集 + 长训练
- MNv4-Conv-L 学生：2000 epoch，85.9%
- 对比 EfficientNet-L2：参数少 15 倍、MACs 少 48 倍、精度低 1.6 个点

**台词：**

V4 的改动不只在结构上。NAS 分两阶段：先固定扩张因子 4 和 3×3 DW，搜滤波器大小；再搜两个 DW 是否存在、核大小 3×3 还是 5×5。NAS 训练用了 JFT 上的离线蒸馏数据，训练到 750 epoch。蒸馏这边动态混数据，加类别均衡的 JFT 子集，做长训练。2000 epoch 的 Conv-L 学生到 85.9%，比 EfficientNet-L2 少 15 倍参数、48 倍 MACs，精度低 1.6 个点。

---

## Slide 13｜V4 结果与边界

**版式：** 左侧放结果表，右侧放“边界”列表，底部标注“83.4 vs 87.0”。

**上屏内容：**

| 模型 | Top-1 | MACs | 参数 | 延迟 |
|---|---:|---:|---:|---|
| MNv4-Conv-S | 73.8% | 0.2G | 3.8M | 2.4ms，Pixel 6 CPU |
| MNv4-Hybrid-L | 83.4% | 7.2G | 35.9M | 3.8ms，Pixel 8 EdgeTPU |
| MNv4-Hybrid-L（蒸馏/JFT） | 87.0% | 7.2G | 35.9M | 3.8ms，Pixel 8 EdgeTPU |

边界：

- 83.4%：仅 ImageNet-1k；87.0%：增强蒸馏 + JFT 预训练
- V4 重训 V1–V3：74.0%、73.4%、75.5%
- “universal”：mostly Pareto optimal，不保证每个设备、每个精度点都第一
- 混合模型不兼容 DSP；Conv 模型在 DSP 上仍是主力
- Roofline 未计入软件调度和算子实现

**台词：**

结果看三组：Conv-S 73.8%、0.2G、2.4ms；Hybrid-L 83.4%、7.2G、3.8ms；加蒸馏/JFT 后 Hybrid-L 到 87.0%。这两个数要分清，83.4% 是只用 ImageNet-1k，87.0% 来自蒸馏和 JFT。还有几个边界：V4 重训了 V1–V3，数字和原论文不能直接横比；universal 是 mostly Pareto，不是每个设备都第一；混合模型不兼容 DSP；Roofline 没有算软件调度和算子实现。

---

## Slide 14｜一个回摆：V4 为什么回到简单组件

**版式：** 两列对比：V3 的组件 vs V4 的组件；底部放 DSP/加速器的支持情况。

**上屏内容：**

- V3：SE、h-swish、h-sigmoid 等更复杂的组件
- V4：ReLU、BatchNorm、深度卷积、逐点卷积
- 原因：DSP 对 SE、GELU、LayerNorm 的支持不好；SE 在加速器上也可能变慢
- 复杂模块不一定更高效；部署目标变化时，简单组件可能重新占优

**台词：**

这页可以多聊两句。V3 加了 SE、h-swish、h-sigmoid，V4 反而回到 ReLU、BatchNorm、深度卷积和逐点卷积。原因是 DSP 对 SE、GELU、LayerNorm 的支持不好，SE 在加速器上也可能变慢。所以复杂模块不一定更高效，部署目标一变，简单组件可能重新占优。

---

## Slide 15｜总结与讨论

**版式：** 三条总结纵向排列，右侧或底部放讨论问题。

**上屏内容：**

三条总结：

1. 设计对象在移动：算子 → 块 → 网络搜索 → 跨硬件协同
2. 评价口径在移动：乘加量 → 内存/延迟 → 真机延迟/量化 → 多设备帕累托
3. 方法在融合：架构、压缩、训练、部署不再完全分开

讨论：

- V4 的收益有多少来自结构，多少来自搜索和蒸馏？
- 换到我们的硬件，UIB/MQA 还有多少收益？
- “universal” 的边界在哪里？
- 如果只做 backbone，输入表示和部署系统应该作为边界条件，还是单独成章？

**台词：**

最后收一下。设计对象从算子到块、网络搜索、跨硬件协同；评价口径从乘加量到内存/延迟、真机延迟/量化、再到多设备帕累托；方法上架构、压缩、训练、部署越来越难完全分开。V4 的 UIB、MQA、NAS 和蒸馏就是例子。讨论可以围着两个问题：V4 的收益有多少来自结构，多少来自搜索和蒸馏；换到我们的硬件，UIB/MQA 还能剩下多少收益。

---

## 附录 A｜影响来源总表

**版式：** 全页表格，字号可小一些，作为备用页。

| 模型 | 时间 | 直接技术来源 | 同期/相关工作 |
|---|---|---|---|
| MobileNetV1 | 2017 | Sifre 2014、Xception 2016、Inception 系列 | Flattened Networks、Factorized Networks、SqueezeNet |
| MobileNetV2 | 2018 | V1、ResNet、Xception | ShuffleNet、NASNet、Deep Pyramidal Residual Networks |
| MobileNetV3 | 2019 | V2、MnasNet、NetAdapt、SENet、Swish/SiLU | hard sigmoid 近似 |
| MobileNetV4 | 2024 | V2、ConvNeXt、ViT/FFN、MQA、PVT/SRA、TuNAS、Patient Teacher | EfficientNet、MnasNet、NetAdapt、Roofline |

**台词：**

这页留作备用。被问到影响来源，可以按这张表回答：V1 来自 Sifre 和 Xception，V2 来自 V1、ResNet、Xception，V3 来自 V2、MnasNet、NetAdapt、SENet，V4 是 V2、ConvNeXt、ViT、MQA、PVT、TuNAS 和 Patient Teacher 的汇合。

---

## 附录 B｜博客核对与 Q&A

**版式：** 左侧放“博客核对”，右侧放“Q&A”。

**博客核对：**

- V1 论文写的是 ReLU；V2 才明确用 ReLU6。
- V3 stem 32→16：约 2ms、10M 乘加量；博客写 3ms。
- V3 尾部改造：约 7ms、11% 运行时间、30M 乘加量；博客写 10ms、15%。
- V3-Large 复用 MnasNet-A1 作为种子；V3-Small 从零搜索。
- SE 来自 SENet，V3/MnasNet 采用并调整了位置和比例。
- h-swish 只在 V3 网络后半段使用。
- V4 不在博客里，以 ECCV 2024 论文为准。

**Q&A：**

- 为什么 V2 的线性瓶颈只去掉投影层的非线性，扩张层内部还保留 ReLU6？
- 为什么 V2 把短接连在瓶颈，没连在扩张层？
- V3 的 NAS 和 NetAdapt 各自负责什么？为什么 V3-Small 要改延迟权重？
- V4 的 UIB 如何同时覆盖 IB、ConvNeXt、FFN 和 ExtraDW？
- V4 的 MQA 为什么适合移动端？它和 SE 的作用有什么不同？
- V4 的 87% 应该怎样比较？它和 83.4% 的差别来自哪里？
- “universal” 的边界在哪里？为什么混合模型不兼容 DSP？

**台词：**

这页也留作备用。博客里的数字有几处和论文不一致，汇报以论文为准。Q&A 可以提前看，特别是 V2 的线性瓶颈、V3 的 NAS/NetAdapt 分工，以及 V4 的 83.4 和 87.0 这两个数字的区别。
