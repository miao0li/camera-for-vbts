# 光度立体与 RGB 到法线

## 学完这一节，你应该能够

1. 解释光度立体（Photometric Stereo）的基本原理：为什么**三个不同方向的彩色光源**能从单张图片反推出表面法线。
2. 写出朗伯漫反射（Lambertian）模型下的线性光照方程，并理解它为何要求三个光源方向**线性无关**。
3. 理解从表面法线场 $(n_x, n_y, n_z)$ 到表面梯度 $(p, q)$ 再到三维高度图 $z(x, y)$（泊松积分）的重建流程。
4. 说明真实视触觉传感器为何常采用**查表法（LUT）或 MLP 神经网络**替代理想朗伯线性反演。
5. 用 Python 实现一个简化的三色光度立体法线反演与高度积分小例子。

## 1. 一张单目照片，怎么恢复出 3D 压痕形状？

在第 1.1 节我们说过：单目相机本身会丢失深度信息。那为什么 GelSight 这类单目视触觉传感器能精确重建出微米级甚至几十微米级的 3D 压痕轮廓呢？

答案不是靠双目视差，而是靠**光度立体（Photometric Stereo）**——利用**光影明暗随表面倾斜角度（法线）变化的规律**：

- 想象在黑暗房间里，用**红光从左边照、绿光从右边照、蓝光从上方照**一个白色哑光小球：
  - 小球朝左的坡面，正对红灯，看起来偏**红**；
  - 小球朝右的坡面，正对绿灯，看起来偏**绿**；
  - 小球朝上的坡面，正对蓝灯，看起来偏**蓝**。
- 也就是说，弹性体表面上**每一个朝向（法线方向 $n$）都被唯一地编码成了一种 RGB 颜色组合**！只要相机拍下这张 RGB 图，反查“什么颜色对应什么法线”，就能把整个表面的法线场恢复出来。

## 2. 理想朗伯漫反射模型（数学直觉）

假设表面是理想漫反射（朗伯体），反射率（反照率）为 $\rho$，表面单位法向量为 $n = (n_x, n_y, n_z)^\mathsf{T}$。

当红、绿、蓝三个方向光源的单位入射方向分别为 $l_R, l_G, l_B$（强度归一化且无通道串扰）时，线性空间下相机观测到的三通道强度为：

$$
\begin{bmatrix} R \\ G \\ B \end{bmatrix}
= \rho
\begin{bmatrix} l_R^\mathsf{T} \\ l_G^\mathsf{T} \\ l_B^\mathsf{T} \end{bmatrix}
\begin{bmatrix} n_x \\ n_y \\ n_z \end{bmatrix}
= \rho \, L \, n.
$$

只要三个光源的方向向量 $l_R, l_G, l_B$ **不共面**（即矩阵 $L$ 可逆，条件数良好），就可以直接求逆得到法线：

$$
\tilde{n} = L^{-1} \begin{bmatrix} R \\ G \\ B \end{bmatrix}, \qquad
n = \frac{\tilde{n}}{\|\tilde{n}\|}.
$$

> **从这个公式能立刻看出照明设计的核心准则**：
> 如果三个 LED 靠得太近，或者光入射方向几乎平行，矩阵 $L$ 就会接近奇异（条件数极大），相机里一点点噪声都会被 $L^{-1}$ 放大成巨大的法线误差！因此三色 LED 在空间上应尽量**沿圆周均匀分布（如互成 $120^\circ$）**，让不同方向的坡面产生尽可能鲜明的颜色差异。

## 3. 从法线到 3D 高度图：梯度与泊松积分

恢复出每个像素 $(u, v)$ 处的单位法向量 $n = (n_x, n_y, n_z)$ 后，对于局部表面 $z = z(x, y)$，表面梯度 $(p, q)$ 与法线的关系为：

$$
p = \frac{\partial z}{\partial x} = -\frac{n_x}{n_z}, \qquad
q = \frac{\partial z}{\partial y} = -\frac{n_y}{n_z}.
$$

已知二维平面上每一点的梯度场 $(p, q)$，要反求高度场 $z(x, y)$，只需最小化梯度误差泛函：

$$
\min_{z} \iint \left[ \left(\frac{\partial z}{\partial x} - p\right)^2 + \left(\frac{\partial z}{\partial y} - q\right)^2 \right] dx\,dy,
$$

其欧拉-拉格朗日方程就是著名的**二维泊松方程（Poisson Equation）**：

$$
\nabla^2 z = \frac{\partial^2 z}{\partial x^2} + \frac{\partial^2 z}{\partial y^2} = \frac{\partial p}{\partial x} + \frac{\partial q}{\partial y}.
$$

在工程中，使用**快速泊松求解器（基于 FFT / DCT）**可以在毫秒级内把梯度场积分成平滑的 3D 深度图！

## 4. 为什么真实传感器不能直接用 $L^{-1}$？——查表法与神经网络

理想朗伯模型假设“平行光 + 均匀光照 + 无串扰 + 纯漫反射 + 平面表面”，但真实视触觉传感器往往不满足这些理想假设：
1. **点光源近场衰减**：LED 离弹性体很近，不同位置的入射方向 $l(x, y)$ 和光照强度都在变化；
2. **非朗伯涂层**：半镜面或微粗糙金属涂层具有高光反射成分（BRDF 非线性）；
3. **空间与颜色耦合**：还有相机暗角、硅胶内部折射/二次反射和 Bayer 通道串扰。

因此，现代视触觉传感器普遍采用**数据驱动的标定映射（RGB → 梯度/法线）**：

$$
(p, q) = f_{\theta}\big(\Delta R,\; \Delta G,\; \Delta B,\; u,\; v\big),
$$

