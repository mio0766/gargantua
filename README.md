# GARGANTUA · 广义相对论黑洞模拟器（Gemini 4 Neon High vs GPT-6.3 Sol Preview）

使用同一道「零外部依赖单文件 WebGL2（`GLSL 300 es`）实时光线步进黑洞模拟器」提示词生成的同题对比展示。

- **在线分屏对比入口（GitHub Pages）**：https://mio0766.github.io/gargantua/
- **左侧 · Gemini 4 Neon (High)**：https://mio0766.github.io/gargantua/v1.html
- **右侧 · GPT-6.3 Sol (Preview)**：https://mio0766.github.io/gargantua/v2.html
- **并排对比录屏（H.264 MP4）**：[gargantua_split_demo.mp4](./gargantua_split_demo.mp4)

## 实机对比维度

| 维度 | Gemini 4 Neon (High) (`v1.html`) | GPT-6.3 Sol (Preview) (`v2.html`) |
| --- | --- | --- |
| 测地线积分 | Velocity Verlet 积分 + IGN 抖动去条纹 | 各向同性 Schwarzschild 光学度规 208 步中点积分 |
| 黑体辐射 | 6 段连续色温梯度 + 4 层 3D FBM | Planck 物理辐射公式近似 + `g^4` 多普勒聚束 |
| 爱因斯坦环 | 全背景星场 + 银河星云随射线弯折畸变 | 星场星云 + 可切换`对齐远源`外圈强爱因斯坦环 |
| HDR 降级 | `RGBA16F` + 多尺度 Bloom + IMAX 耀斑，异常时单通道直出 | `RGBA16F` 失败时自动切换 `RGBM` (`RGBA8`) + `fenceSync` |
| 分辨率控制 | 手动 `0.40×–1.25×` 缩放 | 自动反馈`自适应分辨率`（目标 60 FPS） |
