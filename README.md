# Sprouts

**Growth systems built for small but mighty teams.** Sprouts (also known as Sprouts Media) is an AI growth lab based in Toronto, Ontario, Canada. We build agentic marketing tools for small teams at high-velocity businesses: free Claude skills, MCP tools and guides for growth and performance marketing. Our tools show their working, and raw customer data stays on your computer.

Website: [sprouts.fyi](https://sprouts.fyi)

## Claude skills

**Start here:** [Unslop: Growth Marketing](https://github.com/sproutsfyi/unslop-growth-marketing) finds and fixes AI slop in marketing copy. It runs on your computer and needs no account or key.

![Before and after: a Meta ad for a skincare serum. Unslop flags stock phrases and unsupported claims, then rewrites only the overlay text, headline and CTA. Slop Score 99 to 0. Fictional brand](https://raw.githubusercontent.com/sproutsfyi/unslop-growth-marketing/main/examples/01-meta-ad-creative-skincare/meta-ad-before-after.png)

| Tool | What it does | Needs |
|---|---|---|
| [Unslop: Growth Marketing](https://github.com/sproutsfyi/unslop-growth-marketing) | Finds and fixes AI slop in ads, landing pages, email, push, dashboards and decks | Nothing: no key |
| [ClipLens](https://github.com/sproutsfyi/cliplens) | YouTube, TikTok and Instagram links into checked transcripts, exact quotes and growth insights | No key; uv, Deno and ffmpeg |
| [Next Dollar](https://github.com/sproutsfyi/next-dollar) | Which channel, campaign, ad set or placement should get your next ad dollar | Free API key; files stay on your computer |
| [Creative Fatigue Decay Forecaster](https://github.com/sproutsfyi/creative-fatigue-decay-forecaster) | Which Meta ads are wearing out, why, and how many days each has before CPA breaks your target | Free API key; ad names hashed on your computer |
| [Competitor Ad Copy Gap Analysis](https://github.com/sproutsfyi/competitor-ad-copy-gap-analysis) | Hook and objection gaps against competitors on Meta and TikTok (US/CA, EN/FR), with 5 test briefs | Free API key; names hashed on your computer |

The first three are plugins. Add them all to Claude Code from one place:

```text
/plugin marketplace add sproutsfyi/sproutsfyi
/plugin install unslop-growth-marketing@sprouts
/plugin install cliplens@sprouts
/plugin install next-dollar@sprouts
```

Also: [KernRead](https://sprouts.fyi/kernread), a free, private Chrome extension for bionic-style reading.

## Free guides

- [Where to spend your next ad dollar](https://sprouts.fyi/guides/where-to-spend-your-next-ad-dollar)
- [How marginal CAC tells you where your next ad dollar goes](https://sprouts.fyi/guides/marginal-cac)
- [A beginner’s guide to building a social media strategy](https://sprouts.fyi/guides/social-media-strategy-for-small-business)
- [Small business marketing basics](https://sprouts.fyi/guides/small-business-marketing-basics)
- [The 70-20-10 rule for social media](https://sprouts.fyi/guides/70-20-10-social-media-rule)

Contact: gauravbatra@sprouts.fyi
