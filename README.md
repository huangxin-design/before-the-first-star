![每一颗星之前 · Before the First Star](cover.svg)

# 每一颗星之前

[English](README.en.md) · [逐项记录](LOG.md) · [统计方法](METRICS.md) · [一起参与](CONTRIBUTING.md) · [推荐一个 Issue](https://github.com/huangxin-design/before-the-first-star/issues/new?template=recommend.yml)

有些人写了好几年代码，仓库里的星星还是零。我想知道，如果这时有个人认真读完一条 Issue，复现问题，再把修复送到作者手里，会发生什么？

2026 年 12 月 29 日，我从 [FilmBot 的一张私人候选片单](https://github.com/elliotgoodrich/filmbot/pull/72)开始了这件事。后来又找了 50 个项目。这里记下我在 AI 协助下做过的尝试，也记下作者不同意的地方、还没跑通的测试和需要继续做的事。

## 公益优先

在那些维护了好几年、还没有一颗星的开源项目里，我会优先寻找服务于无障碍、公益教育、社区互助和环境保护的工具。

**谁在哪一步遇到了困难？修好之后，他们能独立完成什么？**

想象一下，你填好了志愿者报名表，读屏软件却把“返回修改”和“提交报名”都念成了“按钮”。给这两个按钮补上准确的名称，再用读屏软件走一遍流程，就可能让更多人独立完成报名。

你也可以参与。欢迎[推荐一个还没解决的问题](https://github.com/huangxin-design/before-the-first-star/issues/new?template=recommend.yml)，说说它影响了谁。即使不写代码，也可以[花十分钟试一遍](CONTRIBUTING.md)，把卡住的那一步写清楚。

## 到目前为止

| 提交过修改的项目 | 收到真人回应的项目 | 回复者人数 | 已合并的 PR | 暂无真人回应的项目 |
| ---: | ---: | ---: | ---: | ---: |
| **87** | **6** | **6** | **3** | **80** |

87 个 PR 中，79 个开放，3 个已合并，4 个关闭未合并，1 个暂时无法核实。暂时没有真人文字反馈的项目中，10 个只有自动账号留言，70 个没有留言或评审。无法核实的项目单列。

最初的 FilmBot 和随后挑选的 50 个项目中，有 40 个收到了 PR。后来，我从 500 位新维护者的项目中逐项复核了 188 个，向其中 46 个提交了 PR。原清单里的一位作者还邀请我把修改移到他的共享库，这两条 PR 只计一位维护者。

合计涉及 86 个不同的个人所有者账号。仅凭提交记录，无法确定最终有多少人用上了改动。

[查看 87 条贡献及原始链接 →](LOG.md)　·　[本地记录的 481,548,165 个 Token 如何计算 →](METRICS.md)

> 数据按北京时间记录。最近一次核对在 2026-12-30 07:23，每条 PR 的核对时间见明细。数字是当时的快照。

## 维护者怎么说

### 我在错误的运行环境里验证了退出问题

我最初在 CRuby 里看到写入已关闭的管道会抛出异常，以为捕获异常就能防止编辑器崩溃。[维护者用 mruby 4.1.1 复测](https://github.com/masahino/mruby-bin-mrbmacs-termbox/pull/11#issuecomment-8202318117)，进程收到了 SIGPIPE，来不及执行异常处理。我更正了说明，撤回了[只改 Termbox 的 PR](https://github.com/masahino/mruby-bin-mrbmacs-termbox/pull/11)。

他也指出了可以保留的部分。一个扩展在退出时抛出普通异常，其他扩展仍应该有机会清理资源。我按他的建议[改在共享库提交代码和测试](https://github.com/masahino/mruby-mrbmacs-base/pull/40)，用 mruby 4.1.1 和 CRuby 分别验证了这个场景。[原来的崩溃问题](https://github.com/masahino/mruby-bin-mrbmacs-termbox/issues/10)仍需单独处理。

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
