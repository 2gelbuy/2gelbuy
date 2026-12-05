### Hi, I'm Tugelbay

I build agent skills, browser extensions and small local-first tools, mostly for marketing and SEO work in Kazakhstan and Central Asia. Most of my day runs through coding agents: Claude Code, Codex and Grok Build.

**Agent skills**
- [google-yandex-2gis-local-seo-skill](https://github.com/2gelbuy/google-yandex-2gis-local-seo-skill): audits business listings on Google Business Profile, Yandex Business and 2GIS. On [skills.sh](https://skills.sh/2gelbuy/google-yandex-2gis-local-seo-skill), MIT.
- [kz-marketing-skills](https://github.com/2gelbuy/kz-marketing-skills): four skills for selling in Kazakhstan, covering the Kaspi marketplace, map listings, advertising law, and search and social channels. Facts are dated and linked to official sources. MIT.

Both install in one command for Claude Code and Grok Build (`grok plugin install 2gelbuy/<repo> --trust`), and CI checks them against a clean Grok Build with:

- [grok-skills-check](https://github.com/2gelbuy/grok-skills-check): a GitHub Action that installs a skills repo into a clean Grok Build and fails on two things Grok accepts silently: a skill with no description (Grok uses the first paragraph of the body instead, so the skill fires on the wrong requests) and two skills with the same name.
- [grok-ready](https://github.com/2gelbuy/grok-ready): a weekly report on which popular agent skill repos install cleanly in Grok Build, with the one-file fix for those that don't.

**Browser extensions**
- [AyaMir](https://github.com/2gelbuy/ayamir): a local-first Pomodoro timer, task list and site blocker. No accounts, no cloud. MIT, [konabayev.com/ayamir](https://konabayev.com/ayamir).
- [SnapPage](https://github.com/2gelbuy/snappage): full-page screenshots that never leave the browser.

**Open data and examples**
- [website-crawler-benchmark-2026-data](https://github.com/2gelbuy/website-crawler-benchmark-2026-data): raw observations from four controlled website crawler runs.
- [apify-mcp-workflow-examples](https://github.com/2gelbuy/apify-mcp-workflow-examples): runnable TypeScript examples for Apify MCP workflows.

**Writing:** [konabayev.com](https://konabayev.com) · [Dev.to](https://dev.to/2gelbuy)
