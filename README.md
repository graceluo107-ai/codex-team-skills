# Codex 团队 Skills 安装包

<!-- CHINESE-SKILL-FOLDERS -->
## 直接按用途打开：51 个中文技能文件夹

[点这里打开 51 项分项目录](单项技能/README.md)。每项一个中文文件夹，点进去就是用途、输入输出、调用示例、依赖和单项下载。不用先看英文名称猜作用。

<!-- /CHINESE-SKILL-FOLDERS -->


<!-- STANDALONE-PACKAGES -->
## 逐个下载，不必安装整套

[打开全部 81 项技能目录](SKILLS.zh-CN.md)，逐项查看作用并下载。本次新增 [51 个单项 ZIP 安装包](packages/README.zh-CN.md)，供独立仓库尚未创建完成的技能先行下载使用。每个 ZIP 内都有中文说明和单独安装器。独立仓库状态与 ZIP 交付状态分开标注。

<!-- /STANDALONE-PACKAGES -->


<!-- INDIVIDUAL-SKILLS-NAV -->
## 按需安装：每项技能的中文作用和安装方法

[点击进入 81 项技能中文目录](SKILLS.zh-CN.md)。目录按用途分类，每项都有中文作用、输入输出、使用示例、工具依赖和单独安装说明。已上线的独立仓库也在目录内直接列出。

<!-- /INDIVIDUAL-SKILLS-NAV -->


为团队成员分发本次本地已安装的 81 个用户 Skills。目录中的每个 Skill 都包含 SKILL.md，并保留其脚本、参考资料和必要素材。

## 下载与安装（Windows）

1. 点击仓库绿色 **Code → Download ZIP**，解压缩。
2. Windows 可以双击 Install-Windows.cmd；也可在解压后的文件夹里打开 PowerShell，运行：

~~~powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Install-Skills.ps1
~~~

默认安装到当前用户的 Codex Skills 目录。已有同名 Skill 会跳过，不会覆盖。
安装完后开始一个新的 Codex 任务；如未刷新，重新打开 Codex。

只安装某一个或几个：

~~~powershell
.\Install-Skills.ps1 -Skill design-taste-frontend,b2c-seo-geo-blog
~~~

也可以自选目录，例如 D 盘保存：

~~~powershell
.\Install-Skills.ps1 -Destination 'D:\Codex\skills'
~~~

自选目录只负责文件存放；还需让 Codex 发现它。可手动把所需 Skill 复制到 Codex Skills 目录，或自行设置目录连接。

## macOS / Linux

~~~sh
python3 install.py
python3 install.py --skill design-taste-frontend
~~~

若设置 CODEX_HOME，默认安装到其 skills 子目录；否则使用 ~/.codex/skills。也可通过 --destination 指定目标目录。
不依赖 Python 的安装方式：把 skills 下需要的文件夹完整复制到 Codex 的 Skills 目录。不要只复制 SKILL.md。

## 在 Codex 中直接安装一个 Skill

仓库上线后，可在 Codex 中输入：

> 使用 skill-installer，从 https://github.com/graceluo107-ai/codex-team-skills/tree/main/skills/design-taste-frontend 安装这个 Skill。

## 使用示例

- “使用 design-taste-frontend，帮我优化产品落地页。”
- “使用 step1-market-research，调研这款产品的美国市场。”
- “使用 b2c-seo-geo-blog，为这款产品写一篇英文选购指南。”

## 依赖与权限

**装好 Skill 不等于自动拥有插件、账号或外部服务权限。** 写作类通常可直接使用；PPT、图片、视频、浏览器、数据工具可能还需 Python/Node、相应插件、服务账号或 API key。按各 Skill 自带说明配置。
本包不安装额外依赖、不连接账号、不复制原电脑的登录状态。付费 API 费用由使用者自行确认。
Codex .system 内置技能及 documents、spreadsheets、Sites 等插件运行文件未打包，需通过各自正常渠道安装。

## 公开前已做的整理

- 排除了私钥/证书、实际 .env、本机临时预览输出、缓存及依赖目录。
- 保留完整目录层级；manifest.json 提供每个文件的 SHA-256，安装前核验。
- 仅在分发副本中通用化了少数本机专用路径，原始已安装 Skills 未修改。
- 检查结果是自动扫描加命中复核，不构成对所有第三方代码的安全审计。
- 这些是截至 2026-12-03 的打包快照；未承诺对 81 个业务流程逐一实际执行。

## 版权与来源

这是来自不同作者及本地定制内容的合集，**不为整个 skills 目录重新授予统一许可证**。
已存在的 LICENSE、NOTICE 和第三方声明随文件保留；各 Skill 按各自适用许可使用。
未附许可证的 Skill 并不因此自动获得 MIT 等再许可；再分发或商业集成前请确认其上游许可。
详见 THIRD-PARTY-NOTICES.md。不要把来源作者的内容标为团队原创。

## Skill 清单

请查看 [完整中文分类目录](SKILLS.zh-CN.md)，每项均可单独选择。
