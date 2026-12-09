# 镜头畸变

## 学完这一节，你应该能够

1. 说明为什么真实镜头会产生畸变，并区分**径向畸变**与**切向畸变**。
2. 辨认桶形畸变（Barrel）与枕形畸变（Pincushion）的视觉特征。
3. 写出标准针孔+多项式畸变模型（Brown-Conrady / OpenCV 模型）的数学公式。
4. 理解广角与鱼眼镜头为何需要专门的等距投影畸变模型（Kannala-Brandt / OpenCV `fisheye`）。
5. 知道何时需要在视触觉传感器中做去畸变，以及去畸变对图像边缘分辨率的影响。

## 1. 为什么理想针孔模型不够用？

理想针孔相机满足**共线性**：三维空间里的直线，投影到图像上一定还是直线。但真实相机使用的是玻璃或树脂透镜组，出于视场角、体积和成本的限制，镜头边缘的折射率与理想薄透镜假设存在偏差，导致直线在图像边缘变弯——这就是**镜头畸变（Lens Distortion）**。

在视触觉传感器里，相机到硅胶表面的距离非常短，为了看全整个接触面，往往必须选用**大视场角（广角甚至鱼眼）微型镜头**。这类镜头的畸变通常非常显著，绝不能忽略。

## 2. 两类常见畸变

### 2.1 径向畸变（Radial Distortion）

由透镜本身的球面形状引起，**离光轴（图像中心）越远，畸变越严重**，且关于主点呈中心对称：
- **桶形畸变（Barrel Distortion）**：离中心越远，放大率越小，正方形边缘向外鼓起像一个木桶。**广角镜头最常见**（对应 $k_1 < 0$）。
- **枕形畸变（Pincushion Distortion）**：离中心越远，放大率越大，正方形边缘向内凹陷像一个抱枕。常见于长焦镜头（对应 $k_1 > 0$）。

### 2.2 切向畸变（Tangential Distortion）

由镜头模组制造和装配过程中，**透镜光轴与 CMOS 感光芯片平面不完全平行**引起，表现图像像被轻微“推歪”或倾斜。现代精密注塑/模组工艺下，切向畸变通常比径向畸变小得多，但在廉价微型板机镜头中仍可能存在。

## 3. 针孔 + 多项式畸变模型（Brown-Conrady / OpenCV）

畸变是在**归一化图像平面** $(x_n, y_n)$ 上建模的（即已经做了 $x_n = X_c/Z_c,\; y_n = Y_c/Z_c$，但尚未乘以 $K$）。

令归一化点到主点的径向距离平方为：

$$
r^2 = x_n^2 + y_n^2.
$$

### 径向畸变项

用关于 $r^2$ 的偶次多项式近似（常用 2~3 项 $k_1, k_2, k_3$）：

$$
x_{\text{rad}} = x_n (1 + k_1 r^2 + k_2 r^4 + k_3 r^6), \qquad
y_{\text{rad}} = y_n (1 + k_1 r^2 + k_2 r^4 + k_3 r^6).
$$

### 切向畸变项

由参数 $p_1, p_2$ 描述：

$$
\Delta x_{\text{tan}} = 2 p_1 x_n y_n + p_2 (r^2 + 2 x_n^2), \qquad
\Delta y_{\text{tan}} = p_1 (r^2 + 2 y_n^2) + 2 p_2 x_n y_n.
$$

### 合成畸变坐标并投影到像素

将两项相加得到畸变后的归一化坐标 $(x_d, y_d)$，再通过内参矩阵 $K$ 映射到最终像素：

