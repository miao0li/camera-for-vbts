# 噪声与信噪比

## 学完这一节，你应该能够

1. 列出 CMOS 图像传感器中主要的四类噪声来源：散粒噪声、暗电流噪声、读出噪声和量化噪声。
2. 写出单像素噪声方差合成公式及信噪比（SNR）的定义（线性比值与分贝 dB）。
3. 区分**真实相机硬件噪声**与**蒙特卡洛路径追踪仿真噪声**的异同。
4. 理解视触觉传感器中“接触响应信噪比（Contact SNR）”为什么比单纯的“画面亮度”更重要。
5. 用 Python 模拟不同曝光亮度下的泊松-高斯噪声，并定量计算 SNR。

## 1. 为什么在完全静止的画面里，像素值也在跳动？

即使相机固定、LED 亮度恒定、硅胶没有任何接触，连续拍两张图相减，结果也不会是全零，而是布满细微的随机起伏——这就是**图像噪声**。

在 CMOS 传感器的电子计数模型里，主要噪声来自四个环节：

| 噪声类型 | 物理来源 | 统计分布 | 随亮度/曝光的变化规律 |
| --- | --- | --- | --- |
| **散粒噪声（Shot Noise）** | 光子到达传感器的量子随机性 | 泊松分布，$\sigma_{\text{shot}}^2 = S$ | 信号电子数 $S$ 越大，绝对噪声越大，但相对噪声 $\frac{\sqrt{S}}{S} = \frac{1}{\sqrt{S}}$ 越小 |
| **暗电流噪声（Dark Current）** | 即使无光，热运动也会在硅中激发电子 | 泊松分布，$\sigma_{\text{dark}}^2 = D \cdot t_{\text{exp}}$ | 随**曝光时间**和**传感器温度**升高而增大 |
| **读出噪声（Read Noise）** | 放大器与读出电路的热噪声、复位噪声 | 近似高斯分布，$\sigma_{\text{read}}^2$ | 与光照和曝光时间基本无关，是极暗画面下的主要瓶颈 |
| **量化噪声（Quantization）** | ADC 将连续电压离散为整数 bit 时的舍入误差 | 均匀分布，$\sigma_q^2 = \frac{1}{12}\,\text{DN}^2$ | 比特深度越高（10/12-bit 优于 8-bit），量化噪声越小 |

*(注：此外还有像素间增益不一致引起的固定模式噪声 FPN，在视触觉传感器中通常可以通过“减去无接触参考背景图 $I_{\text{bg}}$”大幅抵消。)*

## 2. 合成噪声与信噪比（SNR）

由于上述随机噪声源相互独立，它们的**方差直接相加**（以电子数 $e^-$ 为单位）：

$$
\sigma_{\text{total}} = \sqrt{S + D \cdot t_{\text{exp}} + \sigma_{\text{read}}^2},
$$

其中 $S$ 是像素收集到的信号电子数。于是单像素的**信噪比（Signal-to-Noise Ratio, SNR）**定义为信号均值与噪声标准差之比：

$$
\text{SNR} = \frac{S}{\sigma_{\text{total}}} = \frac{S}{\sqrt{S + D \cdot t_{\text{exp}} + \sigma_{\text{read}}^2}}.
$$

工程上常以分贝（dB）表示：

$$
\text{SNR}_{\text{dB}} = 20 \log_{10}(\text{SNR}).
$$

### 两个极端状态（非常实用）

1. **读出噪声主导区（画面很暗）**：$S$ 很小，$\sigma_{\text{total}} \approx \sigma_{\text{read}}$，此时 $\text{SNR} \propto S$。画面太暗时信噪比急剧恶化。
2. **散粒噪声主导区（光线充足）**：$S \gg \sigma_{\text{read}}^2 + D t_{\text{exp}}$，此时 $\text{SNR} \approx \sqrt{S}$。**即使传感器电路完美无噪，量子物理本身也决定了你必须收集足够多的光子才能获得高 SNR！**

### 多帧平均能提多少信噪比？

对同一静态场景连续拍摄 $N$ 帧求平均，信号均值不变，随机噪声标准差缩小为原来的 $1/\sqrt{N}$，因此：

$$
\text{SNR}_{N\text{帧}} = \sqrt{N} \cdot \text{SNR}_{1\text{帧}}.
$$

例如在采集视触觉传感器的**无接触参考背景图 $I_{\text{bg}}$** 时，连续拍 16 帧取平均，就能把背景图的随机噪声压低到原来的 $1/4$！

## 3. 视触觉传感器的核心指标：接触差分信噪比

在视触觉传感中，我们真正关心的往往不是“空载背景有多亮”，而是**接触引起的 RGB 变化 $\Delta I = I_{\text{contact}} - I_{\text{bg}}$ 能否清晰地从噪声里跳出来**！

