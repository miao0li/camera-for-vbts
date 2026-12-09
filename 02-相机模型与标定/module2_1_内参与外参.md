# 内参与外参

## 学完这一节，你应该能够

1. 准确区分相机内参（Intrinsics）与外参（Extrinsics）的物理含义与自由度。
2. 解释内参矩阵 $K$ 中每个元素（$f_x, f_y, c_x, c_y, s$）的几何意义。
3. 理解外参 $[R \mid t]$ 的构造方式以及旋转矩阵 $R$ 的正交约束。
4. 掌握 $3\times 4$ 投影矩阵 $P = K[R \mid t]$ 的结构，并会由 $P$ 反向分解出相机中心与内外参。
5. 明确在更换镜头、调焦或移动相机时，哪些参数会变化、哪些参数保持不变。

## 1. 为什么要把参数分成“内参”和“外参”？

把三维世界点投影到二维像素点，需要知道两类完全独立的信息：
- **相机自身长什么样？（内参）**：焦距多长、传感器像素多大、光轴中心偏了多少。只要镜头焦距和对焦位置不动，把相机搬到世界任何角落，内参都不变。
- **相机摆在哪里、朝向哪边？（外参）**：相机在世界坐标系里的位置和姿态。只要相机挪动或旋转了一点，外参就会改变。

把它们拆开，就能实现**一次标定内参，多次复用**，在机器人手眼标定、三维重建与视触觉传感器装配中非常关键。

## 2. 内参矩阵 $K$（Camera Intrinsic Matrix）

完整的 $3\times 3$ 上三角内参矩阵写作：

$$
K = \begin{bmatrix}
f_x & s & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}.
$$

| 参数 | 名称 | 物理/几何含义 | 常见取值特征 |
| --- | --- | --- | --- |
| $f_x, f_y$ | 像素焦距 | $f_x = f/d_x,\; f_y = f/d_y$，分别沿横向和纵向以像素为单位的焦距 | 现代正方形像素传感器通常 $f_x \approx f_y$ |
| $c_x, c_y$ | 主点（Principal Point） | 光轴与像平面的交点在像素坐标系下的坐标 | 接近图像中心 $(W/2, H/2)$，但因装配公差常有几到几十像素偏移 |
| $s$ | 倾斜因子（Skew） | 像素 $u, v$ 轴不严格垂直时的切变项，$s = -f_x \cot\theta$ | 现代 CMOS 制造工艺下几乎严格为 $0$，OpenCV 默认设 $s=0$ |

因此，现代工业/消费相机的针孔内参通常有 **4 个有效自由度**（$f_x, f_y, c_x, c_y$）；若计入倾斜因子 $s$ 则为 5 个自由度。

> **重要提醒**：如果改变了相机的**图像分辨率**（如从 $1280\times 720$ 缩放到 $640\times 360$）或**裁剪了 ROI**，内参矩阵 $K$ **必须同步换算**：
> - 图像按比例 $\alpha$ 缩放：$f_x, f_y, c_x, c_y$ 全部乘以 $\alpha$。
> - 图像从左上角 $(u_0, v_0)$ 裁剪：$f_x, f_y$ 不变，$c_x \leftarrow c_x - u_0,\; c_y \leftarrow c_y - v_0$。

## 3. 外参矩阵 $[R \mid t]$（Camera Extrinsics）

外参描述世界坐标系到相机坐标系的刚体变换：

$$
P_c = R P_w + t = \begin{bmatrix} R & t \end{bmatrix} \begin{bmatrix} P_w \\ 1 \end{bmatrix}.
$$

- **旋转矩阵 $R$**（$3\times 3$）：有 9 个数，但受 6 个正交归一约束（每列长度为 1，列之间两两垂直）及右手系约束 $\det(R)=+1$，实际只有 **3 个自由度**。工程中常用**旋转向量（Rodrigues 向量）**、**欧拉角**或**四元数**来紧凑表示这 3 个自由度。
- **平移向量 $t$**（$3\times 1$）：**3 个自由度**。
- 合计外参共有 **6 个自由度（6-DoF）**，即空间刚体的位置 + 姿态。

### 旋转矩阵的直觉理解

