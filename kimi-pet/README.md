<div align="center">

# 🔵 Kimi助手

**适配 [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 的高帧蓝球桌宠包 —— 32 位无损光晕与 18 套完整状态互动**

![platform](https://img.shields.io/badge/platform-dsh--Go%20v1.7.0%2B-E86F3A)
![fps](https://img.shields.io/badge/fps-25--30fps-2E7BD1)
![usage](https://img.shields.io/badge/usage-non--commercial-6E7681)
![status](https://img.shields.io/badge/status-active-4BC51D)

</div>

---

## ✨ 特性

- 🎨 **原味蓝球光晕** — 全程保留 32 位 RGBA 透明渐变与柔和外光晕，不做 256 色有损量化，亮 / 暗模式均清晰通透
- ⚡ **25–30fps 丝滑高帧** — 全部 18 组动画按高帧率重绘并做方阵纹理排布，告别低帧跳变感
- 🪟 **轻盈玻璃态输出** — `working` / `juggling` 采用半透明蓝白玻璃流光条 + 漂浮 `</>`，日常回复出字与工具调用衔接自然
- 🐾 **完整状态与手势互动** — 覆盖思考云、顶部悬吊单摆拖拽（30fps + 汗滴）、舒缓双跳绿勾完成、戳击果冻回弹、挠痒、生气、睡觉与漫步
- 🔧 **严格合规打包** — 符合 `dsh-Go v1.7.0` 静态 PNG 块、单图体积、显存上限与 Android Float32 裁切校验

## 🚀 使用

1. 下载本目录下的 **[`Kimi助手.zip`](Kimi助手.zip)**。
2. 打开 `dsh-Go` → **设置 → 宠物 → 点击「+ 导入」**，选择 `Kimi助手.zip`。
3. 在宠物列表中选中 **「Kimi助手」** 即可生效。

> **小贴士**
> - **覆盖更新后若动作暂未刷新**：彻底关闭并重启一次 `dsh-Go` 即可重新加载新图集。
> - **手机发热时若宠物变为静态图**：这是 `dsh-Go` 温控降级触发了减弱动效；前往 **设置 → 性能 → 界面动效** 手动关闭再开启一次（看到下方出现「效果跟随性能模式」），即可锁定开启动效。

## 🎭 动画一览

| 状态 / 交互 | 动作说明 |
|---|---|
| `idle` / `idle-look` | 柔和呼吸眨眼 / 偶发左右张望 |
| `thinking` | 蓝白思考云 + 柔和光晕呼吸（2.4s 循环） |
| `working` / `juggling` | 半透明蓝白玻璃态悬浮流光条 + 漂浮 `</>` 与星芒 |
| `attention` | 右上角绿色圆徽章 `✓` + 舒缓双跳后微笑停留（4.0s） |
| `drag`（拎起） | 顶部悬吊物理单摆 + `> <` 惊慌眼 + 双侧飞溅汗滴（30fps） |
| `tapLeft` / `tapRight` / `tickle` / `annoyed` | 果冻回弹戳击 / 开心双跳 / 挠痒痒晃动 / 鼓气青筋 |
| `notify` / `error` / `sweeping` / `carrying` | 橙色 `!` 提醒 / 红色 `!` 报错抖动 / 闪光清理 / 搬运礼盒 |
| `sleep` / `wake` / `roam` | 呼吸吐 `Z` 睡觉 / 伸懒腰睡醒 / 蹦跳漫步 |

## ⚖️ 版权与免责声明 / Disclaimer

- **非官方项目**：本项目由 `ayu-1122` 制作，为 **非官方同人二次创作**，与 **北京月之暗面科技有限公司（Moonshot AI / Kimi）** 无任何隶属、授权、赞助或官方合作关系。
- **权利归属**：“Kimi” 名称、相关商标及原形象视觉设计等知识产权均归 **北京月之暗面科技有限公司** 及相关权利人所有。
- **仅限个人非商业自用**：本目录内的宠物包（`Kimi助手.zip`）与图像素材 **仅供个人学习、交流及非商业用途自用**，禁止任何形式的商业使用、售卖、付费分发、广告宣传或造成官方关联误解的场景。
- **无开源再授权**：不对任何图像或宠物包素材授予 MIT / CC-BY 等允许商用或再分发的开源许可。
- **参考与致谢**：格式遵循 [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 宠物包规范；部分交互节奏参考了 `dsh-Go` 内置宠物与 [clawd-stickers](https://github.com/alwinecor/clawd-stickers)，**不包含任何第三方美术素材**。
- **撤下联系（Takedown）**：如原权利人认为本目录内容侵犯了您的合法权益，请直接通过 GitHub Issue 联系，作者将在收到通知后第一时间移除相关内容。
