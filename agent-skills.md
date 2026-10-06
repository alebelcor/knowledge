# Agent Skills

Skills are reusable capabilities for AI agents. They provide procedural knowledge that helps agents accomplish specific tasks more effectively. Think of them as plugins or extensions that enhance what your AI agent can do.

Install and discover skills (across different [agent harnesses](https://en.wikipedia.org/wiki/Agent_harness)) with the `skills` CLI.

```bash
pnpx skills add <package> # install a skill package
pnpx skills add <package>@<skill-name> # install a specific skill from a package
pnpx skills remove # interactive removal of skills
pnpx skills update --global --yes # update all skills
pnpx skills list --global # list global skills
pnpx skills --help # see all commands and options
```

## Global

```bash
skills=(
	# https://github.com/addyosmani/agent-skills/blob/main/skills/api-and-interface-design/SKILL.md
	addyosmani/agent-skills@api-and-interface-design

	# https://github.com/addyosmani/agent-skills/blob/main/skills/code-simplification/SKILL.md
	addyosmani/agent-skills@code-simplification

	# https://github.com/addyosmani/agent-skills/blob/main/skills/debugging-and-error-recovery/SKILL.md
	addyosmani/agent-skills@debugging-and-error-recovery

	# https://github.com/addyosmani/agent-skills/blob/main/skills/doubt-driven-development/SKILL.md
	addyosmani/agent-skills@doubt-driven-development

	# https://github.com/addyosmani/agent-skills/blob/main/skills/frontend-ui-engineering/SKILL.md
	addyosmani/agent-skills@frontend-ui-engineering

	# https://github.com/addyosmani/agent-skills/blob/main/skills/observability-and-instrumentation/SKILL.md
	addyosmani/agent-skills@observability-and-instrumentation

	# https://github.com/addyosmani/agent-skills/blob/main/skills/performance-optimization/SKILL.md
	addyosmani/agent-skills@performance-optimization

	# https://github.com/addyosmani/agent-skills/blob/main/skills/security-and-hardening/SKILL.md
	addyosmani/agent-skills@security-and-hardening

	# https://github.com/addyosmani/agent-skills/blob/main/skills/source-driven-development/SKILL.md
	addyosmani/agent-skills@source-driven-development

	# https://github.com/addyosmani/web-quality-skills/tree/main/skills
	addyosmani/web-quality-skills

	# https://github.com/anthropics/knowledge-work-plugins/blob/main/engineering/skills/system-design/SKILL.md
	anthropics/knowledge-work-plugins@system-design

	# https://github.com/anthropics/knowledge-work-plugins/blob/main/engineering/skills/testing-strategy/SKILL.md
	anthropics/knowledge-work-plugins@testing-strategy

	# https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md
	anthropics/skills@frontend-design

	# https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
	anthropics/skills@skill-creator

	# https://github.com/cloudflare/skills/blob/main/skills/cloudflare/SKILL.md
	cloudflare/skills@cloudflare

	# https://github.com/cloudflare/skills/blob/main/skills/workers-best-practices/SKILL.md
	cloudflare/skills@workers-best-practices

	# https://github.com/cloudflare/skills/blob/main/skills/wrangler/SKILL.md
	cloudflare/skills@wrangler

	# TODO: somehow this is no longer available through the `skills` CLI: pnpx skills add cursor/plugins --list
	# disable-model-invocation: true
	# https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md
	# cursor/plugins@unslop

	# TODO: somehow this is no longer available through the `skills` CLI: pnpx skills add cursor/plugins --list
	# disable-model-invocation: true
	# https://github.com/cursor/plugins/blob/main/pstack/skills/principle-type-system-discipline/SKILL.md
	# cursor/plugins@principle-type-system-discipline

	# TODO: somehow this is no longer available through the `skills` CLI: pnpx skills add cursor/plugins --list
	# disable-model-invocation: true
	# https://www.skills.sh/cursor/plugins/typescript-best-practices
	# cursor/plugins@typescript-best-practices

	# https://github.com/emilkowalski/skills/blob/main/skills/apple-design/SKILL.md
	emilkowalski/skills@apple-design

	# https://github.com/emilkowalski/skills/blob/main/skills/emil-design-eng/SKILL.md
	emilkowalski/skills@emil-design-eng

	# https://github.com/getsentry/skills/blob/main/skills/commit/SKILL.md
	getsentry/skills@commit

	# https://github.com/mattpocock/skills
	mattpocock/skills

	# https://github.com/mcollina/skills/blob/main/skills/typescript-magician/SKILL.md
	mcollina/skills@typescript-magician

	# https://github.com/vercel-labs/agent-skills/blob/main/skills/react-best-practices/SKILL.md
	vercel-labs/agent-skills@vercel-react-best-practices

	# https://github.com/vercel-labs/agent-skills/blob/main/skills/composition-patterns/SKILL.md
	vercel-labs/agent-skills@vercel-composition-patterns

	# https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md
	vercel-labs/agent-skills@web-design-guidelines

	# https://github.com/vercel-labs/skills/blob/main/skills/find-skills/SKILL.md
	vercel-labs/skills@find-skills

	# https://github.com/wshobson/agents/blob/main/plugins/javascript-typescript/skills/modern-javascript-patterns/SKILL.md
	wshobson/agents@modern-javascript-patterns

	# https://github.com/wshobson/agents/blob/main/plugins/javascript-typescript/skills/typescript-advanced-types/SKILL.md
	wshobson/agents@typescript-advanced-types
)

for item in "${skills[@]}"; do pnpx skills add "$item" --global; done
```

## Local

```bash
skills=(
	# -----------------------------------------------------------------------
	# Hono
	# -----------------------------------------------------------------------

	# https://www.skills.sh/honojs/skills/hono
	honojs/skills@hono

	# -----------------------------------------------------------------------
	# Marketing
	# -----------------------------------------------------------------------

	# https://www.skills.sh/coreyhaines31/marketingskills/ad-creative
	coreyhaines31/marketingskills@ad-creative

	# https://www.skills.sh/coreyhaines31/marketingskills/ads
	coreyhaines31/marketingskills@ads

	# https://www.skills.sh/coreyhaines31/marketingskills/ai-seo
	coreyhaines31/marketingskills@ai-seo

	# https://www.skills.sh/coreyhaines31/marketingskills/content-strategy
	coreyhaines31/marketingskills@content-strategy

	# https://www.skills.sh/coreyhaines31/marketingskills/copy-editing
	coreyhaines31/marketingskills@copy-editing

	# https://www.skills.sh/coreyhaines31/marketingskills/copywriting
	coreyhaines31/marketingskills@copywriting

	# https://www.skills.sh/coreyhaines31/marketingskills/image
	coreyhaines31/marketingskills@image

	# https://www.skills.sh/coreyhaines31/marketingskills/product-marketing
	coreyhaines31/marketingskills@product-marketing

	# https://www.skills.sh/coreyhaines31/marketingskills/programmatic-seo
	coreyhaines31/marketingskills@programmatic-seo

	# https://www.skills.sh/coreyhaines31/marketingskills/schema
	coreyhaines31/marketingskills@schema

	# https://www.skills.sh/coreyhaines31/marketingskills/seo-audit
	coreyhaines31/marketingskills@seo-audit

	# https://www.skills.sh/coreyhaines31/marketingskills/site-architecture
	coreyhaines31/marketingskills@site-architecture

	# https://www.skills.sh/coreyhaines31/marketingskills/social
	coreyhaines31/marketingskills@social

	# -----------------------------------------------------------------------
	# Node.js
	# -----------------------------------------------------------------------

	# https://www.skills.sh/mcollina/skills/node
	mcollina/skills@node

	# -----------------------------------------------------------------------
	# Playwright
	# -----------------------------------------------------------------------

	# https://www.skills.sh/currents-dev/playwright-best-practices-skill/playwright-best-practices
	currents-dev/playwright-best-practices-skill@playwright-best-practices

	# -----------------------------------------------------------------------
	# React Router
	# -----------------------------------------------------------------------

	# https://www.skills.sh/remix-run/react-router/react-router
	remix-run/react-router@react-router

	# https://www.skills.sh/sergiodxa/agent-skills/frontend-react-router-best-practices
	sergiodxa/agent-skills@frontend-react-router-best-practices

	# -----------------------------------------------------------------------
	# shadcn/ui
	# -----------------------------------------------------------------------

	# https://www.skills.sh/google-labs-code/stitch-skills/shadcn-ui
	google-labs-code/shadcn-ui@shadcn-ui

	# https://www.skills.sh/shadcn-ui/ui
	shadcn-ui/ui

	# -----------------------------------------------------------------------
	# Tailwind CSS
	# -----------------------------------------------------------------------

	# https://www.skills.sh/wshobson/agents/tailwind-design-system
	wshobson/agents@tailwind-design-system
)

for item in "${skills[@]}"; do pnpx skills add "$item"; done
```

## Links

- [The Open Agent Skills Ecosystem](https://www.skills.sh)
- [`skills` documentation](https://www.skills.sh/docs)