$$
x_d = x_n (1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + 2 p_1 x_n y_n + p_2 (r^2 + 2 x_n^2),
$$

$$
y_d = y_n (1 + k_1 r^2 + k_2 r^4 + k_3 r^6) + p_1 (r^2 + 2 y_n^2) + 2 p_2 x_n y_n,
$$

$$
u = f_x x_d + c_x, \qquad v = f_y y_d + c_y.
$$

OpenCV 默认的 5 参数畸变向量顺序为：

$$
\text{distCoeffs} = [k_1,\; k_2,\; p_1,\; p_2,\; k_3].
$$

> **注意模型顺序**：畸变发生在**透视除法之后、乘以 $K$ 之前**。因此去畸变（Undistort）是把观测像素先用 $K^{-1}$ 变回畸变归一化坐标 $(x_d, y_d)$，再通过数值迭代反解出无畸变的 $(x_n, y_n)$，最后重新投影到目标像素网格。

## 4. 鱼眼相机模型（Fisheye / Kannala-Brandt）

当镜头水平视场角超过约 $120^\circ$（甚至达到 $160^\circ\sim 180^\circ$）时，标准针孔模型里的 $r = \tan\theta$ 会急剧趋向无穷大，多项式模型在边缘会严重发散甚至“折返”。

此时需要改用**基于入射角 $\theta$ 的鱼眼模型**（OpenCV `cv2.fisheye` 采用 Kannala-Brandt 等距投影模型）：

1. 先求归一化半径 $r = \sqrt{x_n^2 + y_n^2}$ 与光线入射角 $\theta = \arctan(r)$。
2. 对入射角 $\theta$ 做奇次多项式畸变：
   $$\theta_d = \theta (1 + k_1 \theta^2 + k_2 \theta^4 + k_3 \theta^6 + k_4 \theta^8).$$
3. 得到畸变归一化坐标：
   $$x_d = \frac{\theta_d}{r} x_n, \qquad y_d = \frac{\theta_d}{r} y_n \qquad (r > 0).$$
4. 再经内参矩阵 $K$ 映射到像素 $(u, v)$。

| 场景 | 推荐模型 | 典型 FOV | OpenCV 模块 |
| --- | --- | --- | --- |
| 普通 / 中等广角镜头 | 针孔 + Brown-Conrady 畸变 | $< 110^\circ$ | `cv2.calibrateCamera` |
| 超广角 / 鱼眼镜头 | 等距鱼眼模型（Kannala-Brandt） | $120^\circ \sim 180^\circ$ | `cv2.fisheye.calibrate` |

## 5. 代码示例：可视化桶形畸变对网格的影响

下面的脚本使用 Python + NumPy 模拟一个标准网格经过桶形畸变（$k_1 = -0.35$）后的像素位移，直观展示“越靠边缘弯曲越明显”。

```python
import numpy as np


def apply_distortion(xn, yn, k1=0.0, k2=0.0, p1=0.0, p2=0.0):
    """对归一化坐标施加 Brown-Conrady 径向 + 切向畸变。"""
    r2 = xn**2 + yn**2
    radial = 1.0 + k1 * r2 + k2 * (r2**2)
    xd = xn * radial + 2.0 * p1 * xn * yn + p2 * (r2 + 2.0 * xn**2)
    yd = yn * radial + p1 * (r2 + 2.0 * yn**2) + 2.0 * p2 * xn * yn
    return xd, yd


# 取归一化平面上不同半径的点（沿水平轴 yn = 0）
fx, cx = 600.0, 320.0
for xn in [0.0, 0.2, 0.4, 0.6]:
    xd, _ = apply_distortion(xn, 0.0, k1=-0.35, k2=0.10)
    u_ideal = fx * xn + cx
    u_dist = fx * xd + cx
    print(f"xn={xn:.1f} | 理想 u={u_ideal:6.1f} | 桶形畸变 u={u_dist:6.1f} | 偏移={u_dist - u_ideal:+6.1f} px")
```

预期输出可以看到：在中心 `xn=0.0` 处偏移为 `0.0 px`；而在边缘 `xn=0.6` 处，桶形畸变会把像素往中心拉回约 `40` 像素以上。

## 6. 这和视触觉传感器有什么关系？

1. **短距广角镜头的必然代价**：为了把微型相机塞进紧凑的视触觉传感器外壳并看清整个硅胶内壁，常常不得不使用 $100^\circ\sim 160^\circ$ 的广角/鱼眼镜头，边缘桶形畸变非常显著。
2. **是否必须做整图去畸变？**：
   - 如果直接做整图去畸变（Undistort），图像边缘会被大幅拉伸并产生插值模糊，同时可能裁掉一部分边缘视野；
   - 在许多视触觉管线（如标定像素到 3D 表面点的查找表）中，更推荐**保留原始畸变图像用于 RGB 颜色提取**，仅在**建立像素与三维几何的对应关系时**显式代入畸变模型，避免图像重采样损失细节。
3. **仿真一致性**：Mitsuba 等渲染器的标准 `perspective` 相机默认是无畸变的。如果真实传感器用了鱼眼镜头，仿真对比时要么在渲染器中使用鱼眼相机模型，要么对实拍图做与仿真 FOV 匹配的去畸变后再对比。

## 7. 自测

1. 桶形畸变中，$k_1$ 通常是正数还是负数？它让图像边缘的点向中心收缩还是向外扩张？
2. 镜头畸变公式作用在哪个坐标系下（世界、相机、归一化图像、还是像素坐标系）？
3. 为什么视场角达到 $160^\circ$ 的鱼眼镜头不适合直接套用标准针孔 + 多项式畸变模型？
4. 在视触觉传感器的标定与推理中，直接对原始图像做去畸变重采样可能带来什么副作用？

<details>
<summary>点击查看参考答案</summary>

1. $k_1$ 通常为负数；它使边缘点向图像中心收缩（离中心越远，缩放因子 $1 + k_1 r^2$ 越小）。
2. 作用在**归一化图像坐标系** $(x_n, y_n)$ 下。
3. 因为入射角 $\theta$ 接近 $90^\circ$ 时，$r = \tan\theta \to \infty$，多项式项 $k_1 r^2 + k_2 r^4$ 会剧烈震荡或发散，无法准确拟合大视角投影。
4. 重采样插值会平滑掉局部纹理和细微的 RGB 梯度变化，且裁剪边界可能丢失弹性体边缘的有效视野。

</details>

## 参考资料

- [OpenCV: Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) —— Brown-Conrady 畸变公式详解。
- [OpenCV: Fisheye camera model](https://docs.opencv.org/4.x/db/d58/group__calib3d__fisheye.html) —— Kannala-Brandt 鱼眼模型定义。
- Kannala & Brandt (2006), *A Generic Camera Model and Calibration Method for Conventional, Wide-Angle, and Fish-Eye Lenses*, IEEE TPAMI.
