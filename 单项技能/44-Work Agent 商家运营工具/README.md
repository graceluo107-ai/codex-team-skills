# Work Agent 商家运营工具

分类：运营工具 · 调用名称：`workctl`

**一句话理解：** 发现当前可用命令；查询经营工具；按实时 schema 执行业务操作。

[下载这一项 ZIP](https://github.com/graceluo107-ai/codex-team-skills/raw/refs/heads/main/packages/skill-workctl.zip) · [查看技能原文](../../skills/workctl/SKILL.md)

## 这项技能能帮你做什么

- 发现当前可用命令。
- 查询经营工具。
- 按实时 schema 执行业务操作。

## 你需要先提供什么

已安装 workctl、合法账号和相应权限。

## 最后会得到什么

可用命令、查询结果或已授权业务操作。具体结果取决于材料和可用工具，不保证销量、排名或广告效果。

## 直接复制给 Codex

~~~text
使用 workctl skill，使用 workctl 查询可用的店铺经营分析工具。
~~~

文件夹的中文名是给人看的；在 Codex 中仍使用上面的英文调用名称，不要改动技能本身的文件夹名。

## 单独安装

本 GitHub 文件夹用于看说明；点击上方“下载这一项”，解压全部文件后双击 `Install-Windows.cmd`。 安装器只安装 `workctl`，已有同名技能会跳过，不直接覆盖。

macOS / Linux：在解压目录执行 `python3 install.py`（Python 3.9+）。安装后开始下一轮 Codex 对话；未刷新时重新打开 Codex。

这里只整理文件与说明，没有把 51 项重复安装到当前 Codex，也没有改变现有技能。

## 账号、工具和使用边界

需要安装 Work Agent CLI（workctl）并完成商家账号认证。必须通过当前 workctl schema 和命令帮助发现能力；账号、访问令牌和店铺权限不会随 Skill 共享。包内包含 workctl-operator 的补充操作说明。

不要把 API Key 或登录信息发到公开仓库。文件和安装已校验，不代表所有外部业务流程都已实际运行。

## 来源和许可

保留原技能及安装包内的 LICENSE、UPSTREAM-LICENSE、NOTICE 和第三方声明，不把上游内容声明为团队原创。下载包里的 `THIRD-PARTY-NOTICES.md` 可查看分发说明。

[返回 51 项分项目录](../README.md) · [查看全部 81 项](../../SKILLS.zh-CN.md)
