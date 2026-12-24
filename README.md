# Social media skills for AI agents

Agent Skills that research and build on live public data from TikTok, Instagram, Facebook, YouTube, Reddit, Threads, GitHub, LinkedIn and 34 more platforms. They work in Claude Code, Codex, Grok Build (formerly Cursor) and any agent that loads skills (SKILL.md). Each one does a job end to end: what to ask you, the calls in order, the method, the report and what it costs.

```sh
npx skills add SocialTapDev/social-media-skills
```

Then ask your agent in plain words: "What are Notion's and ClickUp's ads on Meta and LinkedIn saying right now, and which ones have been running longest?"

## Research skills

Your agent does the research now and hands you the report, every number linked to the post it came from.

| Skill | Ask | You get |
| --- | --- | --- |
| [Ad intelligence](skills/socialtap-ad-monitoring/SKILL.md) | "What are Notion's and ClickUp's ads on Meta and LinkedIn saying right now, and which ones have been running longest?" | A report per competitor: active ads by network, the longest-running ones, the offers, angles, hooks and calls to action they repeat, with each ad's link |
| [Creator outreach](skills/socialtap-creator-outreach/SKILL.md) |  | One sheet of creators with each one's published emails and phone numbers and the page each came from |
| [Trend discovery](skills/socialtap-trend-discovery/SKILL.md) | "What's trending on TikTok and Pinterest in the US this week that a skincare brand could jump on?" | The current trends by platform with the numbers that show how big and how new each one is, examples of each and the ones that fit your brand, with a post idea for each |
| [Creator discovery](skills/socialtap-creator-discovery/SKILL.md) | "Find 30 TikTok and Instagram creators in home workouts with 10k to 200k followers who'd fit our resistance bands, ranked by engagement." | One table of creators with their audience size, engagement rate, niches, audience countries where known and links, ranked by fit |
| [Brand monitoring](skills/socialtap-brand-monitoring/SKILL.md) | "Set up social listening for Linear: tell me every day what people say about it on Reddit, TikTok and Threads, and what needs a reply." | A report of new mentions with their links, sentiment toward the brand, the themes and what needs a reply, and a monitor that repeats it on a schedule |
| [Competitor analysis](skills/socialtap-competitor-analysis/SKILL.md) | "Compare our Instagram and TikTok (@acme) with @glossier and @rarebeauty: who posts more, what gets engagement and what we should copy." | A side-by-side scorecard per platform, each competitor's best posts and what they do differently, and a short list of moves for your brand |
| [Social media audit](skills/socialtap-social-media-audit/SKILL.md) | "Audit @acme's TikTok and Instagram and tell me the three things to fix first." | A graded audit per platform with the evidence, the best and worst posts and a prioritized list of fixes |
| [Outlier posts](skills/socialtap-outlier-posts/SKILL.md) | "Find the outlier videos on @mkbhd's channel from the last six months and tell me why they worked." | A ranked list with each post's multiple of its creator's median views, its hook and format, the patterns the winners share and ideas for what to make next |
| [Viral hooks](skills/socialtap-viral-hooks/SKILL.md) | "Pull the hooks from the TikToks about meal prep that blew up this month and write me ten hooks for my next videos." | The opening lines of the videos that broke out, quoted from their transcripts with each video's views and multiple, grouped by hook type, with new hooks for your topic |
| [Customer research](skills/socialtap-customer-research/SKILL.md) | "Research what small landlords complain about when they manage rentals: the pain points, the tools they use now and what they wish existed." | A research brief with ranked pain points, current alternatives and their complaints, buying signals and a bank of customer phrases, each with links |
| [Product research](skills/socialtap-product-research/SKILL.md) | "Find the best-selling heatless hair curlers on TikTok Shop and Amazon and tell me what buyers complain about." | A ranked table of products with sales, price and rating, the review themes that explain them, the gaps a new product could fill, and the videos that sell them |
| [Comment mining](skills/socialtap-comment-mining/SKILL.md) | "Mine the comments on Ali Abdaal's last ten videos: what do people ask, what do they complain about, and what would they pay for?" | The audience's questions, objections, pain points, requests and buying signals, ranked by how often they come up, with quotes and links |
| [Creator vetting](skills/socialtap-creator-vetting/SKILL.md) | "Vet @emmachamberlain for a sponsorship with our coffee brand: real engagement, past sponsors, anything risky." | A vetting report with the evidence and a go, caution or no-go recommendation |
| [Reddit monitoring](skills/socialtap-reddit-monitoring/SKILL.md) | "Find Reddit threads from the last week where people ask for a tool like ours (a CRM for freelancers) and tell me which ones to answer." | One table of matches with their links, buying intent and whether they already have a good answer, the ones worth answering first |
| [Content repurposing](skills/socialtap-content-repurposing/SKILL.md) | "Turn this YouTube video into a LinkedIn post, an X thread and three Shorts clips with timestamps." | The moments worth clipping with their timestamps, and a draft for each platform you names, every line traceable to what the speaker said |

