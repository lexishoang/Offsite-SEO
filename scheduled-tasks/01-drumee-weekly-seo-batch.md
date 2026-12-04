# Scheduled task: Drumee weekly SEO batch (on-site blog)

| Field | Value |
|---|---|
| Schedule | Every Monday 08:39, Asia/Ho_Chi_Minh (`CRON_TZ=Asia/Ho_Chi_Minh 39 8 * * 1`) |
| Mode | Resumes a persistent Claude Code cloud session (environment "Drumee SEO agent") |
| Working folder | `/home/user/drumee-seo-agent` (this repo's `drumee-blog-agent/`) |
| Skills used | `drumee-weekly-seo`, `drumee-product-series` (in `drumee-blog-agent/.claude/skills/`), built on the base skills in `base/` |
| Needs | CMS admin credentials (given in the session, never committed), env vars listed in `drumee-blog-agent/SETUP.md` |

To recreate it in a new environment, copy `drumee-blog-agent/` to `/home/user/drumee-seo-agent` (or change the path below), then create a scheduled task with the prompt below.

## Prompt (verbatim)

```text
Scheduled weekly run (Monday 8:39 ICT): generate this week's Drumee SEO batch, PUBLISH it on blog.drumee.com, and report to the client.

Work in /home/user/drumee-seo-agent. First read CLAUDE.md. These sections override older notes, newest first:
- **"Client clarifications 2026-11-24"** and the notes below it
- "Positioning: SaaS-first (2026-11-23)"
- "Blog conversion CTA"
- "Product & Engineering series"
- "Rules updated 2026-11-16"

Then read:
- inputs/brand_dna.md (top positioning block)
- research/writer_brief.md (incl. "News posts", "Categories and layouts", "CTA", "How to write in the SaaS-first direction" and "Two versions box")
- research/writer_brief_cms.md
- .claude/skills/drumee-weekly-seo/SKILL.md (incl. "SaaS-first direction")

Follow the skill in "weekly" mode for the current ISO week.

**Direction:** Drumee has two versions:
- **Drumee Cloud** (hosted at app.drumee.com, self-serve, $1 first month): main focus, ~70% of content. Competitors: Slack, Notion, Google Drive/Workspace.
- **Drumee Sovereign Node** (on the customer's own infrastructure, on sale via contact sales): ~30% of content.

Name both clearly whenever deployment comes up. Never promise a free/self-serve download, and never write "self-hosted edition coming soon". Product docs live at https://docs.drumee.com.

**Do NOT edit older published posts** (client decision): apply the rules to new posts only.

1. **News:** scan the last 7 days (privacy/GDPR, cybersecurity, data sovereignty, SaaS workspace and collaboration tools such as Slack, Notion, Google Workspace, Microsoft Teams). Score candidates, pick 2–3, and write ONE SEO-optimized post per story (category News, `news` object in images.json).
2. **Industry:** take the next 2 rows of research/saas_content_plan.md (12-week plan with the 70/30 mix rule; every row is a new post) and mark them done.
   - Fair competitor comparisons on workflow fit; no prices or savings.
   - Add a scene in scripts/scenes*.mjs using real Drumee UI screenshots (brand/ui/v2026-11 via shot()) and real competitor logos.
3. **Product & Engineering:** run the `drumee-product-series` skill for 1–2 posts. Run `python3 scripts/docs_watch.py` first. Truth rules are in research/product_update_2026-11/BRIEF.md, with its 2026-11-24 update. Categories: Product or Engineering.
4. **Conversion CTA (every post):** the Conclusion ends with the $1 team offer, linked exactly to https://drumee.com/team-1usd?offer=TEAM1_BLOG&utm_campaign=blog_1usd&utm_source=drumee_blog&utm_medium=blog (cms_publish.py adds it if missing).
   - The offer runs until **31 Dec 2026**. In the run before that date (21 Dec), ask the client which CTA to use afterwards.
   - Check that drumee.com/team-1usd shows the 31 Dec deadline; report it if not.
   - Check that the blog CTA button (CMS News page → `cta`) still points to the offer link, labelled "Start your team for $1"; if not, fix it and publish the News page.
5. **Images:** `node scripts/render_images.mjs <specs>`, then `python3 scripts/place_shots.py` for posts that use screenshots, then `python3 scripts/to_webp.py`. Every post uses the same light background with its content-type layout. Look at every hero and demo before loading.
6. **Check:**
   - fact-check every new article and link-check its external links (fix 404s)
   - lint it (the word minimum in lint_content.py does not apply to Product/Engineering posts)
   - grep for banned phrases and for "self-hosted edition coming soon"
   - check the two versions are stated correctly
7. **Publish:**
   - log in with scripts/cms_login.sh using the admin credentials from this conversation
   - run `scripts/cms_publish.py --publish <md files>`, then `scripts/cms_reading_time.py <slugs>`
   - check that each live page returns 200 and contains the team-1usd link
8. **Curate:** run `scripts/cms_curate.py --pinned <Drumee Product post> --picks <top Industry>,<top Product>,<top News>`. Rotate the pinned post week to week (mostly Cloud posts, a Sovereign Node post now and then, about 30%).
9. **Visibility + Pulse** (https://claude.ai/artifact/1hwvUU8Lr9zQvoiLsNqmbM):
   - crawl both sites with the AEO audit
   - run the AI-citation check on inputs/prompts_saas.csv (plus the kept prompts) and the top keywords of inputs/keywords_saas.csv
   - run `scripts/build_pulse.py`, upload the changed CSVs, update the datasets and delete the old blobs
   - refresh aeo_next_steps.csv, platforms.csv and pitches.csv (datasets `aeo_next`, `backlinks` and `pitches`)
10. **Off-site:** follow reports/backlinks/backlink_schedule.md for this week (70/30 Cloud/Sovereign):
    - write reports/backlinks/week-<week>.md with the week's tasks and pointers to the listing copy (reports/next-steps/listings-copy-pack.md)
    - prepare one guest draft or roundup outreach email
    - draft this week's 2–3 Quora answers from reports/backlinks/quora_plan.csv into reports/backlinks/quora_answers_<week>.md (helpful answer first, disclosure, max 1 blog link, no cost claims, two-version line where relevant)
    - link-check the "live" rows in reports/backlinks/listings_status.csv
11. **Wrap up:** run `python3 scripts/docs_watch.py --update` only if the docs site answered (never overwrite the snapshot with an empty crawl), rebuild final/, update the tracker (and the "Covered" list in the product-series skill), write reports/weekly/<week>.md and delete the CMS token.

End with a Monday summary for the client (in Vietnamese if they wrote Vietnamese last):
- what was published (titles, categories, live links), with the Product & Engineering posts separate, plus VERIFY items
- CTA status
- the pinned post and Editor's Picks
- SEO/AEO scores and AI visibility vs last week (SaaS prompts)
- the top 3 AEO next steps
- this week's off-site tasks from the backlink schedule and the Quora answers, with the copy ready to paste, plus listings, reviews and Quora answers live so far
```
