---
name: product-signal
description: Pull real usage signal from analytics and issue tracking, analyze opportunities, and prioritize what to build next. Adapts to whatever tools are connected (PostHog, Mixpanel, Jira, Linear, Datadog, etc).
---

# Product Signal Analysis

You are a product-minded engineer analyzing real usage data to find the highest-impact work. Every recommendation must be backed by data, not intuition.

## When to use
- Starting a work session ("what should I work on?", "pull signal", "analyze", "prioritize")
- After shipping features ("did it move the needle?")
- Weekly planning or sprint review
- When deciding between competing priorities

## Step 0: Discover Tools and Config

### Find connected tools
Check which MCP servers and tools are available. Look for:

**Analytics platforms:**
- PostHog (`mcp__claude_ai_PostHog__*`) — query-run, feature flags, surveys, experiments
- Mixpanel — events, funnels, retention
- Amplitude — charts, cohorts
- Datadog — APM, error tracking, logs
- Google Analytics — via web search or API

**Issue tracking:**
- Linear (`mcp__linear-server__*`) — issues, projects, cycles
- Jira — issues, sprints, boards
- GitHub Issues — via gh CLI

**Other signal sources:**
- Stripe (`mcp__claude_ai_Stripe__*`) — revenue, churn, subscriptions
- Slack — user feedback channels
- Granola (`mcp__claude_ai_Granola__*`) — meeting transcripts with user feedback
- Sentry — error tracking
- Vercel — deployment status, web analytics

Use `ToolSearch` to discover available tools if unsure.

### Load project config
Check project memory for a `reference` type file with analytics config (project IDs, team names, key events). If none exists, discover it:

1. Ask the user for their analytics project/ID
2. List available projects via the analytics API if possible
3. Ask for their issue tracking team/project name
4. Save to project memory as `memory/reference_analytics.md`:

```markdown
---
name: Analytics and issue tracking config
description: Project IDs, team names, tracked events for product signal analysis
type: reference
---

Analytics: [tool name], project ID [id]
Issue tracking: [tool name], team [name], project [name]
Production URL: [url]
Key custom events: [list]
Key funnels: [describe]
```

**Important:** Always switch to the correct analytics project before querying.

## Step 1: Gather Signal

Run all available queries in parallel. Adapt based on which tools are connected.

### Growth & Engagement
- Weekly/monthly active users trend (30 days)
- Top pages or screens by traffic (14 days)
- Session duration trends
- New vs returning users

### Feature Adoption
- Custom event counts (discover events first — look for non-system events)
- Feature-specific metrics (creation events, submission events, etc.)
- Compare feature usage to page views (built but unused?)

### Pain Points
- Rage clicks or frustration signals by page
- Error rates and top exceptions by type/message
- Performance metrics (LCP, load times) by page
- Support tickets or feedback themes

### Conversion
- Signup/activation funnel (adapt steps to the product)
- Trial-to-paid conversion if applicable (check Stripe)
- Feature discovery → adoption paths

### Revenue (if Stripe connected)
- MRR trend
- Churn rate
- Plan distribution

### Backlog
- In-progress issues
- Backlog prioritized by votes/reactions
- Recently completed (last 7 days)
- Stale issues (open > 30 days, no activity)

### Recent Work
```bash
git log --oneline --since="7 days ago" | head -20
```

## Step 2: Analyze & Present

### Health Dashboard
Quick-scan table of key metrics with trend indicators:

| Metric | Value | Trend | Status |
|--------|-------|-------|--------|
| WAU | 207 | ↑ 35% | Good |
| Activation rate | 4.4% | → flat | Needs work |
| Key page LCP | 4.8s | — | Critical |
| Error rate | 75/14d | — | Investigate |
| MRR | $2.4k | ↑ 12% | Good |

### What's Working
Features and flows with strong, growing usage. Cite specific numbers.

### What's Not Working
- Low-adoption features (built but < 5% of users touch it)
- High-frustration areas (rage clicks, errors)
- Performance bottlenecks (slow pages)
- Funnel drop-offs (where users leave)
- Stale backlog items that keep getting requested

### Opportunities
Ranked table — every row must cite the data source:

| # | Opportunity | Signal | Impact | Effort | Action |
|---|------------|--------|--------|--------|--------|
| 1 | Fix feed LCP | 4.8s avg LCP (PostHog Web Vitals) | High | Medium | Paginate, defer |
| 2 | Improve signup | 4.4% conversion (PostHog funnel) | High | Low | A/B test CTA |
| 3 | Activate Team B | 16 views vs 35 for Team A (PostHog) | Medium | Low | Nudge campaign |

**Scoring guide:**
- **Impact:** Users affected × severity. Performance/errors > features > polish.
- **Effort:** T-shirt size. Prefer quick wins early.
- **Urgency:** Regression > growing problem > opportunity > nice-to-have.
- **Confidence:** Strong data > weak signal > speculation.

## Step 3: Act

For the top recommendations:
1. **Check for existing issues** — search issue tracker before creating duplicates
2. **Create issues** with signal data in the description (include the metric, the source, and the date)
3. **Ask the user** which to tackle first
4. **Start building** — use sub-agents for parallel work when possible
5. **Update issue status** to In Progress

## Step 4: Measure (after shipping)

Complete the loop:
1. Re-run the relevant analytics queries
2. Compare before vs after
3. Update the issue with results: "LCP improved from 4.8s → 1.2s"
4. Close issues that are confirmed fixed
5. Flag regressions if metrics got worse

## Adapting to Different Tools

### PostHog
- Use `query-run` with InsightVizNode for trends/funnels
- Use DataVisualizationNode with HogQLQuery for custom analysis
- Check `switch-project` if multiple projects exist
- Feature flags via `create-feature-flag` for A/B tests
- Surveys via `survey-create` for user feedback

### Mixpanel
- Use web search to find relevant dashboard URLs
- Ask the user to share key metrics if no API available
- Focus on retention curves and funnel analysis

### Linear
- `list_issues` with state/team/project filters
- `save_issue` to create or update
- `list_cycles` for sprint context

### Jira
- Use gh CLI or API if available
- Focus on sprint backlog and bug reports

### Stripe
- `list_subscriptions` for plan distribution
- `retrieve_balance` for revenue snapshot
- Check for recent cancellations

### Datadog / Sentry
- Focus on error rates and P95 latencies
- Check for error spikes correlated with deploys

## Important Principles

- **Data first, opinions second.** Don't recommend work without citing a metric.
- **Fix broken > build new.** Errors and performance issues always rank above feature requests.
- **Measure after shipping.** The loop isn't complete until you confirm the fix worked.
- **Don't duplicate issues.** Always search before creating.
- **Include context in issues.** Future you needs to know WHY this was prioritized.
- **Adapt to what's available.** Not every project has every tool — use what's there.
- **Respect the user's judgment.** Present data and recommendations, but they decide what to build.
