# CMOS、Bayer 与 RGB 通道

## 学完这一节，你应该能够

1. 说明 CMOS 图像传感器将光子转化为数字像素值（DN）的基本物理流程。
2. 理解 Bayer 彩色滤光片阵列（RGGB）的结构及去马赛克（Demosaicing）的必要性。
3. 解释彩色滤光片光谱响应重叠导致的**通道串扰（Color Crosstalk）**及其在 RGB 光度立体中的影响。
4. 区分全局快门（Global Shutter）与卷帘快门（Rolling Shutter）在动态接触感知中的差异。
5. 知道 8-bit PNG/JPEG 与 10/12-bit RAW 数据在定量光学分析中的区别。

## 1. 从光子到像素值：CMOS 成像链路

CMOS 图像传感器本身本质上是一个**只数光子数量、不分辨颜色**的“光电计数器阵列”。每个像素（像元）的核心是一个光电二极管：

```mermaid
flowchart LR
    P["入射光子"] --> CFA["微透镜 + Bayer 滤光片<br/>(选通 R / G / B 波段)"]
    CFA --> PD["光电二极管<br/>(光电效应 -> 电子 e-)"]
    PD --> AMP["电荷转电压 + 模拟增益"]
    AMP --> ADC["模数转换器 ADC<br/>(8 / 10 / 12-bit RAW)"]
    ADC --> ISP["ISP 管线<br/>(去马赛克、白平衡、CCM、Gamma)"]
    ISP --> RGB["输出 RGB 图像"]
```

核心物理指标：
- **量子效率（QE, Quantum Efficiency）**：入射光子转化为光电子的比例，通常随波长 $\lambda$ 变化（硅基 CMOS 在可见光波段典型峰值在 $50\%\sim 80\%$）。
- **满阱容量（Full Well Capacity, FWC）**：单个像素在饱和溢出前最多能容纳的电子数（如 $5{,}000\sim 30{,}000\,e^-$）。FWC 越大，单个像素能记录的亮度动态范围越大，抗过曝能力越强。

## 2. Bayer 阵列与去马赛克（Demosaicing）

因为单个硅光电二极管分不清红、绿、蓝光，彩色 CMOS 会在每个像素上方覆盖一层**彩色滤光片阵列（CFA）**，最常见的是 **Bayer 阵列（如 RGGB）**：

```text
R  G  R  G
G  B  G  B
R  G  R  G
G  B  G  B
```

- 每 $2\times 2$ 个像素里，有 **2 个绿色（G）、1 个红色（R）、1 个蓝色（B）**（模拟人眼对绿光亮度最敏感的特性）。
- **去马赛克（Demosaicing）**：每个像素其实只实测了 1 个颜色通道的值，另外 2 个颜色通道的值是通过周围邻域像素**插值估算**出来的。

> **对高精度视觉的影响**：因为 R 和 B 通道的原始空间采样率只有总像素的 $1/4$，在高频细节或剧烈颜色边界处，去马赛克容易产生**伪色（False Color）**或轻微的边缘模糊。

## 3. 光谱响应重叠与通道串扰（Color Crosstalk）

理想情况下，我们希望红光 LED 只点亮 R 通道、绿光 LED 只点亮 G 通道、蓝光 LED 只点亮 B 通道。但在真实世界里：
1. **LED 发射光谱有一定宽度**（典型半高宽 FWHM 为 $20\sim 35\,\text{nm}$）；
2. **CMOS 的 R/G/B 滤光片透射曲线存在明显重叠**（尤其是 G 滤光片常会透入部分红光和蓝光）。

结果是：即使**只打开绿色 LED**，R 和 B 通道的像素值往往也不为零——这就是**颜色通道串扰（Color Crosstalk）**。

在数学上，测量到的三通道强度 $I_{\text{meas}}$ 与理想独立三色光强 $I_{\text{true}}$ 之间存在一个 $3\times 3$ 串扰矩阵（Color Mixing Matrix）$M_c$：

$$
\begin{bmatrix} R_{\text{meas}} \\ G_{\text{meas}} \\ B_{\text{meas}} \end{bmatrix}
= M_c
\begin{bmatrix} R_{\text{true}} \\ G_{\text{true}} \\ B_{\text{true}} \end{bmatrix}.
$$

在视触觉传感器实测中，只要分别**单独点亮 R、G、B 三个 LED 各拍一张图**，就能测出 $M_c$ 的三列，进而解耦通道串扰（或在 ISP 中注意关闭不可控的自动色彩校正矩阵 CCM）。

## 4. 卷帘快门 vs. 全局快门