其中输入是**接触差分颜色** $\Delta I = I_{\text{contact}} - I_{\text{bg}}$ 加上**像素坐标** $(u, v)$（用来吸收空间光照不均匀性）。经典实现包括：
- **压球标定 + 查表法（Lookup Table, LUT）**：用已知半径 $R_{\text{ball}}$ 的标准钢球按压弹性体不同位置，球冠上每一点的理论法线精确已知，直接建立 $(\Delta R, \Delta G, \Delta B, u, v) \to (p, q)$ 查找表；
- **轻量级 MLP / CNN 网络**：用压球实测数据或物理渲染仿真数据训练小型神经网络，非线性拟合精度高且泛化更平滑。

## 5. Python 示例：理想三色光度立体反演一个半球压痕

下面的脚本仅使用 NumPy，模拟一个半径为 $R$ 的半球压痕在三色 $120^\circ$ 均匀照明下的 RGB 图像，再反演法线并检查角度误差。

```python
import numpy as np

# 1. 构造 64x64 网格上的半球压痕真值法线
N = 64
xs = np.linspace(-1.2, 1.2, N)
ys = np.linspace(-1.2, 1.2, N)
X, Y = np.meshgrid(xs, ys)
R2 = X**2 + Y**2
inside = R2 < 0.8**2

# 平面处法线为 (0, 0, 1)；球冠内部法线按球面公式给出
nz = np.ones_like(X)
nx = np.zeros_like(X)
ny = np.zeros_like(Y)
nz[inside] = np.sqrt(0.8**2 - R2[inside]) / 0.8
nx[inside] = X[inside] / 0.8
ny[inside] = Y[inside] / 0.8
normals_true = np.stack([nx, ny, nz], axis=-1)  # (N, N, 3)

# 2. 定义 120° 均匀分布的三色光源方向矩阵 L (每行一个单位光源向量)
elev = np.deg2rad(45.0)
L = np.array([
    [np.cos(elev) * np.cos(np.deg2rad(a)), np.cos(elev) * np.sin(np.deg2rad(a)), np.sin(elev)]
    for a in [0.0, 120.0, 240.0]
])
print(f"光源矩阵条件数 cond(L) = {np.linalg.cond(L):.2f}")

# 3. 正向生成朗伯 RGB 图像（叠加少量高斯噪声）
rng = np.random.default_rng(0)
rgb = np.clip(normals_true @ L.T + rng.normal(0.0, 0.005, size=(N, N, 3)), 0.0, 1.0)

# 4. 光度立体反演法线
n_est = rgb @ np.linalg.inv(L).T
n_est /= np.linalg.norm(n_est, axis=-1, keepdims=True)

# 5. 计算球冠区域内的平均法线角度误差（度）
cos_err = np.clip(np.sum(normals_true[inside] * n_est[inside], axis=-1), -1.0, 1.0)
ang_err_deg = np.degrees(np.arccos(cos_err))
print(f"压痕区域平均法线角度误差: {ang_err_deg.mean():.2f}° (最大: {ang_err_deg.max():.2f}°)")
```

试着把脚本里三个光源的方位角从 `[0, 120, 240]` 改成 `[0, 15, 30]` 再运行一次，你会立刻看到条件数 `cond(L)` 暴涨，同样的 0.005 噪声会被放大成巨大的法线误差！

## 6. 这和相机知识有什么直接联系？

光度立体反演的上限，直接受前面几章相机特性的制约：
1. **必须在线性空间下工作**：Gamma 非线性曲线会扭曲 $I = \rho L n$ 的线性关系；
2. **像素绝对不能过曝截断**：一旦某通道饱和到 255，该方向的梯度信息就彻底丢失；
3. **颜色串扰与噪声**：串扰相当于把光源矩阵 $L$ 左乘一个非对角矩阵 $M_c$，会增大整体条件数；而相机读出/散粒噪声会按条件数比例直接传递到法线误差上。

## 7. 自测

1. 为什么经典三色光度立体要求三个光源方向不能共面（最好沿圆周互成 $120^\circ$）？
2. 在 RGB → 法线的机器学习模型中，为什么通常除了输入 $(\Delta R, \Delta G, \Delta B)$，还要把像素位置 $(u, v)$ 也作为输入特征？
3. 如果某像素的 R 通道发生过曝饱和（固定在 255），对该像素的法线反演会有什么影响？
4. 在压球标定中，为什么选用已知精确半径的刚性钢球？

<details>
<summary>点击查看参考答案</summary>

1. 如果光源方向共面，矩阵 $L$ 不可逆（或接近奇异、条件数极大），无法唯一求解三维法线，且微小图像噪声会被剧烈放大。
2. 因为实际传感器内部近场照明不均匀、不同像素对应的光源入射角与衰减不同、且存在镜头暗角；加入 $(u, v)$ 能让模型补偿空间相关的光照变化。
3. 饱和截断丢失了真实的 R 通道光强值，三个方程少了一个有效约束，会导致该处的法线方向估计发生严重偏移。
4. 只要确定压痕圆斑的中心和半径，球面上每个像素对应的理论表面法线都可以通过解析几何精确算出来，从而提供高质量的真值标注。

</details>

## 参考资料

- Woodham, R. J. (1980), *Photometric Method for Determining Surface Orientation from Multiple Images*, Optical Engineering.
- Yuan, W., Dong, S., & Adelson, E. H. (2017), *GelSight: High-Resolution Robot Tactile Sensors for Estimating Geometry and Force*, Sensors.
- Agarwal, A., et al. (2025), *Optical Design and Optimization of Vision-Based Tactile Sensors* —— 视触觉光学参数化与接触可辨识性评价。
