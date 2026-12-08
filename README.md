# xhs-benchmark-psychology

一个用于小红书账号和竞品对标分析的 Agent Skill。它把两套方法结合起来：

- `STOP → STAY → FEEL → FINISH → SEND`：分析单条内容如何获得注意、留存、情感连接、完播与分享。
- 八种 Brand Psychology 机制：解释账号如何形成长期记忆、信任、喜欢、认同与参与。

最终输出不是“照抄哪个标题”，而是可迁移、可验证的内容实验。

## 核心能力

- 分析 1-5 个小红书账号或笔记样本。
- 为可访问的公开帖子生成逐篇数据表，记录发布时间、视频或图文、视频时长、原标题、点赞、评论、收藏及可见分享数。
- 正式分析结束后导出 `对标博主 - 小红书 - {账号名称}.md`，可放入 Obsidian。
- 统一口径比较竞品与对标账号。
- 识别内容在五阶段中的强项与断点。
- 识别负面偏差、框架、光环、劳动错觉、出丑、隔离、群体内偏差和宜家效应。
- 区分可见证据、合理推断与未知后台数据。
- 将对标机制改写为符合用户定位的最小内容实验。

## 安装

```bash
git clone https://github.com/judychiu613/xhs-benchmark-psychology.git
cp -R xhs-benchmark-psychology ~/.codex/skills/
```

重新开始一轮对话后使用：

```text
请用 $xhs-benchmark-psychology 分析这 3 个小红书账号：
<账号链接>

重点比较 STOP-STAY-FEEL-FINISH-SEND，以及它们使用的 Brand Psychology 机制。
```

## 仓库结构

```text
xhs-benchmark-psychology/
├── SKILL.md
├── agents/openai.yaml
└── references/
    ├── brand-psychology.md
    ├── evidence.md
    └── five-stages.md
```

## 使用边界

- 只分析公开可见内容或用户主动提供的材料。
- 不绕过登录、验证码、风控和平台权限。
- 不编造粉丝、互动、转化或算法结论。
- 心理机制只用于提出有证据、可检验的解释，不做读心或操纵性设计。
- 原始学习材料中的论文数字与品牌案例如未独立核验，不作为权威证明。

## License

MIT
