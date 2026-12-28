# Photo Line Art

把任意照片改画成极简单线条插画：先拆解照片、分出主次，再用最少的长线重组，保留大面积留白。

A skill that redraws any photo as a minimal continuous line drawing, with a clear focal point and generous white space.

| 原照片 | 结果 |
|---|---|
| <img src="assets/examples/canyon-river-photo.jpg" width="360"> | <img src="assets/examples/canyon-river-line.jpg" width="360"> |
| <img src="assets/examples/bus-street-photo.jpg" width="360"> | <img src="assets/examples/bus-street-line.jpg" width="360"> |

## 安装

### Claude（网页版、桌面版、手机 app）

1. 在本仓库页面点 **Code → Download ZIP**，下载压缩包，不用解压
2. 在 Claude 的设置里找到 Skills，上传这个 zip
3. 新开一个对话，上传照片并说"把这张照片变成单线条插画"

Skills 的设置位置和可用范围，以 [Claude 帮助中心](https://support.claude.com) 的说明为准。

### Claude Code

把整个文件夹复制到个人 skills 目录：

```bash
git clone https://github.com/Vivi992021/photo-line-art.git ~/.claude/skills/photo-line-art
```

只想在某个项目里用，就放到该项目的 `.claude/skills/photo-line-art/`。

### Codex

```bash
git clone https://github.com/Vivi992021/photo-line-art.git ~/.codex/skills/photo-line-art
```

### 其他工具：只用提示词

不支持 skill 的平台也能用。打开 `references/line-art-prompt.en.md`（或中文版），填好模板里的括号，然后把三样东西一起发给生图工具：

1. 原照片
2. 一张风格参考图（从 `assets/examples/` 里按题材选线条图，选法见 SKILL.md）
3. 填好的提示词

## 为什么要附风格参考图

同一份提示词，在不同平台的效果可能差别很大。生图模型对"连续线条""一笔画"这类词各有理解，文字只能把结果往某个方向推一点。附一张参考图，是让不同模型的画风接近的最有效办法。

## 平台测试记录

| 平台 | 优点 | 已知问题 | 状态 |
|---|---|---|---|
| Gemini | 线条连续、流畅 | 容易保留过多内容，画得太满 | 测试较多，风景和街景效果稳定 |
| ChatGPT | 取舍好，留白充足 | 线条容易短碎、断开，颜色偏灰 | 仅测过花束，未附参考图 |

以上基于 2026 年 12 月的测试，平台更新后可能变化。

## 文件结构

```text
photo-line-art/
├── SKILL.md                          流程、限制条款、参考图选择、检查表
├── README.md                         本说明
├── LICENSE                           授权（CC BY-NC 4.0）
├── CHANGELOG.md                      更新记录
├── references/
│   ├── line-art-prompt.en.md         提示词模板（默认）、可替换句、修正句
│   ├── line-art-prompt.zh.md         中文版
│   ├── subject-rules.md              各题材规则、构图比例
│   └── counter-examples.md           反例说明
└── assets/
    ├── LICENSE-images.md             图片来源说明
    ├── examples/                     原照片与结果对照（5 组），线条图兼作风格参考
    └── counter-examples/             反例（4 组）
```

## 授权

© 2026 ViC。本仓库全部内容（文字、提示词、文档和图片）采用 [CC BY-NC 4.0](LICENSE) 授权：

- 可以分享、修改，用于个人学习、研究和其他非商业用途
- 需署名 ViC 并附上本仓库链接
- **不可商用**。如需商业授权，请先通过 GitHub 联系作者

原照片均由作者本人拍摄，见 [图片说明](assets/LICENSE-images.md)。

## 反馈

欢迎在 Issues 里提交测试结果，尤其是不同平台、不同题材的效果。请附上原照片、结果图和使用的平台。

## 维护

- 改规则时，中英文提示词同步修改
- 新增示例前，先用检查表确认它不违反限制条款
- 新题材有合格结果后，加入 `assets/examples/` 并更新 SKILL.md 的风格参考图表
- 新的平台测试结果更新到上方的平台测试记录表
