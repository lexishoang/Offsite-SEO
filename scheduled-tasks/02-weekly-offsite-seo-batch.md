# Scheduled task: Weekly offsite SEO batch (third-party platforms)

| Field | Value |
|---|---|
| Schedule | Every Monday 07:47, Asia/Ho_Chi_Minh (`CRON_TZ=Asia/Ho_Chi_Minh 47 7 * * 1`) |
| Mode | Resumes a persistent Claude Code cloud session (environment "Drumee SEO agent") |
| Skill | `drumee-offsite-seo` (this repo's `drumee-offsite-seo/`; live copy in `lexishoang/offsite-seo-assets/skill/`) |
| Image host | `lexishoang/offsite-seo-assets` (public; Dev.to images are pushed there) |
| Needs | env var `devto` (Dev.to API key), push access to `lexishoang/offsite-seo-assets` |

The prompt below loads the skill from `lexishoang/offsite-seo-assets`, which is still the copy the task uses. To run it from this repo instead, point step 1 at `drumee-offsite-seo/SKILL.md` here.

## Prompt (verbatim)

```text
Weekly offsite SEO run (scheduled task the user asked for). Run the drumee-offsite-seo skill for this week's batch.

1. Load the skill: always use the latest copy in the repo, because the user updates it between runs. Attach and clone `lexishoang/offsite-seo-assets` (add_repo, clone or pull to /home/user/offsite-seo-assets) and follow /home/user/offsite-seo-assets/skill/drumee-offsite-seo/SKILL.md with its scripts/ and references/. The repo is also where Dev.to images are pushed.
2. Tracking: read references/tracking.md first. While the $1 campaign runs (extended until 31 December 2026), every Drumee link on Dev.to, Medium and Hashnode is that platform's team-1usd link with offer=TEAM1_BLOG and utm_campaign=blog_1usd, and each of those articles gets the offer line (with the end date 31 December 2026) just above the disclosure. Quora keeps its standard link. For posts that will air after 31 Dec, drop the offer and ask the user what replaces it.
3. Produce the default weekly batch as the skill describes: 5 articles (2 Dev.to + 3 split Medium/Hashnode, alternating 2+1 / 1+2 week to week) and 5 Quora answers, on unused keywords from references/keywords.md. v3 visuals, no Drumee logo, look at every render before using it.
4. Dev.to: drafts with cover and inline images via scripts/devto_push.py. Never publish anything anywhere; the user airs one article per weekday.
5. Add the week's tabs and air plan to the doc https://claude.ai/artifact/FJnP1cduxNSKqiTiJ5Mhqz per references/doc-format.md.
6. Move used keywords to "Used" in the skill's references/keywords.md in the repo, commit and push.
7. Reply in Vietnamese, short: air plan (day → tab), Dev.to draft links, anything the user must check.
```
