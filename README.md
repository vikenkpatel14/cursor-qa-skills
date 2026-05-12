# Cursor QA Skills

Custom Cursor AI agent skills built for mobile QA workflows — bug creation, JIRA refinement, RC revalidation, crash/root-cause analysis, sprint documentation, and Android build installation.

Built and used in production on a large consumer mobile app (iOS/Android, 2-week sprint cadence, weekly RC releases).

## What's inside

| Skill | Purpose |
|---|---|
| `bug-creation` | Format bug reports into team-standard JIRA tickets |
| `bug-origin-checker` | Determine if a bug found on a feature branch is pre-existing or introduced by the branch |
| `duplicate-bug-checker` | Search JIRA across projects for duplicates before filing |
| `github-auth-recovery` | Auto-recover GitHub CLI auth failures (SAML / token / scope) |
| `install-apk` | Install Android builds from local folders or Slack release channels via adb |
| `jira-story-context` | Fetch a JIRA story and translate it into plain language for QA |
| `jira-teamwork` | General JIRA workflows — search, transition, comment, sprint view, standup |
| `rc-revalidation-cards` | Find JIRA cards the current user tested in a fix version for RC revalidation |
| `root-cause-analysis` | Trace an RC bug back to the introducing PR and generate a shareable RCA |
| `sprint-confluence-doc` | Auto-generate sprint documentation tables on Confluence |
| `story-refinement-qa` | Prep QA-focused notes for refinement meetings |

## How it works

Each folder contains a `SKILL.md` file with YAML frontmatter (`name`, `description`) followed by step-by-step instructions for the Cursor agent. Cursor invokes the right skill based on trigger phrases described in each `description`.

## Customizing for your team

These skills reference generic placeholders. Search and replace these with your team's actual values:

| Placeholder | Replace with |
|---|---|
| `EXAMPLE-PROJ` | Your JIRA project key |
| `{BOARD_ID}` | Your JIRA board ID |
| `{SPRINT_ID}` | A JIRA sprint ID (for examples) |
| `{PROD_PAGE_ID}` / `{TEST_PAGE_ID}` | Your Confluence page IDs |
| `{YOUR_JIRA_SERVER_ID}` | Your Confluence-JIRA application link server ID |
| `your-jira-instance.com` | Your JIRA host |
| `your-org` | Your GitHub / Slack org slug |
| `customfield_XXXXX` / `customfield_YYYYY` | Your Epic Link / Epic Name custom field IDs |
| `/path/to/your/builds/` | Your local builds folder |
| `your.name@yourcompany.com` | Your work email |

## About

Built and maintained by Viken Patel — Senior Quality Engineer focused on mobile QA at scale.

- LinkedIn: [linkedin.com/in/vikenpatel14](https://linkedin.com/in/vikenpatel14)

## License

Personal / educational use. Adapt freely for your own QA workflows.
