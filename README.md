<div align="center">

# Doro · Live2D 角色扩展包 (`doro-live2d-pkg`)

**3D 黏土质感 · 50 层精细拆件 · 真球面九轴转头 · 18 套表情 · 14 套动作 · 3 件橘子道具**

**[立即在 LangCore Live2D Studio 试玩（跟踪 main）](https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Ronronner202/doro-live2d-pkg)**　·　**[锁定 v1.2.0 版本打开](https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Ronronner202/doro-live2d-pkg@v1.2.0)**　·　**[国内站打开](https://live2d.misakamikoto.tech/?pkg=Ronronner202/doro-live2d-pkg)**

<p align="center">
  <img src="./docs/doro-preview.png" alt="Doro 3D 黏土精模正面预览" width="38%" />
  <img src="./docs/expressions-preview.png" alt="Doro 9 套专属表情预览" width="54%" />
</p>

`LangCore Package Schema v1`　`Rig Schema v2`　`50 Layers`　`9-Axis 3D Head Turn`　`CC BY-NC-ND 4.0 (Non-Commercial Fan-Art)`

</div>

---

## 简介

本仓库是面向 **[LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio)** 去中心化扩展包协议（`?pkg=owner/repo`）制作的独立 **Doro** Live2D 角色包，**不包含任何 Studio 源码或第三方内置角色素材**，打开上方链接即可免部署在浏览器中加载并与摄像头面捕联动。

### 核心特性

- **50 层原生透明拆件（`1200×1600`）**：完整果冻眼（眼白 Stencil 蒙版、虹膜、双层高光、星星眼、爱心眼、上下睫毛、闭眼）、全表情兼容 AIUEO 口型（含经典 `ω` 嘴、嘟嘴、吐舌、自动让位张嘴的委屈波浪嘴与清晰上排牙）、弹性玫瑰发髻、C2 连续无痕肩颈与前置羽化无缝双臂。
- **3 件可自由开关橘子道具（`props`，默认关闭保持干净待机）**：
  - `🍊 右手橘子袋` / `🍊 左手橘子袋`：透明塑料袋 + 3D 黏土橘子堆，采用原生 **`grip` 摆锤物理** 挂在左右手掌尖，随摆臂与跳跃自然垂坠晃动！
  - `🍊 头顶小橘子`：圆润 3D 小橘子配双绿叶，接入独立 3D 九轴变形器紧贴头顶随转头同步透视！
- **真 3D 球面九轴转头（`head9Axis` + `extended`）**：内置 10 组 3D 球面网格变形器与实时方向光阴影（刘海投影、后发投影、暖灰紫下颌投影、躯干微转），全方向转头立体饱满、发缝零白边、颈部与双臂大幅运动零缝隙。
- **18 套表情预设**：8 套工作台标准内置表情 + 10 套 Doro 专属定制表情（`委屈哭哭`、`俏皮吐舌`、`心动爱心`、`欧皇闪耀`、`气鼓鼓`、`流汗无语`、`晕头转向`、`呆滞放空`、`阴沉黑化`、`墨镜大佬`），全部兼容 `闭 / A / I / U / E / O` 口型与面捕口型联动。
- **14 套零代码声明式招牌动作 + 3 套粉彩舞台主题**（随 `?pkg=` 自动加载，无需沙箱授权弹窗，在工作台「扩展中心」面板一键播放）：
  - 循环动作：`💃 Doro 快乐摇摆`、`🎉 原地蹦跶欢呼`、`😳 害羞扭捏贴贴`、`💤 犯困打瞌睡`、`🌀 3D 九轴全景展示`、`✨ 开心摇摆转圈`、`😛 卖萌吐舌摇`、`🥺 委屈抽泣晃`、`🍊 橘子丰收舞`
  - 单次互动：`👋 挥手打招呼`、`👀 凑近贴贴盯`、`👍 疯狂点头赞同`、`🙅 拼命摇头拒绝`、`💢 气鼓鼓跺脚`
  - 舞台主题：`樱花奶霜`、`丁香梦境`、`橘子晚霞`
- **5 语言文案支持**：`简体中文` / `繁體中文` / `English` / `日本語` / `한국어`。

## 目录结构

```text
doro-live2d-pkg/
├── langcore.json                 # 去中心化扩展包清单 (schema: 1)
├── LICENSE.md                    # 非商业同人声明与 CC BY-NC-ND 4.0 许可
├── README.md                     # 项目说明、试玩入口与合规声明
├── CHANGELOG.md                  # 版本变更记录 (Keep a Changelog)
├── CONTRIBUTING.md               # 分支、提交与 SemVer 版本规范
├── characters/
│   └── doro/
│       ├── pack.json             # 角色配置、3D 渲染参数、10 套专属表情与 5 语 i18n
│       ├── rig.json              # schema v2 骨骼、网格与 9 组 3D 九轴变形器
│       ├── avatar.png            # 512×512 角色头像
│       ├── LICENSE.md            # 角色包独立许可说明
│       └── parts/                # 47 张原生透明 RGBA 部件 PNG (全 ASCII 命名)
└── plugins/
    └── doro-motions/
        └── plugin.json           # 10 套 Doro 招牌动作时间轴 + 3 套粉彩舞台主题
```

## 使用方式

### 1. 在线免部署加载（推荐）

- **跟踪最新 `main` 分支**：
  `https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Ronronner202/doro-live2d-pkg`
- **锁定不可变发行版本（`v1.2.0`）**：
  `https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Ronronner202/doro-live2d-pkg@v1.2.0`
- **国内站访问**：
  `https://live2d.misakamikoto.tech/?pkg=Ronronner202/doro-live2d-pkg`

### 2. 本地 Studio 测试

在已克隆的 [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 中启动开发服务（`pnpm run dev`），访问：

```text
http://127.0.0.1:5179/?pkg=Ronronner202/doro-live2d-pkg
```

## 原作者规范、版权与免责声明

1. **非商业同人衍生声明**：**Doro** 为社区知名同人/梗图衍生形象（灵感源自《胜利女神：妮姬》桃乐丝 / Dorothy）。本角色包为非官方个人非商业同人作品，仅供个人学习、测试与非商业交流展示，**严禁用于任何商业用途、商业推广、付费产品或周边售卖**；一切原作版权与商标权归原权利人所有。
2. **第三方扩展包独立托管声明**：本仓库由 [@Ronronner202](https://github.com/Ronronner202) 独立托管和维护，不属于 [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) 官方内置胶囊角色；本仓库仅包含角色美术图层与绑定清单，不含任何 Studio 程序源码或其他角色的内置素材。
3. **素材授权与上游致谢**：
   - 本仓库自制拆分层 PNG、头像与绑定配置在遵循上述非商业同人前提下，采用 **[CC BY-NC-ND 4.0](./LICENSE.md)**（署名-非商业性使用-禁止演绎，商业推广及其他商用须事先取得相关权利人书面授权）。
   - 渲染与交互运行环境致谢 **[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)** 与 **`banana-live2d-player`**（原项目程序源码采用 GNU AGPL-3.0-only）。
