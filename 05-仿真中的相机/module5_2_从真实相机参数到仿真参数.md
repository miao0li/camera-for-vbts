# 从真实相机参数到仿真参数

> **读前放松一下**：你手里已经标定出真实相机的 $K$ 和 $(R, t)$ 了，现在想在 Mitsuba 3 或 Blender 里造一台一模一样的“双胞胎虚拟相机”。这一节不讲难懂推导，直接给你**傻瓜式换算公式 + 一键转换脚本 + 对齐检查方法**！

## 学完这一节，你应该能够

1. 明白为什么不能照着淘宝镜头详情页直接往仿真器里填 `fov`。
2. 会把 OpenCV 标定出的内参 $K$ 准确换算成渲染器的 `fov` 和主点偏移 `principal_point_offset`。
3. 会把 OpenCV 外参 $(R, t)$ 直接转成 Mitsuba 3 / Blender 的 `look_at` 参数（`origin, target, up`），再也不怕画面上下颠倒。
4. 知道除了“长得一样（几何对齐）”，还要做“亮度和颜色一样（光度对齐）”。

---

## 1. 为什么照着淘宝详情页填参数，仿真图总是和实拍对不上？

很多人第一次做仿真，看到镜头写着“120° 广角”，直接往渲染器里填 `fov = 120`，结果渲染图和实拍图差了十万八千里。原因很简单（前面章节全讲过）：
1. 淘宝写的 120° 往往是**对角线 FOV**，渲染器默认要**水平 FOV**；
2. 近距离微距拧出镜头对焦后，**实际视野缩水了一大截**；
3. 真实镜头主点 $(c_x, c_y)$ 不在正中心，且安装有微小歪斜。

**最靠谱的做法**：用第 2.3 节的方法对真实相机做一次棋盘格标定拿到 $(K, R, t)$，再按下面三步直接换算！

---

## 2. 三步傻瓜式换算（OpenCV → 渲染器）

假设你的图像宽 $W$、高 $H$，OpenCV 标定出了 $f_x, f_y, c_x, c_y$ 和外参 $R, t$：

### 第 1 步：算水平视场角 `fov`（给 `fov_axis="x"` 用）

$$
\text{fov}_x = 2 \arctan\!\left(\frac{W}{2 f_x}\right) \times \frac{180^\circ}{\pi}.
$$

*举个例子*：照片宽 $W = 640$，标定出 $f_x = 500$，那么 $\text{fov}_x = 2 \arctan(320/500) \approx 65.2^\circ$。

### 第 2 步：算主点偏移（镜头稍微装偏了一点怎么办？）

渲染器默认镜头正中心在 `(W/2, H/2)`。如果标定出 $(c_x, c_y)$ 偏了一点，转换成占图像宽/高的百分比即可：

$$
\Delta x = \frac{c_x - W/2}{W}, \qquad \Delta y = \frac{c_y - H/2}{H}.
$$

### 第 3 步：把外参 $(R, t)$ 转成最好懂的 `look_at`（位置、朝向、头顶方向）

与其硬记各种符号翻转矩阵，不如直接算出三个物理含义极其明确的向量，填进 `look_at(origin, target, up)`：
- **相机放在哪（`origin`）**：$C_w = -R^\mathsf{T} t$
- **镜头朝哪看（`forward`）**：$R^\mathsf{T} [0, 0, 1]^\mathsf{T}$（OpenCV 里 $+Z$ 是正前方），于是盯着看的目标点就是 `target = origin + forward`
- **相机头顶朝哪（`up`）**：$R^\mathsf{T} [0, -1, 0]^\mathsf{T}$（因为 OpenCV 里 $+Y$ 向下，所以 $-Y$ 才是头顶向上！）

---

## 3. 一键转换 Python 脚本（复制即用）

