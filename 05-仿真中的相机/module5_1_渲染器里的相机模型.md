# 渲染器里的相机模型

> **读前放松一下**：做视触觉仿真（比如用 Mitsuba 3 或 Blender）时，我们要在电脑里放一台“虚拟相机”去拍虚拟的硅胶。虚拟相机和真实相机原理完全一样，只是名字换成了代码里的参数。这一节就帮你把渲染器里最容易踩的 3 个坑（`fov_axis`、`near_clip`、坐标系翻转）一次性排干净！

## 学完这一节，你应该能够

1. 看懂 Mitsuba 3 虚拟相机里的三大部件：`perspective`/`thinlens`（镜头）、`hdrfilm`（底片）、`sampler`（采样数）。
2. 分清 `perspective`（全清晰针孔）和 `thinlens`（带真实景深模糊的透镜）什么时候该用哪一个。
3. 避开视触觉仿真最容易翻车的 3 个坑：**FOV 轴选错、近裁剪面把硅胶切没了、不同软件坐标轴朝向相反**。
4. 直接套用一份干净的 Mitsuba 3 相机配置模板。

---

## 1. 渲染器里的虚拟相机，其实就是“三件套”

在物理渲染器（以 Mitsuba 3 为例）里，光线是从相机像素“倒着射出去”找光源的。一台虚拟相机由三个部件组成，刚好对应真实相机的三大块：

| 渲染器模块 | 对应真实相机 | 干什么用的？ |
| --- | --- | --- |
| **镜头（`perspective` / `thinlens`）** | 镜头 | 决定视野有多宽（`fov`）、摆在哪朝哪看（`to_world`）、有没有景深模糊 |
| **底片（`hdrfilm`）** | CMOS 芯片 | 决定照片分辨率（`width × height`），输出**线性物理光强**（不带 Gamma 压缩） |
| **采样器（`sampler`）** | 曝光收集光子 | 决定每个像素射出多少条光线（`sample_count`，简称 **SPP**）。SPP 越高，画面越干净、渲染越慢 |

### `perspective` vs. `thinlens` 怎么选？

- **`perspective`（理想针孔）**：**默认首选！**不管远近全都清晰，没有畸变，算得最快。适合前期探索硅胶形状、涂层反射率和 LED 颜色分布。
- **`thinlens`（薄透镜）**：专门用来模拟**微距景深虚化**。多填两个数——光圈半径 `aperture_radius` 和对焦距离 `focus_distance`，就能直观看到圆锥近端和远端会不会同时失焦。

---

## 2. 视触觉仿真最容易踩的 3 个大坑

### 大坑 ①：`fov_axis` 没看清，视野宽窄全错！

在 Mitsuba 3 里，你写 `"fov": 70`，它默认指的是 **水平视场角（`fov_axis = "x"`）**。
- 如果你从某篇论文或 Blender 里抄来了一个**垂直视场角**或者**对角线视场角**，直接填进去却没改 `fov_axis`，渲染出来的硅胶大小就会完全不对！
- **好习惯**：永远显式把 `"fov_axis": "x"`（或 `"y"` / `"diagonal"`）写出来，绝不靠猜。

### 大坑 ②：`near_clip`（近裁剪面）太大，把硅胶底面切黑了！

渲染器为了不画太近的杂物，有个“近裁剪面” `near_clip`——离相机比这个距离还近的东西，**直接当透明切掉不渲染！**
- 普通渲染房间场景时，`near_clip` 设成 `0.1` 米（10 厘米）很正常；
- 但在视触觉传感器里，硅胶底面离相机可能只有 **`5 毫米`（`0.005` 米）**！如果你忘了改 `near_clip`，整个硅胶底面会被一刀切掉，画面中间直接黑一大块！
- **好习惯**：场景用米作单位时，把 `near_clip` 设成 `1e-4`（0.1 毫米）。

### 大坑 ③：OpenCV、Blender、Mitsuba 三家坐标轴方向不一样！

