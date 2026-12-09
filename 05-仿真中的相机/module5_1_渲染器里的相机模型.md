# 渲染器里的相机模型

## 学完这一节，你应该能够

1. 理解基于物理的渲染器（如 Mitsuba 3、Blender Cycles）中虚拟相机的核心组成：`sensor`、`film` 与 `sampler`。
2. 掌握 Mitsuba 3 的 `perspective` 与 `thinlens` 相机参数（`fov`、`fov_axis`、`principal_point_offset`、`to_world`、`aperture_radius`、`focus_distance`）。
3. 准确区分 **OpenCV 相机坐标系**与 **Mitsuba / Blender 相机坐标系**的轴向差异，避免画面上下颠倒或左右镜像。
4. 理解渲染器中 `near_clip` / `far_clip` 以及 `hdrfilm` 线性 Radiance 输出的意义。
5. 用 Python 代码验证 Mitsuba 风格的相机参数配置与 `look_at` 位姿矩阵构造。

## 1. 渲染器里的相机由哪三部分组成？

在真实相机里，光线经过镜头打在 CMOS 上；在路径追踪渲染器（以 Mitsuba 3 为例）中，光线通常是**从相机像素反向发射到场景中**。一个完整的虚拟相机（Sensor）由三个模块配合工作：

| 模块 | 在 Mitsuba 3 中的名称 | 对应真实世界概念 | 常见配置 |
| --- | --- | --- | --- |
| **投影光学模型** | `perspective` / `thinlens` | 理想针孔镜头 / 带光圈景深的薄透镜 | FOV、主点偏移、光圈半径、对焦距离 |
| **感光胶片（底片）** | `hdrfilm` | CMOS 芯片分辨率与线性像素响应 | 宽 `width`、高 `height`、像素重建滤波器 `rfilter` |
| **采样器** | `independent` / `stratified` | 蒙特卡洛光线采样数（控制渲染噪声） | `sample_count`（即 SPP） |

## 2. Mitsuba 3 相机参数详解

### 2.1 `perspective`（针孔透视相机）

这是光学仿真中最常用的无畸变、无限景深相机模型。关键参数如下：

- `fov`（度）与 `fov_axis`：视场角及其参考轴。**特别注意 `fov_axis` 默认值为 `"x"`（水平视场角 HFOV）**，也可设为 `"y"`、`"diagonal"`、`"smaller"` 或 `"larger"`。如果图像不是正方形，设错 `fov_axis` 会导致视野完全对不上！
- `principal_point_offset_x` / `principal_point_offset_y`：主点相对图像中心的归一化偏移量，用于精确复现真实相机标定出的偏心主点 $(c_x, c_y)$。
- `near_clip` / `far_clip`：近裁剪面与远裁剪面。**视触觉传感器中物体离相机往往只有几毫米**，如果使用米作单位，`near_clip` 必须设得足够小（如 `1e-4` m），否则靠近镜头的硅胶底面会被直接裁掉！
- `to_world`：相机坐标系到世界坐标系的 $4\times 4$ 变换矩阵（注意方向与 OpenCV 外参相反！）。

### 2.2 `thinlens`（薄透镜相机：模拟景深）

当需要研究**微距景深模糊**（如第 3.2 节讨论的锥形硅胶近端与远端同时对焦问题）时，可以将相机类型从 `perspective` 切换为 `thinlens`，额外增加两个参数：
- `aperture_radius`：光圈物理半径 $R_{\text{ap}} = \frac{f}{2N}$；
- `focus_distance`：对焦平面距离相机光心的距离 $d_{\text{focus}}$。

## 3. 最容易踩的坑：坐标系约定差异

把真实相机的位姿搬进仿真器，90% 的几何对不齐都源于**相机局部坐标轴约定不同**：

| 工具 / 标准 | 相机局部 $X$ 轴 | 相机局部 $Y$ 轴 | 相机局部 $Z$ 轴（光轴） | 手性 |
| --- | --- | --- | --- | --- |
| **OpenCV / ROS 光学系** | 向右 | **向下** | **向前**（指向场景） | 右手系 |
| **Blender / OpenGL** | 向右 | **向上** | **向后**（相机看向 $-Z$） | 右手系 |
| **Mitsuba 3（`perspective`）** | **向左** | **向上** | **向前**（相机看向 $+Z$） | 左手系（图像向右对应 $-X$） |

> **如何避免自己算晕？**
> 在 Mitsuba 3 中，尽量直接使用内置的 `ScalarTransform4f.look_at(origin=..., target=..., up=...)` 来指定相机位置 `origin`、观察目标点 `target` 和相机“头顶方向” `up`，并用一个简单的不对称测试物体（例如在世界坐标 $+X$ 放红色球、$+Y$ 放绿色球）渲染一张验证图，一眼确认画面左右和上下方向是否与预期完全一致！

## 4. `hdrfilm` 与线性光强输出

