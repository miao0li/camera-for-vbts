# 焦距、视场角与工作距离

## 学完这一节，你应该能够

1. 准确区分光学物理焦距 $f$、传感器靶面尺寸 $W_s \times H_s$ 与视场角（FOV）。
2. 推导并计算水平、垂直与对角线视场角（HFOV / VFOV / DFOV）。
3. 根据工作距离（WD）与目标视野尺寸反推所需镜头焦距。
4. 理解“近距离微距成像时有效焦距变化”以及“硅胶介质折射缩窄视场角”的物理机制。
5. 用 Python 编写镜头选型快速估算脚本。

## 1. 三个核心几何量：焦距、靶面与视场角

工业镜头和微型模组的规格书上，最常见的参数就是**焦距（Focal Length, $f$）**、**传感器靶面尺寸（Sensor Size）**和**视场角（Field of View, FOV）**。

在理想针孔模型中，光心到传感器的距离为 $f$，传感器感光区域的宽度为 $W_s$、高度为 $H_s$、对角线为 $D_s = \sqrt{W_s^2 + H_s^2}$，则对应的**视场角**由直角三角形直接给出：

$$
\text{HFOV} = 2 \arctan\!\left(\frac{W_s}{2f}\right), \qquad
\text{VFOV} = 2 \arctan\!\left(\frac{H_s}{2f}\right), \qquad
\text{DFOV} = 2 \arctan\!\left(\frac{D_s}{2f}\right).
$$

如果已经通过标定得到了像素焦距 $f_x, f_y$ 与图像分辨率 $W \times H$，不需要知道传感器物理尺寸也能直接算视场角：

$$
\text{HFOV} = 2 \arctan\!\left(\frac{W}{2 f_x}\right), \qquad
\text{VFOV} = 2 \arctan\!\left(\frac{H}{2 f_y}\right).
$$

> **常见坑点：规格书上的 FOV 往往指的是对角线 DFOV！**
> 某微型镜头标称“120° 广角”，往往是指对角线视场角 $\text{DFOV} = 120^\circ$；对于 16:9 传感器，它的垂直视场角可能只有 $70^\circ$ 左右。选型时一定要看清是 H / V / D 哪一个，并且核对它标称的是搭配**多大靶面**（如 1/3" 还是 1/4"）测出来的。

### 常见 CMOS 光学格式（靶面尺寸参考）

注意传感器规格中的“1/3 英寸”是历史遗留的真空摄像管外径习惯，**1 英寸约对应 16 mm 对角线，而不是 25.4 mm**：

| 常见光学格式 | 典型有效宽度 $W_s$ (mm) | 典型有效高度 $H_s$ (mm) | 典型对角线 $D_s$ (mm) |
| --- | --- | --- | --- |
| 1/4" | 3.6 | 2.7 | 4.5 |
| 1/3" | 4.8 | 3.6 | 6.0 |
| 1/2.8" | 5.2 | 3.9 | 6.5 |
| 1/2" | 6.4 | 4.8 | 8.0 |

*(注：不同厂商具体芯片的有效面积略有差异，严格计算请以芯片 Datasheet 的 `Active Array Size` 为准。)*

## 2. 工作距离（WD）与物方视野（FOV in mm）

设物体平面到相机光心的距离为**工作距离（Working Distance, WD，严格对应物距 $d_o$）**。由相似三角形，在该距离处相机能看到的物理宽度 $W_{\text{obj}}$ 和高度 $H_{\text{obj}}$ 为：

$$
W_{\text{obj}} = 2 \cdot \text{WD} \cdot \tan\!\left(\frac{\text{HFOV}}{2}\right) = \text{WD} \cdot \frac{W_s}{f},
$$

$$
H_{\text{obj}} = 2 \cdot \text{WD} \cdot \tan\!\left(\frac{\text{VFOV}}{2}\right) = \text{WD} \cdot \frac{H_s}{f}.
$$

反过来，如果已知传感器宽度 $W_s$、安装空间允许的工作距离 $\text{WD}$，以及需要覆盖的最小目标宽度 $W_{\text{obj}}$，所需焦距的初步估算公式为：

$$
f \approx \text{WD} \cdot \frac{W_s}{W_{\text{obj}}}.
$$

### 例：微型视触觉相机的初步选型

假设我们选用一块 1/4" 传感器（$W_s = 3.6\,\text{mm},\; H_s = 2.7\,\text{mm}$），工作距离 $\text{WD} = 20\,\text{mm}$，希望在 $20\,\text{mm}$ 处至少看到 $24\,\text{mm} \times 18\,\text{mm}$ 的区域：

$$
f \approx 20 \times \frac{3.6}{24} = 3.0\,\text{mm}.
$$

对应理想针孔水平视场角为：

$$
\text{HFOV} = 2 \arctan\!\left(\frac{3.6}{2 \times 3.0}\right) \approx 61.9^\circ.
$$

## 3. 近距离与折射介质带来的两个修正

在视触觉传感器的微距场景中，上面基于“无穷远对焦 + 空气介质”的理想公式会有两个显著偏差：

### 3.1 近距离对焦时的像距增大（呼吸效应）

根据高斯薄透镜成像公式：

$$
\frac{1}{d_o} + \frac{1}{d_i} = \frac{1}{f}
\quad\Longrightarrow\quad
d_i = \frac{f \, d_o}{d_o - f}.
$$

只有当物距 $d_o \gg f$ 时，像距 $d_i \approx f$。当微距拍摄时（例如 $f = 3\,\text{mm},\; d_o = 15\,\text{mm}$），像距会拉长到：