三个软件里，相机自己的“右、上、前”方向各定各的：

| 软件 | 相机正前方（看的方向） | 照片上方 | 照片右方 |
| --- | --- | --- | --- |
| **OpenCV** | $+Z$ | $-Y$（$Y$ 向下） | $+X$ |
| **Blender / OpenGL** | **$-Z$** | $+Y$ | $+X$ |
| **Mitsuba 3** | $+Z$ | $+Y$ | **$-X$**（$X$ 向左） |

**千万别自己拿脑子硬算旋转矩阵！** 在 Mitsuba 3 里，最不容易出错的摆相机办法是直接用 **`look_at`**，用人话告诉它三件事：
1. `origin`：相机放在哪？（比如 `[0, 0, -0.02]`，在硅胶底面下方 20 mm）
2. `target`：镜头盯着哪个点看？（比如 `[0, 0, 0.01]`，往硅胶里面看）
3. `up`：照片的“正上方”指向世界哪个方向？（比如 `[0, 1, 0]`）

> **一招验明正身**：在世界坐标的 $+X$ 方向放一颗小红球、$+Y$ 方向放一颗小绿球，渲染一张图看一眼——如果小红球在画面右边、小绿球在画面上边，说明坐标系 100% 没翻反！

---

## 3. 一份直接能抄的 Mitsuba 3 相机配置模板

```python
def make_vbts_camera(
    width=640,
    height=480,
    hfov_deg=70.0,
    origin=(0.0, 0.0, -0.020),  # 相机位置 (米)：硅胶底面下方 20 mm
    target=(0.0, 0.0, 0.010),   # 观察目标 (米)：朝向硅胶内部
    up=(0.0, 1.0, 0.0),         # 画面上方朝向世界 +Y
    spp=128,                    # 每像素采样光线数
    use_thinlens=False,         # True 则开启微距景深模拟
    aperture_radius_m=0.0005,   # 光圈半径 0.5 mm
    focus_distance_m=0.025,     # 对焦距离 25 mm
):
    cam = {
        "type": "thinlens" if use_thinlens else "perspective",
        "fov": hfov_deg,
        "fov_axis": "x",        # 明确指定是水平视场角！
        "near_clip": 1e-4,      # 0.1 mm，防止把近处的硅胶底面切掉！
        "far_clip": 10.0,
        "to_world": {
            "type": "look_at",
            "origin": list(origin),
            "target": list(target),
            "up": list(up),
        },
        "sampler": {"type": "independent", "sample_count": spp},
        "film": {
            "type": "hdrfilm",  # 输出物理线性浮点图，无 Gamma 失真
            "width": width,
            "height": height,
            "pixel_format": "rgb",
        },
    }
    if use_thinlens:
        cam["aperture_radius"] = aperture_radius_m
        cam["focus_distance"] = focus_distance_m
    return cam
```

---

## 4. 3 道小测试

1. 你的硅胶底面离相机只有 `8 mm`（`0.008 m`），渲染出来的图一片黑，把 `near_clip` 从 `0.02` 改成 `0.0001` 后画面立刻出现了，这是为什么？
2. 渲染出来的 `hdrfilm` 浮点图，是线性物理光强还是经过 Gamma 压缩的 sRGB？
3. 如果你想在仿真里验证“把光圈从 F2.0 缩小到 F4.0，圆锥顶部是不是变清楚了”，应该用 `perspective` 还是 `thinlens`？

<details>
<summary>点击查看参考答案</summary>

1. 因为原来 `near_clip = 0.02 m`（20 mm）比硅胶底面的距离（8 mm）还大，近裁剪面把硅胶底面直接切掉了。
2. 是**线性物理光强**（适合直接做定量计算和差值对比；存成 PNG 给肉眼看时才需要转 sRGB）。
3. 必须用 **`thinlens`**，因为 `perspective` 是理想针孔，永远无限清晰，没有光圈和景深概念。

</details>
