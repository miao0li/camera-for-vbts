# 从真实相机参数到仿真参数

## 学完这一节，你应该能够

1. 建立从 OpenCV 标定结果 $(K, R, t, \text{dist})$ 到 Mitsuba 3 / Blender 虚拟相机参数的完整换算链路。
2. 准确换算水平视场角 `fov`、归一化主点偏移 `principal_point_offset` 与 `to_world` 矩阵。
3. 掌握像素坐标对齐的验证方法：用同一个 3D 标定靶同时投影在 OpenCV 和渲染器里，核对像素重合度。
4. 理解除了几何对齐之外，**光度对齐（白平衡、曝光尺度、线性空间、通道串扰）**在 Sim2Real 中的关键作用。
5. 用 Python 一键完成 OpenCV 内外参到 Mitsuba 3 相机参数的转换与校验。

## 1. 为什么“照着规格书填参数”往往对不齐？

刚开始做光学仿真时，最常见的做法是看一眼镜头淘宝页面：“焦距 2.8 mm、1/4 英寸、120° 广角”，然后直接往渲染器里填 `fov = 120`。渲染出来和实拍一比，发现大小、位置全错。原因通常有四个：
1. 规格书的 120° 往往是对角线 DFOV，而渲染器默认是水平 HFOV；
2. 近距离微距对焦改变了有效焦距（见第 3.1 节）；
3. 真实镜头的主点 $(c_x, c_y)$ 不在图像正中，且存在装配倾角；
4. 规格书没有给出精确的光心物理位置。

**标准做法**：先用第 2.3 节的方法对真实相机做一次张正友标定（拿到 $K, R, t$），再用下面的精确数学公式换算给渲染器。

## 2. 内参换算：从 OpenCV $K$ 到渲染器

已知图像分辨率 $(W, H)$ 和 OpenCV 标定内参：

$$
K = \begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}.
$$

### 2.1 视场角（FOV）换算

在正方形像素假设下（$f_x \approx f_y$），渲染器水平视场角（`fov_axis = "x"`）为：

$$
\text{fov}_x = 2 \arctan\!\left(\frac{W}{2 f_x}\right) \times \frac{180^\circ}{\pi}.
$$

若使用垂直视场角（`fov_axis = "y"`）：

$$
\text{fov}_y = 2 \arctan\!\left(\frac{H}{2 f_y}\right) \times \frac{180^\circ}{\pi}.
$$

### 2.2 主点偏移（Principal Point Offset）换算

OpenCV 的主点 $(c_x, c_y)$ 以左上角为原点；渲染器默认光轴穿过图像中心 $(W/2, H/2)$。在 Mitsuba 3 中，归一化主点偏移量定义为：

$$
\Delta x_{\text{pp}} = \frac{c_x - W/2}{W}, \qquad
\Delta y_{\text{pp}} = \frac{c_y - H/2}{H}.
$$

*(提示：不同版本渲染器对 `principal_point_offset_x/y` 的正负号约定可能与图像左右/上下翻转耦合，务必用第 4 节的棋盘格点投影测试脚本做一次正负号核验！)*

## 3. 外参换算：从 OpenCV $(R, t)$ 到 Mitsuba / Blender `to_world`

OpenCV 外参矩阵 $T_{c\leftarrow w}^{\text{cv}} = \begin{bmatrix} R & t \\ 0^\mathsf{T} & 1 \end{bmatrix}$ 把世界点变换到 **OpenCV 相机系（$X$ 右、$Y$ 下、$Z$ 前）**。

首先求逆，得到 OpenCV 相机系到世界系的变换矩阵：

$$
T_{w\leftarrow c}^{\text{cv}}
= \begin{bmatrix} R^\mathsf{T} & -R^\mathsf{T} t \\ 0^\mathsf{T} & 1 \end{bmatrix}.
$$

接下来乘以一个**局部坐标轴翻转矩阵 $S$**，把渲染器相机局部坐标系映射到 OpenCV 相机局部坐标系：

- **转到 Mitsuba 3（$X$ 左、$Y$ 上、$Z$ 前）**：需要把 $X$ 和 $Y$ 反向，$Z$ 保持不变：
  $$S_{\text{mi}} = \text{diag}(-1,\; -1,\; +1,\; 1), \qquad T_{\text{to\_world}}^{\text{mi}} = T_{w\leftarrow c}^{\text{cv}} \cdot S_{\text{mi}}.$$
- **转到 Blender / OpenGL（$X$ 右、$Y$ 上、$Z$ 后）**：需要把 $Y$ 和 $Z$ 反向，$X$ 保持不变：
  $$S_{\text{gl}} = \text{diag}(+1,\; -1,\; -1,\; 1), \qquad T_{\text{to\_world}}^{\text{gl}} = T_{w\leftarrow c}^{\text{cv}} \cdot S_{\text{gl}}.$$

## 4. Python 转换与双向验证脚本

下面的脚本把 OpenCV 标定出的 $(K, R, t)$ 转换为 Mitsuba 3 和 Blender 参数，并用 `look_at` 语义反向验证相机位置、视线方向和上方向。

