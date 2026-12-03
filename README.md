# Codex 团队 Skills 安装包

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

| 文件夹 | 名称 | 说明 |
|---|---|---|
| ab-testing | ab-testing | When the user wants to plan, design, or implement an A/B test or experiment, or build a growth experimentation program. Also use when the user mention |
| ad-creative | ad-creative | When the user wants to generate, iterate, or scale ad creative — headlines, descriptions, primary text, or full ad variations — for any paid advertisi |
| ads | ads | When the user wants help with paid advertising campaigns on Google Ads, Meta (Facebook/Instagram), LinkedIn, Twitter/X, or other ad platforms. Also us |
| ai-seo | ai-seo | When the user wants to optimize content for AI search engines, get cited by LLMs, or appear in AI-generated answers. Also use when the user mentions ' |
| analytics | analytics | When the user wants to set up, improve, or audit analytics tracking and measurement. Also use when the user mentions "set up tracking," "GA4," "Google |
| aso | aso | When the user wants to audit or optimize an App Store or Google Play listing. Also use when the user mentions 'ASO audit,' 'app store optimization,' ' |
| attribution | attribution | When the user wants to figure out which marketing actually drives conversions and revenue, choose or interpret an attribution model, or reconcile conf |
| b2c-seo-geo-blog | b2c-seo-geo-blog | Create, evaluate, and optimize B2C independent-site blog articles that combine SEO and GEO for AI-search citation. Use when the user asks for B2C SEO/ |
| churn-prevention | churn-prevention | When the user wants to reduce churn, build cancellation flows, set up save offers, recover failed payments, or implement retention strategies. Also us |
| co-marketing | co-marketing | When the user wants to find co-marketing partners, plan joint campaigns, or brainstorm partnership opportunities. Use when the user says 'co-marketing |
| cold-email | cold-email | Write and run B2B cold outbound that gets replies, from cold emails and follow-ups to sending setup, LinkedIn, multichannel cadences, and reply handli |
| community-marketing | community-marketing | Build and leverage online communities to drive product growth and brand loyalty. Use when the user wants to create a community strategy, grow a Discor |
| competitor-profiling | competitor-profiling | When the user wants to research, profile, or analyze competitors from their URLs. Also use when the user mentions 'competitor profile,' 'competitor re |
| competitors | competitors | When the user wants to create competitor comparison or alternative pages for SEO and buyer-facing use. Also use when the user mentions 'alternative pa |
| content-strategy | content-strategy | When the user wants to plan a content strategy, decide what content to create, or figure out what topics to cover. Also use when the user mentions "co |
| conversion-tracking | conversion-tracking | Set up, audit, verify, or fix website conversion tracking. Use when the conversion is a form submission, booked meeting, chat, phone call, signup, or  |
| copy-editing | copy-editing | When the user wants to edit, review, or improve existing marketing copy, or refresh outdated content. Also use when the user mentions 'edit this copy, |
| copywriting | copywriting | When the user wants to write, rewrite, or improve marketing copy for any page, including homepage, landing pages, pricing pages, feature pages, about  |
| cro | cro | When the user wants to optimize, improve, or increase conversions on any marketing page or form — including homepage, landing pages, pricing pages, fe |
| customer-research | customer-research | When the user wants to conduct, analyze, or synthesize customer research. Use when the user mentions "customer research," "ICP research," "talk to cus |
| dashi-ppt | dashi-ppt | 制作 PPT、演示文稿、幻灯片、汇报材料时使用。Dashi PPT 基于预置视觉主题组合页面,生成可离线打开、可在浏览器编辑的 HTML 演示,支持导出 PPTX / PDF 文件。 |
| design-taste-frontend | design-taste-frontend | Anti-slop frontend skill for landing pages, portfolios, and redesigns. The agent reads the brief, infers the right design direction, and ships interfa |
| design-to-motion | design-to-motion | Turns a static design (a Figma frame, dashboard, card set, app screen, or a UI on a photo background) into a pixel exact HTML replica that loads in fr |
| directory-submissions | directory-submissions | When the user wants to submit their product to startup, SaaS, AI, agent, MCP, no-code, or review directories for backlinks, domain rating, and discove |
| dtc-market-research | dtc-market-research | Cross-border DTC product selection and market research workflow. Use when the user asks to evaluate a DTC product, independent-site product opportunit |
| emails | emails | When the user wants to create or optimize an email sequence, drip campaign, automated email flow, or lifecycle email program. Also use when the user m |
| events | events | When the user wants to plan, run, sponsor, speak at, or get pipeline from events — webinars, conferences, trade shows, meetups, dinners, workshops, vi |
| free-tools | free-tools | When the user wants to plan, evaluate, or build a free tool for marketing purposes — lead generation, SEO value, or brand awareness. Also use when the |
| image | image | When the user wants to create, generate, edit, or optimize images for marketing — blog heroes, social graphics, product mockups, profile banners, list |
| independent-site-seo-geo | independent-site-seo-geo | Build practical SEO+GEO execution systems for independent websites, foreign-trade sites, Shopify/WordPress ecommerce sites, and B2B/B2C cross-border p |
| influencer-marketing | influencer-marketing | When the user wants to run influencer, creator, or ambassador partnerships to promote their product — finding and vetting partners, structuring deals, |
| landing-page-design | landing-page-design | Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus stri |
| last30days | last30days | Research what people actually say about any topic in the last 30 days. |
| launch | launch | When the user wants to plan a product launch, feature announcement, or release strategy. Also use when the user mentions 'launch,' 'Product Hunt,' 'fe |
| lead-magnets | lead-magnets | When the user wants to create, plan, or optimize a lead magnet for email capture or lead generation. Also use when the user mentions "lead magnet," "g |
| link-building | link-building | When the user wants to earn backlinks or third-party mentions that lift rankings and AI citations. Also use when the user mentions 'link building,' 'l |
| market-research | market-research | Conduct market research, competitive analysis, investor due diligence, and industry intelligence with source attribution and decision-oriented summari |
| market-research-reports | market-research-reports | Builds evidence-traceable market research reports and assumption-driven market sizing or forecast scenarios. Use for market definition, industry and c |
| marketing-council | marketing-council | When the user wants multiple expert perspectives on a marketing question — a simulated board of advisors staffed by legendary marketers (Seth Godin, D |
| marketing-ideas | marketing-ideas | When the user needs marketing ideas, inspiration, or strategies for their SaaS or software product. Also use when the user asks for 'marketing ideas,' |
| marketing-loops | marketing-loops | When the user wants to set up a recurring, self-running marketing workflow — a repeatable loop an AI agent runs on a cadence (weekly, daily, on a trig |
| marketing-plan | marketing-plan | When the user needs a comprehensive marketing plan for a client, a company they advise, or their own product. Also use when the user mentions "marketi |
| marketing-psychology | marketing-psychology | When the user wants to apply psychological principles, mental models, or behavioral science to marketing. Also use when the user mentions 'psychology, |
| meta-ads-5-step-workflow | meta-ads-5-step-workflow | Orchestrate the full Meta/Facebook ads 5-step workflow with mandatory user confirmation between steps. Use when the user asks to run the complete Meta |
| offers | offers | When the user wants to design, construct, or improve an offer — the thing they actually sell — including value framing, bonus stacking, guarantee desi |
| onboarding | onboarding | When the user wants to optimize post-signup onboarding, user activation, first-run experience, or time-to-value. Also use when the user mentions "onbo |
| paywalls | paywalls | When the user wants to create or optimize in-app paywalls, upgrade screens, upsell modals, or feature gates. Also use when the user mentions "paywall, |
| popups | popups | When the user wants to create or optimize popups, modals, overlays, slide-ins, or banners for conversion purposes. Also use when the user mentions "ex |
| ppt-master | ppt-master | > |
| pricing | pricing | When the user wants help with pricing decisions, packaging, or monetization strategy. Also use when the user mentions 'pricing,' 'pricing tiers,' 'fre |
| product-marketing | product-marketing | When the user wants to create or update their product marketing context document. Also use when the user mentions 'product context,' 'marketing contex |
| programmatic-seo | programmatic-seo | When the user wants to create SEO-driven pages at scale using templates and data. Also use when the user mentions "programmatic SEO," "template pages, |
| prospecting | prospecting | When the user wants to find, qualify, and build a list of prospects to reach out to, across B2B SaaS, general B2B, or local small businesses. Also use |
| public-relations | public-relations | When the user wants help with public relations, earned media, press coverage, journalist outreach, or media strategy (not pull requests). Also use whe |
| reddit-community-builder | reddit-community-builder | Plan organic Reddit community participation, subreddit selection, educational posts, helpful comments, AMAs and content review. Use for Reddit content |
| reddit-posts | reddit-posts | When the user wants to create Reddit post copy, comments, or optimize for Reddit. Also use when the user mentions "Reddit post," "subreddit," "r/," "R |
| referrals | referrals | When the user wants to create, optimize, or analyze a referral program, affiliate program, or word-of-mouth strategy. Also use when the user mentions  |
| reverse-engineer-marketing | reverse-engineer-marketing | When the user wants to reverse engineer how another company grew and copy what worked. Also use when the user mentions 'reverse engineer,' 'how did X  |
| revops | revops | When the user wants help with revenue operations, lead lifecycle management, or marketing-to-sales handoff processes. Also use when the user mentions  |
| sales-enablement | sales-enablement | When the user wants to create sales collateral, pitch decks, one-pagers, objection handling docs, or demo scripts. Also use when the user mentions 'sa |
| schema | schema | When the user wants to add, fix, or optimize schema markup and structured data on their site. Also use when the user mentions "schema markup," "struct |
| seo-audit | seo-audit | When the user wants to audit, review, or diagnose SEO issues on their site. Also use when the user mentions "SEO audit," "technical SEO," "why am I no |
| signup | signup | When the user wants to optimize signup, registration, account creation, or trial activation flows. Also use when the user mentions "signup conversions |
| site-architecture | site-architecture | When the user wants to plan, map, or restructure their website's page hierarchy, navigation, URL structure, or internal linking. Also use when the use |
| sms | sms | When the user wants to plan, build, or optimize SMS, MMS, or WhatsApp marketing — including welcome flows, abandoned cart texts, post-purchase, win-ba |
| social | social | When the user wants help creating, scheduling, or optimizing social media content for LinkedIn, Twitter/X, Instagram, TikTok, or Facebook, or wants to |
| step1-market-research | step1-market-research | Create the first-step market research report for DTC or ecommerce products before Meta/TikTok/Google ad planning. Use when the user asks for “第一步市场调查” |
| step2-differentiation-positioning | step2-differentiation-positioning | Create the second-step differentiation positioning report for DTC or ecommerce products after market research. Use when the user asks for “第二步差异化定位”,  |
| step3-ad-performance-calculation | step3-ad-performance-calculation | Calculate Meta ad performance and ecommerce break-even metrics for DTC products. Use when the user asks for “第三步算广告绩效”, AOV, Break Even ROAS, CPA, CAC |
| step3-messaging-copywriting | step3-messaging-copywriting | Create the third-step Messaging and ad copywriting system for DTC or ecommerce products after market research and differentiation positioning. Use whe |
| step4-winning-copywriting | step4-winning-copywriting | Create fourth-step high-converting Meta ad copy for DTC products. Use when the user asks for “第四步爆单文案”, winning ad copy, Messaging, golden copy formul |
| step5-advantage-plus-setting | step5-advantage-plus-setting | Create fifth-step Meta Advantage+ settings guidance for DTC ecommerce ads. Use when the user asks for “第五步 Advantage+ 设置”, Advantage+ campaign setup,  |
| video | video | When the user wants to create, generate, or produce video content using AI tools or programmatic frameworks. Also use when the user mentions 'video pr |
| workctl | workctl | 管理 Work Agent 平台能力。通过 `workctl schema` 发现动态产品和命令，再用结构化输出执行操作。 |
| baoyu-article-illustrator | baoyu-article-illustrator | Analyzes article structure, identifies positions requiring visual aids, generates illustrations with Type × Style × Palette three-dimension approach.  |
| baoyu-image-gen | baoyu-image-gen | AI image generation with OpenAI GPT Image 2.5, Azure OpenAI, Google, OpenRouter, DashScope, Z.AI GLM-Image, MiniMax, Jimeng, Seedream, Replicate and A |
| baoyu-infographic | baoyu-infographic | Generate professional infographics with 21 layout types and 22 visual styles. Analyzes content, recommends layout×style combinations, and generates pu |
| codex-image-prompting | codex-image-prompting | Turn rough visual ideas into clear prompts for Codex Desktop ImageGen, then generate or edit images with the native image tool when available. Use whe |
| marketing-design | marketing-design | Marketing brand-asset generation (raster images via AI): logo design (55 styles, 30 palettes, 25 industries), corporate identity / CIP mockups (50 del |
| poster-design | poster-design | Create interactive HTML/SVG posters (event, music, film, brand, social, exhibition) that combine AI design direction with code-driven animation and in |
| poster-generator | poster-generator | Generates professional designer-grade posters, flyers, campaign visuals, event posters, and product posters. Use when the user asks for 海报, poster, fl |
