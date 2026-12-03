# 文章配图规划

**单项安装包已上传，可立即下载使用；独立仓库仍待 GitHub 建仓限流解除。**

[直接下载本技能 ZIP](https://github.com/graceluo107-ai/codex-team-skills/raw/refs/heads/main/packages/skill-baoyu-article-illustrator.zip)，解压全部文件后双击 `Install-Windows.cmd`。这个 ZIP 只安装 `baoyu-article-illustrator`，已有同名技能会跳过。下文指向独立仓库的链接须等该仓库上线后才能使用。

也可从 [团队合集](https://github.com/graceluo107-ai/codex-team-skills) 下载 ZIP，在合集目录执行 `.\Install-Skills.ps1 -Skill baoyu-article-illustrator`。

> Skill 名称：`baoyu-article-illustrator` · 分类：图片与视频  
> 本仓库只包含这一项 Skill，可单独下载安装。

[下载本技能 ZIP](https://github.com/graceluo107-ai/skill-baoyu-article-illustrator/archive/refs/heads/main.zip) · [查看 Skill 原文](../../skills/baoyu-article-illustrator/SKILL.md) · [返回团队技能目录](https://github.com/graceluo107-ai/codex-team-skills/blob/main/SKILLS.zh-CN.md)

## 这个技能有什么用

- 分析文章结构。
- 确定配图位置。
- 选择插图类型和视觉方向。

## 什么时候用

当你需要“分析文章结构”并希望得到配图方案、提示词及可生成的插图时，使用这个 Skill。先提供已有事实；缺少的数据应明确说明，不能把假设写成产品事实。

## 使用前准备什么

文章全文、图片用途和视觉要求。

## 可以得到什么

配图方案、提示词及可生成的插图。具体格式和深度会根据提供的材料与当前可用工具调整，不保证销量、排名或转化提升。

## 在 Codex 中这样说

~~~text
使用 baoyu-article-illustrator skill，为这篇产品教程规划配图位置和每张图的内容。
~~~

## 单独安装到 Codex

### 方法一：让 Codex 安装（推荐）

把下面这句话完整复制到 Codex：

~~~text
使用 skill-installer，从 https://github.com/graceluo107-ai/skill-baoyu-article-illustrator/tree/main/skills/baoyu-article-illustrator 安装 baoyu-article-illustrator。
~~~

需要当前 Codex 提供 skill-installer 及网络访问。已有同名 Skill 时应检查现有版本，不直接覆盖。

### 方法二：Windows 下载后安装

1. 点击上方“下载本技能 ZIP”，或绿色 Code → Download ZIP。
2. 解压全部文件。
3. 双击 `Install-Windows.cmd`。本仓库的安装器只会安装 **baoyu-article-illustrator**。
4. 开始一个新的 Codex 任务；未刷新时重新打开 Codex。

默认安装到当前用户的 `~/.codex/skills/baoyu-article-illustrator`；若设置了 `CODEX_HOME`，使用其 `skills` 子目录。已有同名 Skill 会跳过。不要只复制 SKILL.md，脚本、references 和 assets 也可能是必需文件。

如需手动运行：

~~~powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-Skills.ps1
~~~

### 方法三：macOS / Linux

~~~sh
python3 install.py
~~~

Python 安装器要求 Python 3.9 或更高版本。也可以把 `skills/baoyu-article-illustrator` 文件夹完整复制到 Codex 的用户 Skills 目录。

## 工具和账号依赖

配图规划可基于文章进行；实际生成插图需要可用图片工具。可配合 baoyu-image-gen 使用，但图片服务账号需团队成员自行配置。

## 文件与检查

- `skills/baoyu-article-illustrator/`：完整 Skill 目录，包含此技能自带的脚本、参考资料或素材。
- `manifest.json`：仅本技能的文件清单和 SHA-256；安装前逐项检查。
- `Install-Windows.cmd` / `Install-Skills.ps1`：Windows 安装入口。
- `install.py`：macOS/Linux 或其他 Python 环境的安装入口。
- 本次检查范围是文件完整性、安装和 Skill 格式；没有声称逐一运行全部业务任务。
- 未包含 API key、登录状态、Codex 聊天历史或本机虚拟环境。

## 来源与许可

这是团队分发与中文说明副本，不把上游作者内容声明为团队原创。保留 Skill 内的 LICENSE、UPSTREAM-LICENSE、NOTICE 及相关声明；不同文件按各自适用许可使用。本仓库不对第三方代码统一重新授权。
查看 [第三方声明](../../THIRD-PARTY-NOTICES.md)。原始英文/中文指令在 [SKILL.md](../../skills/baoyu-article-illustrator/SKILL.md)。