Mitsuba 3 的 `hdrfilm` 默认输出 **32-bit 浮点线性 Radiance**（通常保存为 `.exr` 文件），没有经过 8-bit 截断和 Gamma 压缩：
- **做定量分析**（如比较不同硅胶涂层反射率、计算 $\Delta I$ 和信噪比、训练 RGB→法线网络）时，**直接在浮点线性空间读取数据**最准确；
- **保存为 PNG 给人类看**时，再做曝光缩放和 `linear_to_srgb` 映射（或调用 `mi.util.write_bitmap` 自动转为 sRGB）。

## 5. 代码示例：Mitsuba 3 相机字典配置模板

下面的 Python 片段展示了在 Mitsuba 3 中配置一个针对近距离视触觉场景的 `perspective` 相机（单位：米），以及切换到 `thinlens` 模拟景深的方式。

```python
# 需要安装 mitsuba（pip install mitsuba）；也可仅作为配置结构参考
def build_mitsuba_camera_dict(
    width=640,
    height=480,
    hfov_deg=70.0,
    origin=(0.0, 0.0, -0.020),   # 相机位于硅胶底面下方 20 mm 处 (单位: m)
    target=(0.0, 0.0, 0.010),    # 朝向硅胶内部 +Z 方向
    up=(0.0, 1.0, 0.0),          # 图像上方指向世界 +Y
    spp=128,
    use_thinlens=False,
    aperture_radius_m=0.0005,
    focus_distance_m=0.025,
):
    sensor = {
        "type": "thinlens" if use_thinlens else "perspective",
        "fov": hfov_deg,
        "fov_axis": "x",
        "near_clip": 1e-4,       # 0.1 mm，避免微距裁剪
        "far_clip": 10.0,
        "to_world": {
            "type": "look_at",
            "origin": list(origin),
            "target": list(target),
            "up": list(up),
        },
        "sampler": {
            "type": "independent",
            "sample_count": spp,
        },
        "film": {
            "type": "hdrfilm",
            "width": width,
            "height": height,
            "pixel_format": "rgb",
            "rfilter": {"type": "box"},  # 简单像素盒滤波，也可改用 gaussian
        },
    }
    if use_thinlens:
        sensor["aperture_radius"] = aperture_radius_m
        sensor["focus_distance"] = focus_distance_m
    return sensor


if __name__ == "__main__":
    import pprint
    pprint.pprint(build_mitsuba_camera_dict(use_thinlens=True))
```

## 6. 这和视触觉传感器有什么关系？

1. **单位与裁剪面一致性**：CAD 导出 STL/OBJ 网格时常见单位是毫米（mm），而物理渲染器中光学吸收系数 $\sigma_a$ 和散射系数 $\sigma_s$ 通常以 $\text{m}^{-1}$ 或 $\text{mm}^{-1}$ 给出。相机位置 `origin`、`near_clip`、`focus_distance` 必须与网格和介质使用**完全统一的物理单位**。
2. **介质（Medium）归属**：如果真实相机镜头直接贴合或浸没在透明介质中，需要正确设置相机所在的 `medium`；如果相机与硅胶底面之间存在空气间隙，则相机外部处于空气（真空/默认介质）中，光线先穿过空气—硅胶底面再进入硅胶内部。
3. **像素滤波器的选择**：`rfilter` 设为 `box` 或 `gaussian` 会影响渲染图像的锐度和抗锯齿效果；在评估接触边缘细节时，应保持不同对比实验的 `rfilter` 和 `spp` 一致。

## 7. 自测

1. 在 Mitsuba 3 中，一个 $1280\times 720$ 的 `perspective` 相机只设置了 `"fov": 90`，没有写 `fov_axis`，请问这 $90^\circ$ 是水平、垂直还是对角线视场角？
2. 为什么在微距视触觉仿真（相机距物体仅 10 mm，场景单位为米）中，默认的 `near_clip` 可能导致画面出现一个黑洞或整个硅胶底面消失？
3. OpenCV 相机外参矩阵 $[R \mid t]$ 变换的是“世界→相机”，还是“相机→世界”？Mitsuba 的 `to_world` 呢？
4. 如果想在仿真中研究光圈大小对锥形硅胶近端与远端清晰度的影响，应该用 `perspective` 还是 `thinlens`？

<details>
<summary>点击查看参考答案</summary>

1. 默认 `fov_axis = "x"`，因此是**水平视场角（HFOV）**。
2. 如果 `near_clip` 设得比相机到硅胶底面的距离还大（例如 `near_clip = 0.02` m 而底面在 `0.01` m 处），底面会被近裁剪面直接截断不参与渲染。
3. OpenCV 的 $[R \mid t]$ 是**世界 → 相机**（$T_{c\leftarrow w}$）；Mitsuba 的 `to_world` 是**相机 → 世界**（$T_{w\leftarrow c}$），两者互逆且还需处理局部坐标轴方向差异。
4. 应该用 `thinlens`，并设置对应的 `aperture_radius` 与 `focus_distance`。

</details>

## 参考资料

- [Mitsuba 3 Documentation: Sensors (`perspective` & `thinlens`)](https://mitsuba.readthedocs.io/en/stable/src/generated/plugins_sensors.html) —— Mitsuba 3 相机插件官方参数规范。
- [Blender Manual: Camera Settings](https://docs.blender.org/manual/en/latest/render/cameras.html) —— Blender 相机焦距、传感器尺寸与裁剪面说明。