```python
import math
import numpy as np


def opencv_to_lookat(K, R, t, width, height):
    """把 OpenCV 标定出的 K, R, t 翻译成 Mitsuba / Blender 都能直接用的参数。"""
    fx = float(K[0, 0])
    cx, cy = float(K[0, 2]), float(K[1, 2])

    # 1. 水平视场角（度）
    hfov_deg = math.degrees(2.0 * math.atan(width / (2.0 * fx)))

    # 2. 主点相对图像中心的偏移比例
    pp_offset_x = (cx - width / 2.0) / width
    pp_offset_y = (cy - height / 2.0) / height

    # 3. 相机在世界坐标系中的真实位置、视线方向和头顶方向
    origin = (-R.T @ t.reshape(3)).ravel()
    forward = R.T @ np.array([0.0, 0.0, 1.0])   # OpenCV 的 +Z 向前
    up = R.T @ np.array([0.0, -1.0, 0.0])       # OpenCV 的 -Y 向上
    target = origin + forward

    return hfov_deg, (pp_offset_x, pp_offset_y), origin, target, up


# 测试例子：640x480 相机，世界原点在相机正前方 25 mm 处
K = np.array([[500.0, 0.0, 328.0], [0.0, 500.0, 236.0], [0.0, 0.0, 1.0]])
R = np.eye(3)
t = np.array([0.0, 0.0, 25.0])

fov, pp, origin, target, up = opencv_to_lookat(K, R, t, 640, 480)
print(f"水平 FOV:  {fov:.2f}°")
print(f"主点偏移:  {pp}")
print(f"相机位置:  {origin} (mm)")
print(f"观察目标:  {target} (mm)")
print(f"头顶方向:  {up}")
```

---

## 4. 怎么检查几何真的对齐了？

别靠肉眼大概看！最简单的“一秒验真法”：
- 在场景里放一个已知坐标的 3D 标志物（比如棋盘格或几个角点）；
- 把仿真渲染图和实拍去畸变图**各调成 50% 透明度叠在一起**；
- 如果角点几乎完全重合（偏差 `< 1~2` 像素），几何就彻底对齐了！

---

## 5. 不只是位置对齐：亮度和颜色怎么对齐？

几何对齐之后，如果还要对比实拍图和仿真图的 RGB 颜色，记得核对这 4 件事：

| 要对齐什么？ | 真实相机那边怎么做 | 仿真渲染这边怎么做 |
| --- | --- | --- |
| **畸变** | 先用标定结果做去畸变（或记录畸变） | 用无畸变 `perspective`（或配鱼眼模型） |
| **亮度曲线（Gamma）** | 把 8-bit 照片做 $(I/255)^{2.2}$ **掰直回线性** | 直接用 `hdrfilm` 输出的**线性浮点图** |
| **三色比例** | 锁定固定曝光和白平衡，测空载 R/G/B 比值 | 调整三个 LED 的仿真相对功率，匹配空载比值 |
| **还没有实物怎么办？** | 暂缺实测时别停工！先记下假设值、单位和范围 | 先做**单变量趋势对比**，等拿到实物标定后再校准 |

---

## 6. 3 道小测试

1. OpenCV 标定得到照片宽 `1000` 像素、$f_x = 500$ 像素，换算到 Mitsuba `perspective` 相机的水平 `fov` 是多少度？
2. 把 OpenCV 外参转成 `look_at` 的 `up`（头顶方向）时，为什么用的是 `[0, -1, 0]` 而不是 `[0, +1, 0]`？
3. 在拿仿真渲染图和真实相机拍的 PNG 图算亮度误差之前，为什么要先把 PNG 图做一次 `2.2` 次方？

<details>
<summary>点击查看参考答案</summary>

1. $2 \arctan\!\left(\frac{1000}{2 \times 500}\right) = 2 \arctan(1) = 90^\circ$。
2. 因为 OpenCV 相机坐标系里 **$+Y$ 轴是指向地面的（向下）**，所以反方向 $-Y$ 才是相机的“头顶向上”。
3. 因为渲染图是线性物理光强，而普通 PNG 经过了约 `1/2.2` 的 Gamma 压缩；做 `2.2` 次方才能把实拍图还原回线性空间再做公平对比。

</details>
