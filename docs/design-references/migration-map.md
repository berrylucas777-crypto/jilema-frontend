# 本地设计资料清洗映射

整理日期：2026-08-24。

这份映射记录此前散落在本地工作区、尚未进入当前前端仓库的设计资料如何被清洗。旧文件不是新的执行入口；后续 AI 和开发者应读取 `docs/design-system/`。

| 本地来源 | 有效内容 | 清洗后位置 | 未沿用内容 |
|---|---|---|---|
| `jidian-audit/DESIGN-next.md` | 青年、可信、低压力；信息流、MatchLab、触控与工程规则 | `design-system/` 全部文件 | 旧四 Tab、旧颜色与已经改变的 MatchLab 导航 |
| `jidian-audit/docs/ui-reference-patterns.md` | 白底、信息流优先、减少 AI 模板、移动端尺度 | `foundations.md`、`components-and-patterns.md` | 品牌橙、旧“真题/课程评价”双 Tab 结构 |
| `jidian-audit/docs/design-references/apple/SKILL.md` | 反馈、连续性、可中断动效、减弱动效 | `apple-web.md`、`interaction-and-states.md` | 原文教程和非本项目实现细节 |
| `jidian-audit/docs/design-references/reddit/DESIGN.md` | 帖子、评论和治理结构 | `community-feeds.md`、`components-and-patterns.md` | 反对票、分享优先和 Reddit 品牌外观 |
| `jidian-audit/docs/design-references/lemon8/DESIGN.md` | 青年内容、校园图片、小面积柔和色 | `youth-and-completion.md` | 全站瀑布流、贴纸拼盘和生活方式海报化 |
| `jidian-audit/docs/design-references/duolingo/DESIGN.md` | 进度、按压、完成反馈 | `youth-and-completion.md`、`content-and-community.md` | 绿色主题、吉祥物、惩罚式连续任务 |
| `jileme/DESIGN.md` | MatchLab 的校园语境、关系安全、问卷与结果状态 | `components-and-patterns.md`、`content-and-community.md` | 与当前全站不一致的米白粗描边视觉与独立四 Tab |
| 根目录贡献与低压力规划稿 | 贡献入口、帮助结果、积分与称号优先级 | `content-and-community.md` | 尚未验证的具体积分数值与已经完成或变化的界面建议 |

## 清洗原则

1. 产品结构以当前 `PRODUCT.md` 和用户确认版本为准。
2. 数值和视觉 Token 以 `tokens.js` 为准，不复制旧 Demo 的颜色与尺寸。
3. 外部参考只保留能解释设计判断的原则，并记录明确边界。
4. 历史文档可以追溯，但不得和当前规范并列成为执行来源。
5. 不迁移临时 HTML 对比稿；它们是过程产物，不是设计规范。

