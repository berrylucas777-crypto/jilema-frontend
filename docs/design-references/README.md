# 暨了么设计参考

本目录整理此前只存在于本地工作区的设计研究。它们用于解释暨了么为何采用某些结构和交互，不是对应公司的官方规范，也不代表任何品牌认可暨了么。

最终执行规则始终以 [`../design-system/`](../design-system/README.md) 为准。

## 参考清单

| 参考 | 暨了么采用什么 | 不采用什么 |
|---|---|---|
| [`apple-web.md`](apple-web.md) | 触控反馈、空间连续性、弹层、排版克制、减弱动效 | 品牌资产、专有控件外观、为了“像苹果”而堆玻璃效果 |
| [`community-feeds.md`](community-feeds.md) | Threads 的阅读节奏、知乎的问题解决导向、Reddit 的讨论结构、Nextdoor 的社区入口 | 反对票、转发优先、达人关注优先、复杂频道墙 |
| [`youth-and-completion.md`](youth-and-completion.md) | Lemon8 的青年内容感、Duolingo 的完成反馈 | 贴纸拼盘、儿童化、惩罚式连续任务、复制吉祥物 |
| [`mobile-components.md`](mobile-components.md) | Vant/TDesign 的国内移动端尺度、表单、列表和状态 | 整套主题照搬或引入与当前 Demo 冲突的组件依赖 |

本地旧材料的清洗去向见 [`migration-map.md`](migration-map.md)。仍有追溯价值但不再直接执行的完整分析放在 [`historical/`](historical/)。

## 来源与版本

- Apple Web 实践参考：[`emilkowalski/skills`](https://github.com/emilkowalski/skills)，研究时固定于 `70744e3816f1d93eafb697161a8b880a7384c5ff`，MIT。
- 产品设计 Markdown 参考：[`Meliwat/awesome-ios-design-md`](https://github.com/Meliwat/awesome-ios-design-md)，研究时固定于 `5d3aeca239caef3ea4080034eb22ab87cc77fa24`，MIT。
- AI 设计流程：[`pbakaus/impeccable`](https://github.com/pbakaus/impeccable)。
- UI/UX 检查库：[`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)。
- 国内移动组件：[`youzan/vant`](https://github.com/youzan/vant)、[`Tencent/tdesign-mobile-vue`](https://github.com/Tencent/tdesign-mobile-vue)。

这些链接和固定 commit 用于追溯研究来源。本文档是针对暨了么场景的重新判断，不复制第三方品牌素材、商标、专有字体或完整产品外观。

## 更新规则

新增参考必须记录：来源链接、查看日期、采用内容、拒绝内容、影响到的本地规范文件。外部项目更新不会自动改变暨了么设计系统。