## Build skills

Your agent builds the feature into your app, on the same API.

| Skill | Ask | It builds |
| --- | --- | --- |
| [Video intelligence](skills/socialtap-video-intelligence/SKILL.md) | "Build an endpoint that takes a YouTube or TikTok link and returns a timestamped summary, the claims it makes and how the comments react." | A pipeline that turns a video link into a timestamped summary, the claims it makes and the audience's reaction |
| [Analytics dashboards](skills/socialtap-analytics-dashboard/SKILL.md) | "Add a page to our app that tracks our creators' TikTok and Instagram followers and engagement every day, with a chart per account." | The scheduled fetch, the stored snapshots and the charts |
| [Clipper payouts](skills/socialtap-clipper-payouts/SKILL.md) | "Build the payout step for our clipping campaign: read each submitted video's views and work out what we owe each clipper at our CPM." | View tracking that stores dated readings and works out each payout |
| [Link-in-bio tools](skills/socialtap-link-in-bio/SKILL.md) | "When a user signs up with their TikTok or Instagram handle, prefill their page with their picture, bio, links and latest posts." | The sign-up step that fetches their profiles and recent posts and fills in the page |

## The API skill

[`socialtap`](skills/socialtap/SKILL.md) covers SocialTap itself: every endpoint, its parameters and price, errors and pagination. The others link to it.

## How they work

- **Live data.** Each skill gets its data from SocialTap, which reads the platform when your agent asks: posts, profiles, comments, transcripts, ads and more, in one schema on every platform.
- **Never out of date.** The skills are generated from the SocialTap catalog and published after every deploy, so each endpoint, parameter and price they name is the one the API serves today.
- **The cost first.** Each skill lists the price of every call, says what a run costs before a large one, and ends with what it spent. Failed requests are free.
- **Typed answers.** The research skills ask for analyses such as sentiment, buying intent and outlier scores on each item, so your agent filters thousands of comments or posts by their values instead of reading each one.
- **Run it again.** A research skill ends by offering a monitor: the same search on a schedule, reporting only what's new, by email or webhook.

## Install

```sh
npx skills add SocialTapDev/social-media-skills
npx skills add SocialTapDev/social-media-skills --skill socialtap-ad-monitoring
```

The second line installs one skill. `--skill socialtap` installs the API skill alone.

Or run `npx socialtap init`: it installs the `socialtap` skill and connects the SocialTap MCP server to your coding agents.

## Try it free

Connect the SocialTap MCP server (https://socialtap.dev/mcp/). Without a key it answers 25 requests a day, enough to try a step. A new account starts with 100 free credits: [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-social-media-skills).

## More

- Get an API key: [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-social-media-skills)
- Use cases, with a typical month priced: [socialtap.dev/use-cases/](https://socialtap.dev/use-cases/?ref=gh-social-media-skills)
- Docs for agents: https://socialtap.dev/llms.txt
- The same skills on the site: https://socialtap.dev/.well-known/agent-skills/index.json
- MCP server: https://github.com/SocialTapDev/socialtap-mcp
- SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node) · [Python](https://github.com/SocialTapDev/socialtap-python) · [Go](https://github.com/SocialTapDev/socialtap-go)

---

This repository is generated from the SocialTap catalog. Questions: support@socialtap.dev.