把 $R$ 按行拆开：$R = \begin{bmatrix} r_1^\mathsf{T} \\ r_2^\mathsf{T} \\ r_3^\mathsf{T} \end{bmatrix}$，按列拆开：$R = \begin{bmatrix} c_1 & c_2 & c_3 \end{bmatrix}$。
- $R$ 的**三列** $c_1, c_2, c_3$ 是世界坐标系的三个基向量在**相机坐标系**下的表示。
- $R$ 的**三行** $r_1, r_2, r_3$ 是相机坐标系的三个基向量在**世界坐标系**下的表示；特别是第三行 $r_3$，就是**相机光轴在世界坐标系下的指向**。

## 4. 投影矩阵 $P = K[R \mid t]$

将内参矩阵 $K$ 与外参矩阵 $[R \mid t]$ 相乘，得到 $3\times 4$ 的**相机投影矩阵（Projection Matrix）**：

$$
P = K \begin{bmatrix} R & t \end{bmatrix} = \begin{bmatrix} M & p_4 \end{bmatrix},
$$

其中 $M = K R$ 是 $P$ 的左 $3\times 3$ 子块，$p_4 = K t$ 是第 4 列。此时投影关系极其简洁：

$$
\lambda \begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = P \begin{bmatrix} X_w \\ Y_w \\ Z_w \\ 1 \end{bmatrix}.
$$

投影矩阵 $P$ 有 12 个元素，由于齐次尺度等价性（$P$ 和 $cP$ 对应同一投影），共有 **11 个自由度**（刚好等于 5 个内参自由度 + 6 个外参自由度）。

### 从投影矩阵 $P$ 反推信息

如果通过直接线性变换（DLT）先求出了 $P = [M \mid p_4]$，我们可以从中直接恢复物理量：
1. **相机光心在世界坐标系下的位置**：光心满足 $P \tilde{C}_w = 0$，即 $M C_w + p_4 = 0$，因此
   $$C_w = -M^{-1} p_4.$$
2. **分解 $K$ 和 $R$**：因为 $K$ 是上三角矩阵、$R$ 是正交矩阵，对 $M = KR$ 做 **RQ 分解**即可唯一恢复 $K$（要求对角元为正）和 $R$（要求 $\det(R)=+1$），再由 $t = K^{-1} p_4$ 得到平移向量。

## 5. 代码示例：构造 $P$ 并用 RQ 分解还原内外参

下面的 Python 代码演示如何由 $(K, R, t)$ 构造投影矩阵 $P$，再用 `scipy.linalg.rq`（或手动正交分解）还原出内外参和光心位置。

```python
import numpy as np


def rq_3x3(M):
    """仅用 NumPy 实现 3x3 矩阵的 RQ 分解：M = K @ R（K 上三角，R 正交）。"""
    # 利用翻转 + QR 分解实现 RQ 分解
    P_flip = np.array([[0, 0, 1], [0, 1, 0], [1, 0, 0]], dtype=float)
    Q, R_qr = np.linalg.qr((P_flip @ M).T)
    K = P_flip @ R_qr.T @ P_flip
    R = P_flip @ Q.T

    # 确保 K 的对角线元素为正
    signs = np.diag(np.sign(np.diag(K)))
    K = K @ signs
    R = signs @ R
    if np.linalg.det(R) < 0:
        K = -K
        R = -R
    return K / K[2, 2], R


# 设定示例内参和外参（教学假设值）
K_true = np.array([[800.0, 0.0, 320.0], [0.0, 800.0, 240.0], [0.0, 0.0, 1.0]])
theta = np.deg2rad(15.0)
R_true = np.array([
    [np.cos(theta), 0.0, np.sin(theta)],
    [0.0, 1.0, 0.0],
    [-np.sin(theta), 0.0, np.cos(theta)],
])
C_w_true = np.array([0.0, 0.0, -50.0])  # 相机光心在世界坐标系下的位置 (mm)
t_true = -R_true @ C_w_true

# 构造投影矩阵 P = K [R | t]
P = K_true @ np.hstack([R_true, t_true.reshape(3, 1)])

# 从 P 反向还原
M, p4 = P[:, :3], P[:, 3]
K_rec, R_rec = rq_3x3(M)
t_rec = np.linalg.inv(K_rec) @ p4
C_w_rec = -np.linalg.inv(M) @ p4

print("还原内参误差:", np.max(np.abs(K_rec - K_true)))
print("还原旋转误差:", np.max(np.abs(R_rec - R_true)))
print("还原光心 C_w:", np.round(C_w_rec, 4))
```

