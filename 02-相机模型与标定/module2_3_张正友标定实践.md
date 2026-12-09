# 张正友标定实践

## 学完这一节，你应该能够

1. 直观理解张正友棋盘格标定法（Zhang's Method）的核心思想：为什么拍几张平面棋盘格就能算出 3D 内参。
2. 了解单应性矩阵（Homography）和重投影误差（Reprojection Error）在标定中的作用。
3. 使用 OpenCV 编写完整的棋盘格标定脚本，输出内参 $K$、畸变系数与重投影误差。
4. 掌握拍摄高质量标定图的实用技巧，并能诊断标定结果是否可靠。
5. 了解在微型视触觉传感器近距离微距场景下做标定的特殊注意点。

## 1. 为什么大家都在用张正友标定法？

在张正友（Zhengyou Zhang, 2000）之前，相机标定通常需要高精度加工的三维标定块（造价昂贵），或者依赖复杂的自标定（精度不稳定）。张正友提出了一种折中且极其好用的方法：

> 只需打印一张**平面棋盘格**，从**多个不同角度和位置**拍摄 10～20 张照片，就能同时求出相机的内参矩阵 $K$、畸变系数以及每张照片对应的外参 $(R_i, t_i)$。

### 核心直觉（不陷进繁琐推导）

1. **令棋盘格平面为 $Z_w = 0$**：棋盘格上每个内角点的世界坐标 $(X_w, Y_w, 0)$ 都是精确已知的（由格子物理边长决定）。
2. **平面到平面的单应性 $H$**：当 $Z_w = 0$ 时，投影方程退化为 $3\times 3$ 的单应性变换：
   $$\lambda \begin{bmatrix} u \\ v \\ 1 \end{bmatrix} = K \begin{bmatrix} r_1 & r_2 & t \end{bmatrix} \begin{bmatrix} X_w \\ Y_w \\ 1 \end{bmatrix} = H \begin{bmatrix} X_w \\ Y_w \\ 1 \end{bmatrix}.$$
3. **利用旋转矩阵的正交约束解 $K$**：因为 $r_1, r_2$ 是正交单位向量（$r_1^\mathsf{T} r_2 = 0$ 且 $\|r_1\| = \|r_2\|$），每拍一张不同姿态的棋盘格，就能提供 **2 个关于内参 $K$ 的约束方程**。理论上 3 张以上不同姿态就能算出线性初值。
4. **非线性优化（含畸变）**：把线性初值代入，同时放开畸变参数 $(k_1, k_2, p_1, p_2, k_3)$，用 Levenberg-Marquardt 算法最小化所有角点的**重投影误差**：
   $$\min_{K, \text{dist}, \{R_i, t_i\}} \sum_{i=1}^{N} \sum_{j=1}^{M} \left\| p_{ij} - \hat{p}(K, \text{dist}, R_i, t_i, P_j) \right\|^2,$$
   其中 $p_{ij}$ 是图像检测到的角点像素，$\hat{p}$ 是用当前参数重新投影回去的预测像素。

## 2. 完整 OpenCV 标定代码

安装依赖：`pip install opencv-python numpy`。把拍摄的棋盘格照片放到 `calib_images/` 目录中即可运行。

> **注意**：`BOARD_SIZE = (cols, rows)` 填的是**内部角点数量**，不是黑白格子数！例如 10×7 个格子的棋盘，内角点是 `(9, 6)`。建议用非对称行列数（如 9×6），避免旋转 $90^\circ$ 产生歧义。

```python
import glob
import cv2
import numpy as np

# 1. 棋盘格配置（按你的实际标定板修改）
BOARD_SIZE = (9, 6)       # (列内角点数, 行内角点数)
SQUARE_SIZE_MM = 15.0     # 单个方格物理边长 (mm)；微距场景可用 1~3 mm
IMAGE_GLOB = "calib_images/*.jpg"

# 构造棋盘格在世界坐标系 (Z_w = 0) 下的 3D 坐标
objp = np.zeros((BOARD_SIZE[0] * BOARD_SIZE[1], 3), np.float32)
objp[:, :2] = np.mgrid[0:BOARD_SIZE[0], 0:BOARD_SIZE[1]].T.reshape(-1, 2)
objp *= SQUARE_SIZE_MM

obj_points = []  # 3D 世界坐标点集合
img_points = []  # 2D 图像角点集合
img_size = None

criteria = (cv2.TERM_CRITERIA_EPS + cv2.TERM_CRITERIA_MAX_ITER, 30, 1e-3)

for path in sorted(glob.glob(IMAGE_GLOB)):
    img = cv2.imread(path)
    gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
    img_size = gray.shape[::-1]  # (width, height)

    # 检测棋盘格角点
    ret, corners = cv2.findChessboardCorners(gray, BOARD_SIZE, None)
    if ret:
        # 亚像素级角点细化（显著提高标定精度）
        corners_sub = cv2.cornerSubPix(gray, corners, (11, 11), (-1, -1), criteria)
        obj_points.append(objp)
        img_points.append(corners_sub)
    else:
        print(f"未检测到角点，跳过: {path}")

assert len(obj_points) >= 10, "有效标定图太少，建议至少 15~20 张不同姿态的照片"

# 2. 执行张正友标定
rms, K, dist, rvecs, tvecs = cv2.calibrateCamera(
    obj_points, img_points, img_size, None, None
)

print(f"有效图片数: {len(obj_points)}")
print(f"总体 RMS 重投影误差: {rms:.4f} pixel")
print("内参矩阵 K:\n", np.round(K, 3))
print("畸变系数 [k1, k2, p1, p2, k3]:\n", np.round(dist.ravel(), 5))

# 3. 检查每张图的平均重投影误差，便于剔除异常图片
for i, (rvec, tvec) in enumerate(zip(rvecs, tvecs)):
    proj, _ = cv2.projectPoints(obj_points[i], rvec, tvec, K, dist)
    err = np.linalg.norm(img_points[i] - proj, axis=2).mean()
    print(f"  图 {i:02d} 平均重投影误差: {err:.4f} px")

# 4. 保存结果供后续去畸变或仿真换算使用
np.savez("camera_calib.npz", K=K, dist=dist, img_size=img_size, rms=rms)
```