```python
import math
import numpy as np


def opencv_to_renderer_camera(K, R, t, width, height):
    """将 OpenCV 内外参 (K, R, t) 转换为 Mitsuba 3 与 Blender 相机参数。"""
    fx, fy = float(K[0, 0]), float(K[1, 1])
    cx, cy = float(K[0, 2]), float(K[1, 2])

    hfov_deg = math.degrees(2.0 * math.atan(width / (2.0 * fx)))
    vfov_deg = math.degrees(2.0 * math.atan(height / (2.0 * fy)))
    pp_offset_x = (cx - width / 2.0) / width
    pp_offset_y = (cy - height / 2.0) / height

    # OpenCV 相机到世界变换 T_{w<-c}
    T_wc_cv = np.eye(4)
    T_wc_cv[:3, :3] = R.T
    T_wc_cv[:3, 3] = (-R.T @ t.reshape(3)).ravel()

    # 乘以局部坐标轴转换矩阵
    S_mitsuba = np.diag([-1.0, -1.0, 1.0, 1.0])
    S_blender = np.diag([1.0, -1.0, -1.0, 1.0])
    T_mitsuba = T_wc_cv @ S_mitsuba
    T_blender = T_wc_cv @ S_blender

    # 同时给出直观的 look_at 语义量（便于肉眼核对）
    origin = T_wc_cv[:3, 3]
    forward = R.T @ np.array([0.0, 0.0, 1.0])   # OpenCV +Z 向前
    up = R.T @ np.array([0.0, -1.0, 0.0])       # OpenCV -Y 向上

    return {
        "hfov_deg": hfov_deg,
        "vfov_deg": vfov_deg,
        "pp_offset": (pp_offset_x, pp_offset_y),
        "origin": origin,
        "target": origin + forward,
        "up": up,
        "to_world_mitsuba": T_mitsuba,
        "to_world_blender": T_blender,
    }


# 示例：640x480 相机，假设主点偏移 (10, -5) 像素
K = np.array([[640.0, 0.0, 330.0], [0.0, 640.0, 235.0], [0.0, 0.0, 1.0]])
R = np.eye(3)
t = np.array([0.0, 0.0, 25.0])  # 世界原点在相机前方 25 mm

res = opencv_to_renderer_camera(K, R, t, width=640, height=480)
print(f"HFOV: {res['hfov_deg']:.2f}°, VFOV: {res['vfov_deg']:.2f}°")
print(f"主点偏移: {res['pp_offset']}")
print(f"相机光心 origin: {res['origin']}")
print(f"观察目标 target: {res['target']}, 上方向 up: {res['up']}")
```

## 5. 不只是几何：光度与成像链路对齐清单

几何对齐（像素位置重合）只是 Sim2Real 的第一步。在视触觉光学仿真中，要让仿真图和实拍图在**颜色和亮度分布**上也可比，还需要对齐以下四个方面：

| 对齐项 | 真实相机端 | 仿真渲染端 |
| --- | --- | --- |
| **畸变处理** | 实拍图用标定 `dist` 去畸变（或记录畸变表） | 无畸变 `perspective`（或启用匹配鱼眼模型） |
| **颜色空间** | 对实拍 sRGB 图像做逆 Gamma 转为**线性光强** | 直接读取 `hdrfilm` 浮点**线性 Radiance** |
| **通道增益 / LED 功率** | 锁定固定曝光和白平衡，测量 R/G/B 相对响应 | 标定各 LED 相对发光强度比例，匹配空载背景通道比值 |
| **噪声与动态范围** | 实测暗噪声与满阱饱和点 | 必要时在后处理叠加泊松-高斯噪声模型并模拟截断 |

## 6. 这和视触觉传感器有什么关系？

在基于仿真的视触觉传感器设计优化中，我们常面对一个现实问题：**前期设计探索阶段还没有实物标定数据怎么办？**

建议分两阶段推进：
1. **设计探索阶段（无实测前）**：根据已选定或候选的机械结构空间（安装高度、相机姿态）和目标镜头规格，建立**带来源标记和单位的可编辑假设参数**（例如标称 HFOV、工作距离、参考分辨率），先开展形状、硅胶和涂层的趋势分析与敏感性比较。
2. **实物校准阶段（拿到硬件后）**：按本节流程标定真实相机的 $K, \text{dist}, R, t$ 和通道线性响应，替换掉先前的假设参数，检查仿真预测与实拍图的残差，再进行精细校准。

## 7. 自测

1. OpenCV 标定得到 $f_x = 500,\; W = 1000$，换算到 Mitsuba `perspective` 相机的 `fov`（`fov_axis="x"`）是多少度？
2. 把 OpenCV 外参转成 Blender 相机 `to_world` 矩阵时，为什么需要把局部 $Y$ 轴和 $Z$ 轴同时取反？
3. 在验证仿真相机与真实相机是否几何对齐时，最直接的检验方法是什么？
4. 为什么在做仿真图与实拍图的亮度误差对比前，必须把实拍 8-bit PNG 先做逆 Gamma 变换？

<details>
<summary>点击查看参考答案</summary>

1. $\text{fov}_x = 2 \arctan\!\left(\frac{1000}{2 \times 500}\right) = 2 \arctan(1) = 90^\circ$。
2. 因为 OpenCV 相机系是 $X$ 右、$Y$ 下、$Z$ 前，而 Blender 相机系是 $X$ 右、$Y$ 上、$Z$ 后，两者在 $Y$ 和 $Z$ 轴方向正好相反。
3. 在同一世界坐标系下放入已知几何的标记点（如标定板角点或传感器内壁特征点），分别用 OpenCV 投影公式和渲染器成像，直接计算对应点在图像上的像素误差（应小于 1 像素）。
4. 渲染器输出的是物理线性光强，而普通 8-bit PNG 经过了约 $\gamma = 2.2$ 的非线性压缩；不先线性化就对比，相当于拿非线性曲线去减直线，误差没有物理意义。

</details>

## 参考资料

- [Mitsuba 3: Transforming Sensors](https://mitsuba.readthedocs.io/en/stable/src/generated/plugins_sensors.html) —— `to_world` 与 `principal_point_offset` 官方定义。
- [OpenCV to OpenGL Camera Projection Matrix](https://ksimek.github.io/2013/06/03/calibrated_cameras_in_opengl/) —— 经典的 CV 与图形学相机参数互转教程。