预期输出：内参与旋转误差均在 $10^{-12}$ 数量级，还原光心为 `[0. 0. -50.]`。

## 6. 变动场景速查：哪些参数会变？

| 实际操作 | 内参 $K$ | 外参 $(R, t)$ | 说明 |
| --- | --- | --- | --- |
| 移动或旋转整个相机 | 不变 | **变** | 刚体位姿改变 |
| 拧动手动对焦环（近距离微距尤其明显） | **变** | 微变 | 对焦会改变有效像距，从而改变 $f_x, f_y$ |
| 改变数字图像裁剪 / 缩放 | **变** | 不变 | 像素坐标系尺度和原点变化 |
| 更换同型号镜头并重新装入外壳 | **变** | **变** | 镜片公差和螺纹安装深度都会带来微小偏差 |

## 7. 这和视触觉传感器有什么关系？

在视触觉传感器中：
1. **调焦后必须重新标定内参**：视触觉传感器工作距离极近（通常几毫米到几十毫米），拧动微型镜头对焦环时，有效焦距 $f_x, f_y$ 变化明显，不能直接沿用镜头出厂标称焦距。
2. **主点偏移与装配偏心**：微型摄像头模组（如板机镜头、内窥镜模组）的主点 $(c_x, c_y)$ 常常偏离图像几何中心，且安装倾角会导致外参 $R \neq I$。在锥形硅胶传感器中，如果直接假设圆锥顶点投影在图像正中央 $(W/2, H/2)$，后续的像素—表面映射就会产生系统误差。
3. **仿真与实物对齐**：在仿真中建立虚拟相机时，直接把标定得到的 $K$ 和 $(R, t)$ 换算为渲染器的 FOV、主点偏移与相机位姿，可以显著缩小仿真图像与实拍图像的几何差距，详见[从真实相机参数到仿真参数](../05-仿真中的相机/module5_2_从真实相机参数到仿真参数.md)。

## 8. 自测

1. 现代相机内参矩阵 $K$ 中，如果把原图从 $1280\times 960$ 等比缩小到 $640\times 480$，新的 $K'$ 应该怎么算？
2. 为什么 $3\times 3$ 旋转矩阵 $R$ 有 9 个元素却只有 3 个自由度？
3. 已知内参 $K$、外参 $(R, t)$，如果只把像素坐标 $(u, v)$ 向上平移 20 像素（即裁掉了图像最上方 20 行），$c_x, c_y, f_x, f_y$ 中哪几个会变化？
4. 投影矩阵 $P = K[R \mid t]$ 与 $2P$ 代表同一个相机吗？为什么？

<details>
<summary>点击查看参考答案</summary>

1. $f_x, f_y, c_x, c_y$ 均除以 2，右下角元素仍为 1。
2. $R^\mathsf{T} R = I$ 提供了 6 个独立方程（3 个列向量模长为 1，3 对列向量内积为 0），$9 - 6 = 3$ 个自由度；$\det(R)=+1$ 排除了镜像反射。
3. 只有 $c_y$ 变化，变为 $c_y - 20$；$c_x, f_x, f_y$ 均不变。
4. 是同一个相机。在齐次坐标投影方程 $\lambda \tilde{p} = P \tilde{P}_w$ 中，给 $P$ 乘以非零常数 2 只会改变齐次尺度因子 $\lambda$，透视除法后得到的 $(u, v)$ 完全相同。

</details>

## 参考资料

- Hartley & Zisserman, *Multiple View Geometry in Computer Vision*, Chapter 6 —— 相机投影矩阵与 RQ 分解。
- [OpenCV: Camera Calibration and 3D Reconstruction](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) —— 内参矩阵与 Rodrigues 旋转向量。
- [MIT, Foundations of Computer Vision: Camera Modeling and Calibration](https://visionbook.mit.edu/imaging_geometry.html) —— 内外参物理意义与分解。