### 去畸变验证代码

```python
data = np.load("camera_calib.npz")
K, dist = data["K"], data["dist"]

img = cv2.imread("calib_images/01.jpg")
h, w = img.shape[:2]
# alpha=0 裁掉全部黑边；alpha=1 保留全部原始像素（带黑边）
new_K, roi = cv2.getOptimalNewCameraMatrix(K, dist, (w, h), alpha=0.0)
undistorted = cv2.undistort(img, K, dist, None, new_K)
cv2.imwrite("undistorted_check.jpg", undistorted)
```

## 3. 拍好标定图的 5 条黄金法则

很多时候标定不准，问题不在代码，而在**拍摄方式**：

1. **必须有足够的倾角变化**：如果棋盘格始终正对相机（只做前后左右平移），单应性方程会退化，焦距 $f_x, f_y$ 估计不准。要让标定板向**上下左右各倾斜 $20^\circ\sim 45^\circ$**。
2. **覆盖图像四个角落**：畸变在边缘最显著。如果所有照片里的棋盘格都只待在画面正中央，畸变系数 $k_1, k_2$ 就会严重过拟合或失真。
3. **标定板必须绝对平整**：A4 纸打印后直接拿在手里容易弯折，应贴在亚克力板、玻璃或铝板上；微距场景建议买石英玻璃/陶瓷高精度标定板。
4. **对焦清晰、避免运动模糊**：拍标定图时固定手腕或用支架，确保角点锐利；**拍完后绝不能再拧动对焦环**。
5. **如何判断标定是否合格**：
   - 一般工业/桌面相机，RMS 重投影误差应 **$< 0.3\sim 0.5$ 像素**；
   - 主点 $(c_x, c_y)$ 应大致在 $(W/2, H/2)$ 附近，且 $f_x \approx f_y$；
   - 去畸变后，画面边缘原本弯曲的直线应明显拉直。

## 4. 这和视触觉传感器有什么关系？

给视触觉传感器里的微型相机做标定，有三个实际痛点需要提前注意：

1. **工作距离极短（微距标定）**：传感器内相机对焦在 10～40 mm 处，普通 A4 棋盘格根本放不进去或者完全失焦。必须使用**小尺寸微距标定板**（如方格边长 1 mm 或 2 mm 的陶瓷/玻璃板，或 ChArUco 板）。
2. **拆开标定 vs. 透过硅胶标定**：
   - **空气中标定**：拆下硅胶体，直接标定相机+镜头本身的内参 $K$ 和畸变。这适合作为光学仿真（如 Mitsuba）中相机的真实内参输入。
   - **装上硅胶后的折射影响**：实心透明硅胶折射率约 $n \approx 1.40\sim 1.43$（空气为 $1.0$），光线在空气—硅胶界面会发生折射，等效视场角和焦距都会改变。如果直接用于实物 3D 定位，必须在算法中显式建模折射界面，或在装配后的工作状态下做端到端标定。
3. **广角/鱼眼镜头切换模型**：如果实测用 `cv2.calibrateCamera` 边缘误差一直降不下来且视场角超过 $120^\circ$，应改用 `cv2.fisheye.calibrate`。

## 5. 自测

1. 一块打印有 8 行 × 11 列黑白方格的棋盘格，`BOARD_SIZE` 应该填多少？
2. 如果所有标定照片都把棋盘格完全正对相机（平行于像平面），只改变前后距离，标定会出现什么问题？
3. 为什么标定代码里在 `findChessboardCorners` 之后通常还要调用 `cornerSubPix`？
4. 如果 `SQUARE_SIZE_MM` 填错了（比如实际 2 mm 填成了 20 mm），会影响标定得到的内参 $K$ 吗？会影响外参 $t$ 吗？

<details>
<summary>点击查看参考答案</summary>

1. `(10, 7)`（列内角点数 = 11 - 1 = 10，行内角点数 = 8 - 1 = 7）。
2. 缺乏姿态变化导致约束方程退化，无法稳定区分焦距变化与深度变化，内参 $f_x, f_y$ 估计会极不稳定。
3. `findChessboardCorners` 只给出整像素或粗略角点位置，`cornerSubPix` 利用局部灰度梯度把角点精确定位到亚像素级（如 0.05 像素），能大幅降低重投影误差。
4. **不会影响内参 $K$ 和畸变系数**（因为它们是无量纲或像素单位，与世界尺度无关）；但**外参平移向量 $t$ 会整体放大 10 倍**（尺度错误）。

</details>

## 参考资料

- Zhang, Z. (2000), *A Flexible New Technique for Camera Calibration*, IEEE TPAMI.
- [OpenCV Tutorial: Camera Calibration](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html) —— 官方 Python 标定完整教程。
- [Calib.io: Camera Calibration Best Practices](https://calib.io/blogs/knowledge-base/calibration-best-practices) —— 标定板拍摄与精度排查指南。