| 快门类型 | 曝光方式 | 优点 | 缺点 | 适用场景 |
| --- | --- | --- | --- | --- |
| **卷帘快门（Rolling Shutter）** | 逐行依次曝光读出 | 成本低、尺寸小、噪声低 | 高速运动或 **PWM 调光 LED** 下易出现斜歪/水平条纹 | 静态或中低速接触，配合**恒流驱动 LED** |
| **全局快门（Global Shutter）** | 所有像素同一瞬间同步曝光 | 无果冻效应、无扫描畸变 | 成本与体积略大 | 高速滑移检测、高频振动接触 |

> **工程踩坑提醒**：如果视触觉传感器用卷帘快门相机，而内部 RGB LED 用了低频 PWM 调光，拍出来的图像上会出现明显的**明暗滚动条纹**！解决办法是改用**恒流模拟调光**或将 PWM 频率提高到远高于帧率与行曝光频率（如 $> 20\,\text{kHz}$）。

## 5. 代码示例：从单通道 Bayer 模拟去马赛克与通道串扰

下面的小脚本用 NumPy 演示 Bayer 采样如何丢失空间分辨率，以及通道串扰如何让单色光“泄漏”到其他通道。

```python
import numpy as np

# 1. 演示颜色通道串扰：假设真实只有纯绿光 [0, 1.0, 0]
M_crosstalk = np.array([
    [0.92, 0.08, 0.01],  # R 通道实际响应
    [0.06, 0.85, 0.09],  # G 通道实际响应
    [0.01, 0.07, 0.90],  # B 通道实际响应
])

pure_green = np.array([0.0, 1.0, 0.0])
measured_rgb = M_crosstalk @ pure_green
print("纯绿光下的实测 RGB:", np.round(measured_rgb, 3))

# 通过求逆解耦串扰
recovered_rgb = np.linalg.inv(M_crosstalk) @ measured_rgb
print("矩阵解耦后的 RGB:  ", np.round(recovered_rgb, 3))
```

预期输出：纯绿光在实测中变成 `[0.08, 0.85, 0.07]`（R 和 B 通道被串扰污染），经标定矩阵求逆后可准确还原为 `[0.0, 1.0, 0.0]`。

## 6. 这和视触觉传感器有什么关系？

1. **三色 RGB 照明的独立性**：GelSight、RoTip 及锥形三色 LED 视触觉传感器的核心原理是用 R、G、B 三个方向的彩色光编码表面法线。通道串扰越大，三个方向的色彩区分度越低，反演法线的条件数就越差。选 LED 波长时，应尽量与 CMOS 滤光片峰值匹配（例如红 $625\sim 635\,\text{nm}$、绿 $520\sim 530\,\text{nm}$、蓝 $455\sim 465\,\text{nm}$），并远离红外截止滤光片（IR-Cut）的滚降区。
2. **IR-Cut 滤光片**：很多微型摄像头自带 650 nm 红外截止滤光片；如果误用了波长过长的深红 LED（如 660 nm），会被 IR-Cut 大幅衰减，导致 R 通道极暗。
3. **优先用无损或高比特格式**：做定量 RGB 差值分析（如 $I_{\text{contact}} - I_{\text{bg}}$）时，尽量关闭 JPEG 有损压缩（压缩伪影会破坏微弱接触梯度），条件允许时采集 10/12-bit RAW 或无损 PNG。

## 7. 自测

1. 在标准的 RGGB Bayer 阵列中，绿色像素占总像素数的比例是多少？为什么这样设计？
2. 为什么只点亮绿色 LED 时，CMOS 拍出的图像中 R 和 B 通道往往也有非零数值？
3. 卷帘快门相机搭配低频 PWM 调光的 LED，画面上通常会出现什么异常现象？
4. 为什么在视触觉传感器实验中，通常建议用 PNG 或 RAW 保存标定图，而不是低质量 JPEG？

<details>
<summary>点击查看参考答案</summary>

1. 占 **50%**（每 4 个像素中有 2 个 G）。因为人眼视网膜对绿光波段的亮度分辨率最敏感。
2. 一是 LED 发射光谱有一定带宽，二是 CMOS 的 R、G、B 彩色滤光片光谱透射曲线存在重叠，产生了颜色通道串扰。
3. 会出现明显的水平明暗条纹（闪烁 banding），因为不同像素行在不同时刻曝光，正好撞上 LED 的亮/灭周期。
4. JPEG 的 4:2:0 色度下采样和块状压缩会直接模糊和扭曲 R/G/B 通道的微小颜色梯度，降低接触响应与法线重建精度。

</details>

## 参考资料

- [MIT, Foundations of Computer Vision: Digital Cameras and Sensors](https://visionbook.mit.edu/imaging.html) —— CMOS 与 Bayer 阵列原理。
- [OpenCV: Color Conversions (Bayer Demosaicing)](https://docs.opencv.org/4.x/de/d25/imgproc_color_conversions.html) —— Bayer 格式与去马赛克说明。
- EMVA 1288 Standard —— 工业图像传感器量子效率、满阱容量与线性度表征标准。
