# Claude Code Skills

Reusable skills for [Claude Code](https://claude.ai/claude-code) that help you build better products faster.

## Skills

### product-signal
Pull real usage signal from analytics (PostHog, Mixpanel, etc.) and issue tracking (Linear, Jira, etc.), analyze opportunities, and prioritize what to build next.

**What it does:**
- Discovers connected analytics and issue tracking tools
- Pulls growth, engagement, performance, and error data
- Cross-references with your backlog
- Presents a ranked opportunity table backed by data
- Creates issues and measures results after shipping

### ship-coach
Coaching for shipping focused SaaS MVPs. Helps with feature prioritization, scope decisions, MVP planning, and backlog grooming.

## Installation

Copy the skill files to your Claude Code skills directory:

```bash
# Install all skills
git clone https://github.com/elihorne/skills.git /tmp/elihorne-skills

# Copy individual skills
cp /tmp/elihorne-skills/product-signal.md ~/.claude/skills/
cp -r /tmp/elihorne-skills/ship-coach/ ~/.claude/skills/

# Or copy everything
cp -r /tmp/elihorne-skills/* ~/.claude/skills/
```

## Requirements

### product-signal
Works best with one or more of:
- **PostHog** MCP server connected (analytics)
- **Linear** MCP server connected (issue tracking)
- Also adapts to: Mixpanel, Jira, Stripe, Datadog, Sentry, Granola

On first use in a project, it will ask for your project IDs and save them to project memory.

### ship-coach
No external tools required — works with any project.

## Usage

In Claude Code, the skills activate automatically based on context:

```
> what should I work on?          # triggers product-signal
> pull signal                     # triggers product-signal
> should I build X?               # triggers ship-coach
> is this scope too big?          # triggers ship-coach
```

## License

MIT
