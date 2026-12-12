<p align="center">
  <img src="assets/cover.png" width="100%" alt="Kimi助手 · dsh-Go 状态宠物 · 19 组动作，1,063 帧，透明图集">
</p>

<p align="center">
  <a href="#安装与更新">安装与更新</a>　·　
  <a href="#19-个动作">动作图鉴</a>　·　
  <a href="#文件与兼容性">文件与兼容性</a>　·　
  <a href="#常见问题">常见问题</a>　·　
  <a href="../README.md#扩展目录">返回扩展目录</a>
</p>

**Kimi助手** 是一款适用于 [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 的非官方状态宠物。它在对话页的输入框旁显示任务进度，也会回应轻触、连点和拖动。所有动画使用透明 PNG 图集，在深浅背景上都能保留球体边缘的柔光。

[![Kimi助手动态预览，依次为顶泡泡、工作、多任务、出错和待处理](assets/featured.gif)](#19-个动作)

<p align="center">
  <a href="https://raw.githubusercontent.com/ayu-1122/dsh-go/main/kimi-pet/Kimi%E5%8A%A9%E6%89%8B.zip"><img src="assets/download.png" width="220" alt="下载 Kimi助手.zip"></a>
  <br>
  <sub>ZIP　·　12.6 MiB　·　个人非商业使用</sub>
</p>

## 安装与更新

1. **下载宠物包**　将 [Kimi助手.zip](https://raw.githubusercontent.com/ayu-1122/dsh-go/main/kimi-pet/Kimi%E5%8A%A9%E6%89%8B.zip) 保存到设备，保留 ZIP 原样。
2. **导入 dsh-Go**　进入 **设置 → 宠物**，点宠物列表最后一格的 **导入**，选择刚下载的文件。
3. **启用并体验**　选中 **Kimi助手**，回到对话页。分别轻点蓝球的左右两侧，试试回弹和爱心两种反应。

> [!TIP]
> 旧版用户可以直接导入新版。两版沿用同一个宠物 ID，无需先删除。下次输出回复时，如果蓝球开始操作左侧的笔记本电脑，说明更新已生效。

## 19 个动作

**7 组任务反馈**　·　**5 组触摸互动**　·　**6 组日常动作**　·　**1 组预留动画**

[![19 组动画对照图，从左到右展示蓝球的待机、触摸、任务进度与提醒动作](assets/actions.webp)](https://raw.githubusercontent.com/ayu-1122/dsh-go/main/kimi-pet/assets/actions.webp)

### 任务反馈

**绿色消息框** 表示还有操作等你确认，或有问题等你回答。**绿勾** 表示这一轮已经完成，可以查看结果。看到蓝球捂住脸时，请回到对应对话查看错误提示。

| 动作 | 触发场景 | 画面提示 |
| --- | --- | --- |
| 思考 | 等待模型响应 | 头顶的三个圆点依次跳动 |
| 工作 | 输出回复或调用工具 | 面向左侧的笔记本，双手交替敲键盘 |
| 多任务 | 子代理运行中 | 在两块屏幕间切换视线 |
| 清扫 | 压缩对话上下文 | 握住扫帚，沿地面左右清扫 |
| 待处理 | 等你确认操作或回答问题 | 挥手示意，弹出带未读角标的绿色消息框 |
| 完成 | 一轮任务完成 | 绿勾亮起，蓝球笑着跳起，身边落下彩纸 |
| 出错 | 一轮任务执行失败 | 先捂住脸，再放下一只手偷偷看 |

### 触摸互动

以下手势适用于对话页。悬浮窗的操作方式见 [dsh-Go 宠物使用指南](https://github.com/ccch1mneyyy/dsh-Go/blob/main/docs/guide/zh/06-pets.md)。

| 手势 | 蓝球的反应 |
| --- | --- |
| 轻点左脸 | 微微压扁，再弹回圆形 |
| 轻点右脸 | 眯眼微笑，两侧飘出爱心 |
| 1.1 秒内连点三下 | 触发挠痒动作，蓝球笑起来，身边浮起音符 |
| 1.1 秒内连点六下 | 皱起眉头，冒出红色的生气符号 |
| 按住拖动 | 眯起眼睛，跟随手指轻轻晃动 |

### 日常与预留动作

- **待机、张望、顶泡泡**　平时轻轻呼吸、眨眼。空闲时偶尔左右张望，或顶起一颗也会做表情的小泡泡。
- **漫游、睡觉、醒来**　蓝球会在对话页走动，闲久了就打盹。轻触它或收到新事件时，它会伸个懒腰醒来。
- **搬运**　蓝球抱着纸箱，两侧冒汗。这组动画已打包，上游目前将它列为预留动作，可在上方图鉴中查看。

## 文件与兼容性

适用于支持原生宠物包导入的 dsh-Go 版本。图鉴会循环播放所有动作，应用中的实际触发条件由客户端决定。

<details>
<summary><strong>查看动画规格、格式校验和 SHA-256</strong></summary>

| 项目 | 发布包信息 |
| --- | --- |
| 文件 | `Kimi助手.zip` · 13,234,072 字节 |
| 宠物 ID | `kimi-assistant-v3` |
| 原生格式 | Schema 1，压缩包顶层包含 `pack.json` 和 19 张 PNG 图集 |
| 图像 | 144 × 144 逻辑画布，32 位 RGBA，每通道 8 位 |
| 动画 | 1,063 帧，每帧 30–40 毫秒 |
| 校验 | 通过上游 `pet_pack_check.py` 的标准检查和 `--compat-reactions` 兼容检查 |

下载文件的 SHA-256 应与下方一致。

```text
40b02234a8d85ce54ec8a87eee928e7dbfa6578b890e3fe3f89536f9f420e3dd
```

参考 [宠物包规范](https://github.com/ccch1mneyyy/dsh-Go/blob/main/docs/pets/README.md) · [状态与事件](https://github.com/ccch1mneyyy/dsh-Go/blob/main/docs/pets/README.md#5-状态与事件) · [对话页手势定义](https://github.com/ccch1mneyyy/dsh-Go/blob/main/app/lib/ui/pets/pet_stage.dart)

</details>

## 常见问题

<details>
<summary><strong>导入时提示缺少 pack.json，怎么办？</strong></summary>

GitHub 的 <strong>Code → Download ZIP</strong> 会打包整个仓库。请单独下载页面顶部的 <strong>Kimi助手.zip</strong>，直接导入该文件。

</details>

<details>
<summary><strong>为什么没看到顶泡泡？</strong></summary>

顶泡泡和张望都是随机待机动作。让蓝球空闲一会儿，或在上方图鉴中直接查看。

</details>

如果问题仍未解决，请到 [Issues](https://github.com/ayu-1122/dsh-go/issues) 提供 dsh-Go 版本、设备系统和报错文字。附图前请遮住对话内容和个人信息。

## 使用范围与致谢

由 [ayu-1122](https://github.com/ayu-1122) 制作的非官方同人作品，与 dsh-Go 及北京月之暗面科技有限公司（Moonshot AI / Kimi）无隶属、授权、赞助或合作关系。Kimi 名称、商标与原形象的权利归各自权利人所有。

宠物包及图像素材仅供个人学习、交流和非商业自用。禁止商用、售卖、付费分发、广告宣传或暗示官方合作。未授予 MIT、CC BY 等允许商用或再分发的许可。

包格式参考 [dsh-Go 宠物包作者指南](https://github.com/ccch1mneyyy/dsh-Go/blob/main/docs/pets/README.md)，部分互动节奏参考 dsh-Go 内置宠物和 [clawd-stickers](https://github.com/alwinecor/clawd-stickers)。如权利人认为内容侵权，请通过 [Issues](https://github.com/ayu-1122/dsh-go/issues) 联系，作者将在收到通知后第一时间移除相关内容。
