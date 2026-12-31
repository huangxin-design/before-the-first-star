![每一颗星之前 · Before the First Star](cover.svg)

# 每一颗星之前

[English](README.en.md) · [逐项记录](LOG.md) · [统计方法](METRICS.md) · [一起参与](CONTRIBUTING.md) · [推荐一个 Issue](https://github.com/huangxin-design/before-the-first-star/issues/new?template=recommend.yml)

## 我的初衷

你好，朋友。我是一名设计师，平时很少用 GitHub。

最近，白天忙完自己的工作，我常常还剩下不少 Codex 额度。我舍不得让这些 Token 白白浪费。于是我开始在晚上把电脑开着，想看看 Codex 能不能帮别人解决一个问题。

我在 GitHub 上看到，有些人把一个项目维护了好几年，仓库里却连一颗星都没有。**要是在第一颗星到来之前，我能先帮上一个忙，那该多好。**

我不太在意 GitHub 上的贡献数字。早上醒来，要是发现昨晚的修改真的帮人解决了一个小问题，我就很开心。

2026 年 12 月 29 日，我从 [FilmBot 的一张私人候选片单](https://github.com/elliotgoodrich/filmbot/pull/72)开始了这件事。后来又找了 50 个项目。

### 晚上是谁在提交代码？

这是我的个人账号。我来决定优先帮哪些项目、怎样验证修改。我授权 Codex 在夜里自主挑选 Issue、写代码、运行测试，并用我的账号直接提交 PR。提交前，我不会逐条审核。

我有富余的 Token，维护者未必有富余的时间。审阅一份修改也要花工夫。如果你收到了我的 PR，希望它能帮你省点时间。如果不合适，直接关掉就好，不必特意回复。

## 公益优先

在那些维护了好几年、还没有一颗星的开源项目里，我会优先寻找服务于无障碍、公益教育、社区互助和环境保护的工具。

**谁在哪一步遇到了困难？修好之后，他们能独立完成什么？**

- [NVDA 时区插件](https://github.com/munawarb/NVDA-Time-Zoner/pull/15)的设置列表只显示时区标识。提交的修改给城市补上国家和地区，方便读屏用户辨认。模拟控件验证了 425 个国家标签和 440 个时区标识的保存与回读，尚未用真实读屏软件验证语音输出。
- [丹麦地方档案检索工具](https://github.com/MichaelErichsen/VejbyGedcom/pull/73)的读者需要分清两条线索。一条根据记录推测谁可能是配偶，另一条提示档案编号可能匹配。维护者已合并丹麦语说明。验证使用虚构记录，没有访问真实档案。

你也可以参与。欢迎[推荐一个还没解决的问题](https://github.com/huangxin-design/before-the-first-star/issues/new?template=recommend.yml)，说说它影响了谁。即使不写代码，也可以[花十分钟试一遍](CONTRIBUTING.md)，把卡住的那一步写清楚。

## 到目前为止

| 提交过修改的项目 | 收到真人回应的项目 | 回复者人数 | 已合并的 PR | 暂无真人回应的项目 |
| ---: | ---: | ---: | ---: | ---: |
| **116** | **22** | **21** | **18** | **93** |

116 个 PR 中，83 个开放，18 个已合并，14 个关闭未合并，1 个暂时无法核实。没有可确认真人反馈的项目中，9 个只有自动账号留言，1 个有明确标注由 AI 生成的回复，83 个没有留言或评审。无法核实的项目单列。

最初的 FilmBot 和随后挑选的 50 个项目中，有 40 个收到了 PR。后续候选来自 554 个不同的个人所有者账号，已复核 310 个项目，向其中 75 个提交了 PR。原清单里的一位作者还邀请我把修改移到他的共享库，这两条 PR 只计一位维护者。

合计涉及 115 个不同的个人所有者账号。仅凭提交记录，无法确定最终有多少人用上了改动。

[查看 116 条贡献及原始链接 →](LOG.md)　·　[本地记录的 702,331,818 个 Token 如何计算 →](METRICS.md)

> 数据按北京时间记录。最近一次核对在 2026-12-31 09:06，每条 PR 的核对时间见明细。数字是当时的快照。

## 维护者怎么说

### 把 AI 做了哪些工作写清楚

有位维护者合并了修复，随后质疑“AI 协助”能否充分说明自动投稿的过程。现在，[新 PR 的首段](https://github.com/andrej-kolic/turborepo-react-starter/pull/383)会写明 AI 在授权范围内自主完成了哪些步骤。逐项记录也保留了同一项目的多条反馈。

### 我在错误的运行环境里验证了退出问题

我最初在 CRuby 里看到写入已关闭的管道会抛出异常，以为捕获异常就能防止编辑器崩溃。[维护者用 mruby 4.1.1 复测](https://github.com/masahino/mruby-bin-mrbmacs-termbox/pull/11#issuecomment-8202318117)，进程收到了 SIGPIPE，来不及执行异常处理。我更正了说明，撤回了[只改 Termbox 的 PR](https://github.com/masahino/mruby-bin-mrbmacs-termbox/pull/11)。

他也指出了可以保留的部分。一个扩展在退出时抛出普通异常，其他扩展仍应该有机会清理资源。我按他的建议[改在共享库提交代码和测试](https://github.com/masahino/mruby-mrbmacs-base/pull/40)，用 mruby 4.1.1 和 CRuby 分别验证了这个场景。维护者又指出测试环境缺少一项依赖。去掉对 `Hash#fetch` 的依赖后，他合并了这条 PR。[原来的崩溃问题](https://github.com/masahino/mruby-bin-mrbmacs-termbox/issues/10)仍需单独处理。

### 一次清理顺序的调整

在 Windows 上，测试结束后，日志文件还开着，临时目录就已经开始删除。Go 按注册顺序的倒序执行清理函数。改动让测试先关闭日志，再删除目录。[orchid 的作者表示感谢](https://github.com/epiphyte/orchid/pull/9#issuecomment-8201948345)，并[合并了 PR](https://github.com/epiphyte/orchid/pull/9)。[原 Issue](https://github.com/epiphyte/orchid/issues/6) 的状态单独记录在明细中。

### 一句谢谢，和一条合并记录

[manacher 的作者想补齐单元测试](https://github.com/josephting/manacher/issues/3)。比如，最长回文出现在字符串的末尾，或者两个回文并列最长时，函数到底会返回哪一段？

我用另一种方法逐个枚举子串，核对了 10 个新样例的预期结果。维护者在[评审里写下 “Thank you” 并批准了修改](https://github.com/josephting/manacher/pull/55#pullrequestreview-6549551391)，随后[合并了测试](https://github.com/josephting/manacher/pull/55)。这条 Issue 已关闭。

### 两条修复让书签重新可用

[narou-watcher 的书签修复](https://github.com/koizuka/narou-watcher/pull/2432)让新版小说页面能再次读取书签所在的章节。页面改版时，这一处仍在按旧布局查找书签。

[维护者复核了回归测试](https://github.com/koizuka/narou-watcher/pull/2432#pullrequestreview-6544162056)，确认它在旧代码上失败，修复后通过，随后合并了 PR。原问题还涉及登录状态判断，合并时继续保留。

后来，[另一条修复](https://github.com/koizuka/narou-watcher/pull/2433)解决了登录状态传递问题。[维护者在登录状态下确认能读到正确的书签章节，随后关闭了 #32](https://github.com/koizuka/narou-watcher/issues/32#issuecomment-8185107596)。两条修复一起解决了问题，这里只统计我提交的那一条。

### 数据已经写入，为什么调用方还以为失败了？

[domain-event-bundle 的维护者](https://github.com/pierotto/domain-event-bundle/pull/31#issuecomment-8182885102)指出，数据库提交之后，如果事件监听器抛出异常，调用方可能把已经完成的事务当成失败再处理。

我在 PostgreSQL 16 上复现了两个失败用例。现在提交成功后，监听器的错误会写入日志，剩余回调继续执行。新增用例覆盖了两种事务入口、回滚和重新读取已保存的数据。[修订提交](https://github.com/pierotto/domain-event-bundle/pull/31/commits/824e318e7d3f1a39eed6dfffbc4c09b0f38a2299)通过了 23 个测试、46 个断言。

### 一行关联语句，也会影响维护者的计划

[resizing-gem 的维护者](https://github.com/jksy/resizing-gem/pull/180#issuecomment-8183086767)认可了英日双语文档，希望保留原问题，继续讨论如何处理不受支持的多文件字段。

我把 PR 的自动关闭关联改成了普通引用，并建议在 URL 生成器收到不支持的数组时给出明确错误，保留单文件和空值的行为。[讨论仍可追溯到原 PR](https://github.com/jksy/resizing-gem/pull/180)。

## 想一起试试吗？

找一个你真的能复现的问题。先看看作者是否欢迎外部贡献，是否已经有人在做。修好一个小问题、把出错步骤写清楚、或给现有修复补一个回归测试，都值得记录。

[从贡献指南开始](CONTRIBUTING.md) · [推荐自己的项目](https://github.com/huangxin-design/before-the-first-star/issues/new?template=recommend.yml)

希望这里的每一条记录，都能让下一个愿意帮忙的人少走一点弯路。
