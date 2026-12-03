# 近 30 天热点与用户讨论研究

分类：调研与定位 · 调用名称：`last30days`

**一句话理解：** 研究近期话题；归纳真实讨论；区分新近证据和过时信息。

[下载这一项 ZIP](https://github.com/graceluo107-ai/codex-team-skills/raw/refs/heads/main/packages/skill-last30days.zip) · [查看技能原文](../../skills/last30days/SKILL.md)

## 这项技能能帮你做什么

- 研究近期话题。
- 归纳真实讨论。
- 区分新近证据和过时信息。

## 你需要先提供什么

话题、市场、平台范围和时间要求。

## 最后会得到什么

近期讨论摘要、来源和趋势观察。具体结果取决于材料和可用工具，不保证销量、排名或广告效果。

## 直接复制给 Codex

~~~text
使用 last30days skill，研究最近 30 天美国用户对蒸汽拖把的讨论。
~~~

文件夹的中文名是给人看的；在 Codex 中仍使用上面的英文调用名称，不要改动技能本身的文件夹名。

## 单独安装

本 GitHub 文件夹用于看说明；点击上方“下载这一项”，解压全部文件后双击 `Install-Windows.cmd`。 安装器只安装 `last30days`，已有同名技能会跳过，不直接覆盖。

macOS / Linux：在解压目录执行 `python3 install.py`（Python 3.9+）。安装后开始下一轮 Codex 对话；未刷新时重新打开 Codex。

这里只整理文件与说明，没有把 51 项重复安装到当前 Codex，也没有改变现有技能。

## 账号、工具和使用边界

需要 Python 和该 Skill 指定的依赖。不同数据来源可能需要搜索服务、API key 或平台访问权限；没有相应访问时只能报告可获取的证据。

不要把 API Key 或登录信息发到公开仓库。文件和安装已校验，不代表所有外部业务流程都已实际运行。

## 来源和许可

保留原技能及安装包内的 LICENSE、UPSTREAM-LICENSE、NOTICE 和第三方声明，不把上游内容声明为团队原创。下载包里的 `THIRD-PARTY-NOTICES.md` 可查看分发说明。

[返回 51 项分项目录](../README.md) · [查看全部 81 项](../../SKILLS.zh-CN.md)
