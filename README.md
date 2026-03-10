# 🎨 Ramp Texture Generator

一款轻量级 Unity 编辑器工具，用于创建和导出**渐变纹理（Ramp Texture）**，适用于卡通渲染、风格化光照以及任何依赖渐变贴图的着色工作流。

---

## ✨ 功能特性

- **多行渐变生成** — 定义多个渐变，每个渐变独立渲染为最终纹理中的一条水平色带
- **编辑器内实时预览** — 编辑渐变时即时查看渐变纹理的变化
- **材质预览** — 在工具窗口内直接将渐变贴图应用到指定材质上预览效果
- **多种导出格式** — 支持导出为 TGA、PNG 或 JPG
- **可配置的导入设置** — 导出前设置好 Wrap Mode 和 Filter Mode，工具将自动重新导入并应用
- **保存 / 加载配置** — 将渐变配置持久化为 `RampMapData` ScriptableObject 资产，随时复用
- **双语界面** — 支持 English 与 中文

---

## 📦 安装方式

### 方式 A — 手动复制文件

1. 将以下文件复制到 Unity 项目中任意 `Editor` 文件夹下（例如 `Assets/RampMapTools/Editor/`）：
   ```
   RampMapCreator.cs
   RampMapData.cs
   ```
2. Unity 导入后会自动编译脚本。

### 方式 B — git URL

通过 **Window → Package Manager → Add → Install package from git url 


`https://github.com/LewisZhao97/RampTexGenerator.git`

> **环境要求：** Unity 6000.0 或更高版本。

---

## 🚀 使用说明

### 打开工具

在 Unity 菜单栏中选择 **Tools → Ramp Map Tools → Create Ramp Texture**。

也可以在 Project 窗口中右键点击任意 `RampMapData` 资产，选择 **Create → Ramp Map Tools → Create from asset → Create Ramp Texture**，工具将自动加载该配置并打开。

---

### 创建渐变纹理

1. **设置尺寸** — 配置 *行宽*（每行的像素宽度）与 *行高*（每行色带的像素高度）。常见设置为 `行宽 = 256`，`行高 = 4`。
2. **添加渐变** — 点击渐变列表中的 **+** 按钮新增一行。每个渐变对应最终纹理中的一条水平色带。
3. **编辑渐变** — 点击任意渐变字段，打开 Unity 内置的渐变编辑器进行调整。
4. **预览** — 点击 **预览渐变** 按钮查看生成的纹理效果；调整 **预览宽度** 可缩放预览显示大小。
5. **材质预览** — 在 *预览材质* 字段中指定材质，然后点击 **从材质预览**，可在工具窗口内实时查看渐变对着色器的影响。

---

### 导出纹理

1. 填写**纹理名称**（无需填写后缀名）。
2. 选择**纹理格式**：TGA、PNG 或 JPG。
3. 设置 **环绕模式**（推荐 `Clamp`）与**过滤模式**（硬边卡通风格推荐 `Point`，柔和过渡推荐 `Bilinear`）。
4. 点击 **保存纹理**，选择项目 `Assets` 目录内的目标文件夹。
---

### 保存与加载配置

您可以将当前渐变配置保存为 **RampMapData** ScriptableObject 资产，便于日后复用。

| 操作 | 方式 |
|---|---|
| 保存配置 | 点击 **保存渐变纹理数据**，选择 `Assets` 内的存储位置 |
| 加载配置 | 点击 **导入渐变纹理数据**，选择已有的 `RampMapData` 资产 |
| 快速加载 | 在 Project 窗口中选中 `RampMapData` 资产，再打开工具窗口 |

也可以通过 **Assets → Create → Ramp Map Tools → Ramp Map Data** 直接创建 `RampMapData` 资产，并在 Inspector 中填写各字段。

---

## ❓ 常见问题

**Q：渐变行数有上限吗？**  
A：没有硬性限制。每添加一个渐变，纹理总高度增加 `RampMapHeight` 个像素。建议保持纹理总高度为 2 的幂次方（例如 4 行 × 4px = 16px 高度），以获得最佳性能。

**Q：卡通渲染渐变纹理推荐用什么分辨率？**  
A：行宽 256px 能满足大多数平滑过渡需求。硬边卡通风格（Cel Shading）用 32～64px 通常足够。行高一般设为 4px 即可。

**Q：纹理出现模糊或相邻行之间有颜色溢出？**  
A：请确认 **过滤模式** 设置为 `Point`，**环绕模式** 设置为 `Clamp`。双线性过滤（Bilinear）和 Repeat 环绕模式可能在行边界处产生采样瑕疵。

**Q：这个工具能在运行时（Runtime）使用吗？**  
A：不能。`RampMapCreator` 是 `EditorWindow`，依赖 `UnityEditor` API，仅限编辑器使用，打包时会被自动剥离。`RampMapData` 是 ScriptableObject，可以在运行时引用。

**Q：重新打开工具后渐变丢失了？**  
A：工具的渐变列表不会在 Unity 会话之间自动持久化。关闭工具窗口前，请使用 **保存渐变纹理数据** 保存当前配置。

**Q：如何在自定义 Shader 中使用渐变纹理？**  
A：将纹理保存后，在 Shader 中声明为 `sampler2D`。以光照渐变值（例如 `NdotL * 0.5 + 0.5`）作为 UV 的 X 坐标进行采样，以当前色带索引归一化后的值（范围 0, 1）作为 UV 的 Y 坐标。

---

## 📄 开源协议

MIT License，详见 [LICENSE](LICENSE)。