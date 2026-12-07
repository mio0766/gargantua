# GARGANTUA · 广义相对论黑洞实时模拟器（双版本对比）

完全零外部依赖的 WebGL2（`GLSL 300 es`）实时光线步进（Raymarching）黑洞模拟器合集，致敬电影《星际穿越》。

- **在线对比入口（GitHub Pages）**：https://mio0766.github.io/gargantua/
- **V1（测地线 + IMAX 横向耀斑）**：https://mio0766.github.io/gargantua/v1.html
- **V2（各向同性度规 + 自适应 60FPS）**：https://mio0766.github.io/gargantua/v2.html
- **V1 演示录屏**：[gargantua_demo.webm](./gargantua_demo.webm)

## 双版本对比说明

| 维度 | V1 (`v1.html`) | V2 (`v2.html`) |
| --- | --- | --- |
| 测地线积分 | Velocity Verlet 积分 + IGN 抖动去条纹 | 各向同性 Schwarzschild 光学度规 208 步中点积分 |
| 黑体辐射 | 6 段连续色温梯度 + 4 层 3D FBM | Planck 物理辐射公式近似 + `g^4` 多普勒聚束 |
| 爱因斯坦环 | 全背景星场 + 银河星云随射线弯折畸变 | 星场星云 + 可切换`对齐远源`外圈强爱因斯坦环 |
| HDR 降级 | `RGBA16F` + 多尺度 Bloom + IMAX 耀斑，异常时单通道直出 | `RGBA16F` 失败时自动切换 `RGBM` (`RGBA8`) + `fenceSync` |
| 分辨率控制 | 手动 `0.40×–1.25×` 缩放 | 自动反馈`自适应分辨率`（目标 60 FPS） |
