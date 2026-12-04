# Drumee SEO system

Everything behind Drumee's two weekly SEO scheduled tasks, in one repo: the open-source SEO skills it started from, plus the Drumee-specific agents and skills built on top of them.

| Folder | What it is |
|---|---|
| `base/claude-seo/` | Upstream [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) @ `b209a09` (MIT). The general SEO skill suite: audit, technical, content, schema, backlinks, GEO and more. |
| `base/geo-seo-claude/` | Upstream [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) @ `989cae0` (MIT). GEO/AEO skills: AI citability, crawlers, llms.txt, brand mentions, reports. |
| `drumee-blog-agent/` | The on-site agent for blog.drumee.com: weekly news, industry and product posts, image pipeline, CMS publishing, AEO "Pulse" tracking and off-site planning. Skills: `drumee-weekly-seo`, `drumee-product-series`. See its `SETUP.md`. |
| `drumee-offsite-seo/` | Skill for third-party content (Dev.to, Medium, Hashnode, Quora, listing sites): writing brief, tracking links, v3 visuals, Dev.to draft push. |
| `scheduled-tasks/` | The exact prompts and schedules of the two Monday tasks. |

## The two scheduled tasks (Monday, Asia/Ho_Chi_Minh)

| Time | Task | Runs | Output |
|---|---|---|---|
| 07:47 | [Weekly offsite SEO batch](scheduled-tasks/02-weekly-offsite-seo-batch.md) | `drumee-offsite-seo` | 5 articles (Dev.to drafts, Medium and Hashnode copy) + 5 Quora answers, added to the "Ready to post" doc. Nothing is published. |
| 08:39 | [Drumee weekly SEO batch](scheduled-tasks/01-drumee-weekly-seo-batch.md) | `drumee-blog-agent` (`drumee-weekly-seo` + `drumee-product-series`) | News, Industry and Product/Engineering posts published on blog.drumee.com; Pulse dashboard updated; off-site plan written. |

## Drumee adjustments over the base skills

- **Positioning:** two versions. Drumee Cloud (SaaS, $1 first month) gets about 70% of content and Drumee Sovereign Node (on the customer's own infrastructure, contact sales) about 30%. Never promise a free download or a "self-hosted edition coming soon".
- **Conversion:** every post ends with the $1 team offer, using tracked links per platform (`offer=TEAM1_BLOG`, `utm_campaign=blog_1usd`) until 31 Dec 2026.
- **Content mix:** News (2–3 per week from a 7-day scan), Industry (2 per week from a 12-week SaaS plan), Product & Engineering (1–2 per week, checked against docs.drumee.com).
- **Publishing:** posts go straight to the Drumee CMS. Off-site content is drafts or copy only, which the user posts by hand, one article per weekday.
- **Visuals:** real Drumee 2.0 UI screenshots. Third-party posts carry no Drumee logo.
- **Quality gates:** fact-check, link-check, lint, a banned-phrase grep and a two-version check before publishing.
- **Measurement:** an AEO audit plus AI-citation checks on SaaS prompts, feeding the "Drumee SEO Pulse" dashboard.

## Setup

1. **Base skills:** follow each upstream README (`base/*/install.sh`), or copy `base/*/skills/*` into `~/.claude/skills/`.
2. **Drumee skills:**
   - copy `drumee-offsite-seo/` into `.claude/skills/`
   - use `drumee-blog-agent/` as the working folder; its own `.claude/skills/` load automatically
3. **Secrets (never commit them):** the `devto` env var (Dev.to API key) and the CMS admin login. Full list in `drumee-blog-agent/SETUP.md`.
4. **Scheduled tasks:** create the two tasks from the prompts in `scheduled-tasks/`.

The base repos keep their own MIT licences in their folders.