定义局部接触区域的差分信噪比：

$$
\text{SNR}_{\text{contact}} = \frac{\|\Delta I_{\text{contact}}\|}{\sigma_{\text{noise}}}.
$$

举个直观的反例：如果把 LED 开得非常亮，或者把硅胶外涂层的环境漫反射拉得极高，整张空载图白茫茫一片（亮度很高），但按压前后 RGB 变化 $\Delta I$ 很小甚至局部饱和截断，那么 $\text{SNR}_{\text{contact}}$ 反而极低——传感器会变成“亮瞎眼但摸不出东西”。

## 4. Python 代码：模拟泊松-高斯噪声并绘制 SNR 变化

```python
import numpy as np


def simulate_sensor_snr(signal_electrons, dark_rate=5.0, t_exp=0.03, read_noise=3.0, n_samples=10000):
    """用蒙特卡洛模拟单个像素的泊松散粒噪声 + 暗电流 + 高斯读出噪声。"""
    rng = np.random.default_rng(42)
    dark_e = dark_rate * t_exp
    # 泊松采样（光电子 + 暗电流电子）+ 高斯读出噪声
    electrons = rng.poisson(signal_electrons + dark_e, size=n_samples) + rng.normal(
        0.0, read_noise, size=n_samples
    )
    # 扣除暗电流期望后的净信号均值与实测标准差
    mean_sig = np.mean(electrons) - dark_e
    std_noise = np.std(electrons)
    snr = mean_sig / std_noise
    snr_db = 20.0 * np.log10(snr)
    return snr, snr_db


for s in [10, 100, 1000, 10000]:
    snr, db = simulate_sensor_snr(signal_electrons=s)
    print(f"信号 S={s:5d} e- | SNR = {snr:6.2f} ({db:5.1f} dB) | 理论散粒极限 sqrt(S) = {np.sqrt(s):6.2f}")
```

运行结果会清楚地显示：当 $S=10\,e^-$ 时，读出噪声拖垮了 SNR；当 $S=10000\,e^-$ 时，SNR 逼近理论散粒噪声极限 $\sqrt{10000}=100$（40 dB）。

## 5. 这和视触觉传感器（及仿真）有什么关系？

1. **参考背景图必须多帧平均**：采集 $I_{\text{bg}}$ 时，取 16～30 帧平均可以有效消除参考图本身携带的噪声，避免后续每帧做差 $I - I_{\text{bg}}$ 时把噪声方差放大 $\sqrt{2}$ 倍。
2. **区分“仿真蒙特卡洛噪声”与“真实设计差异”**：在 Mitsuba 等路径追踪渲染器中，每像素采样数（SPP）不足也会产生颗粒状的蒙特卡洛随机噪声（方差同样按 $1/\text{SPP}$ 下降）。比较两个传感器设计方案的光学差异时，必须先确认 **方案间的 RGB 差异明显大于仿真自身的采样噪声标准差**，否则看到的只是随机噪点而非真实的光学规律。
3. **发热与暗电流漂移**：微型摄像头与高功率 RGB LED 塞在封闭的视触觉外壳里，连续工作十几分钟后温度上升，可能引起暗电流增加和 LED 光效轻微衰减，长时间实验时要注意散热或定期更新参考背景。

## 6. 自测

1. 为什么在光线充足的情况下，把读出噪声降到零也无法彻底消除图像噪声？
2. 连续拍摄 25 帧静态图像并求平均，单像素随机噪声的标准差会变为单帧的几分之几？
3. 为什么做接触检测时，用单帧接触图减去**单帧**背景图，噪声标准差会比单帧图像本身大 $\sqrt{2}$ 倍？怎么缓解？
4. 在视触觉传感器设计评估中，为什么“空载图像越亮”不等于“接触传感效果越好”？

<details>
<summary>点击查看参考答案</summary>

1. 因为光子到达本身服从泊松分布，存在物理上不可消除的**散粒噪声**（标准差 $\sqrt{S}$）。
2. $1/\sqrt{25} = 1/5$。
3. 两个独立同分布噪声相减，方差相加：$\sigma_{\text{diff}} = \sqrt{\sigma^2 + \sigma^2} = \sqrt{2}\sigma$。可以通过对参考背景图采集多帧求平均（降低背景图噪声）来缓解。
4. 传感效果取决于接触引起的有效颜色变化与噪声之比（$\text{SNR}_{\text{contact}}$）以及法线可区分性；过亮可能导致局部像素饱和截断（信息丢失）或降低相对对比度。

</details>

## 参考资料

- [EMVA 1288 Standard for Characterization of Image Sensors and Cameras](https://www.emva.org/standards-technology/emva-1288/) —— 工业相机噪声与 SNR 标准模型。
- Hasinoff, S. W. (2014), *Photon, Poisson Noise*, Computer Vision: A Reference Guide.