$$
d_i = \frac{3 \times 15}{15 - 3} = 3.75\,\text{mm}.
$$

像距增大了 $25\%$，意味着**近距离对焦后的实际视场角会比标称值变窄**！

### 3.2 光线穿过硅胶界面时的折射缩窄

如果相机在空气中（$n_1 \approx 1.0$），透过平底面观察实心透明硅胶（$n_2 \approx 1.41$），根据斯涅尔定律（Snell's Law）：

$$
n_1 \sin\theta_1 = n_2 \sin\theta_2
\quad\Longrightarrow\quad
\theta_2 = \arcsin\!\left(\frac{\sin\theta_1}{n_2}\right).
$$

空气中半视场角为 $\theta_1 = 45^\circ$（全视角 $90^\circ$）的光线，进入 $n_2 = 1.41$ 的硅胶后会向法线偏折到 $\theta_2 \approx 30.1^\circ$（硅胶内等效视场角缩窄为约 $60.2^\circ$）。因此，**选镜头时一定要考虑硅胶折射导致的视野收缩**。

## 4. Python 选型与折射估算脚本

```python
import math


def camera_fov_estimator(f_mm, sensor_w_mm, sensor_h_mm, wd_mm, n_silicone=1.41):
    """估算理想与微距/硅胶折射下的视场角和覆盖范围。"""
    # 1. 无穷远理想针孔 FOV
    hfov_inf = 2.0 * math.degrees(math.atan(sensor_w_mm / (2.0 * f_mm)))
    vfov_inf = 2.0 * math.degrees(math.atan(sensor_h_mm / (2.0 * f_mm)))

    # 2. 近距离对焦后的有效像距 d_i
    di_mm = (f_mm * wd_mm) / (wd_mm - f_mm)
    hfov_near = 2.0 * math.degrees(math.atan(sensor_w_mm / (2.0 * di_mm)))

    # 3. 穿过平面硅胶界面后的折射半角（近似）
    half_air_rad = math.radians(hfov_near / 2.0)
    half_gel_rad = math.asin(math.sin(half_air_rad) / n_silicone)
    hfov_gel = 2.0 * math.degrees(half_gel_rad)

    obj_w_air = wd_mm * sensor_w_mm / di_mm
    print(f"标称焦距 f={f_mm} mm, WD={wd_mm} mm -> 有效像距 d_i={di_mm:.2f} mm")
    print(f"无穷远 HFOV={hfov_inf:.1f}°, VFOV={vfov_inf:.1f}°")
    print(f"近距空气中 HFOV={hfov_near:.1f}° (视野宽约 {obj_w_air:.1f} mm)")
    print(f"进入 n={n_silicone} 硅胶后等效 HFOV≈{hfov_gel:.1f}°")


camera_fov_estimator(f_mm=2.8, sensor_w_mm=3.6, sensor_h_mm=2.7, wd_mm=20.0)
```

## 5. 这和视触觉传感器有什么关系？

1. **焦距与结构高度的权衡**：在固定外壳高度（工作距离受限）下，想看到更宽的硅胶底面或更完整的圆锥侧壁，就必须选更短的焦距（更大的 FOV）；但焦距越短，桶形畸变和边缘暗角通常也越严重。
2. **盲区评估**：对于圆锥形实心硅胶，相机位于底面下方时，能否看见靠近底部的侧壁区域，直接取决于**进入硅胶后的等效视场角**和**相机与硅胶底面的空气间隙**。
3. **像素分辨率权衡**：同一传感器分辨率下，FOV 越大，每个毫米分摊到的像素越少，细小压痕的空间采样密度越低。

## 6. 自测

1. 已知某相机标定得到 $f_x = 640$ 像素，图像宽度 $W = 1280$ 像素，求它的水平视场角 HFOV。
2. 同一个 $f = 2.8\,\text{mm}$ 的镜头，分别装在 1/3" 传感器和 1/4" 传感器上，哪一个组合的视场角更大？
3. 为什么空气中 $100^\circ$ 视场角的镜头，隔着一层透明平板硅胶往里看时，实际看到的张角会明显小于 $100^\circ$？
4. 在微距拍摄（$d_o$ 接近 $f$）时，为什么按无穷远公式算出来的视野宽度会比实拍偏大？

<details>
<summary>点击查看参考答案</summary>

1. $\text{HFOV} = 2 \arctan\!\left(\frac{1280}{2 \times 640}\right) = 2 \arctan(1) = 90^\circ$。
2. 1/3" 传感器的有效靶面更大（$W_s$ 更大），因此配同一个焦距镜头时视场角更大（前提是镜头像圈能覆盖 1/3" 靶面，不产生严重暗角）。
3. 硅胶折射率（约 $1.41$）大于空气（$1.0$），根据斯涅尔定律，光线从空气进入硅胶时向法线偏折，张角变小。
4. 因为近距离对焦时像距 $d_i > f$，实际视场角缩小，导致同一工作距离下能覆盖的物理视野变窄。

</details>

## 参考资料

- [Edmund Optics: Understanding Focal Length and Field of View](https://www.edmundoptics.com/knowledge-center/application-notes/imaging/understanding-focal-length-and-field-of-view/) —— 工业镜头焦距、靶面与视场角选型指南。
- [MIT, Foundations of Computer Vision: Lenses](https://visionbook.mit.edu/imaging.html) —— 薄透镜方程与成像几何。
