# linkedin-job-search

A Claude skill that searches LinkedIn Jobs in a signed-in browser, reads every job description, and returns a short list of jobs that match your filters, with the title, company, location, compensation and LinkedIn link for each.

You sign in to LinkedIn yourself. Claude then runs the search, works through every results page, opens each job in your target locations, and checks its full description against your filters.

## What it does

- **Search:** runs a LinkedIn Jobs search across the whole US using a Boolean **SearchFilter**. Because LinkedIn's AI search treats the query loosely, the filter is checked again against each job's title and description.
- **Requirement filter:** leaves out any job whose description mentions a term from the **RequirementFilter**, for example `COBOL` or `DB2`.
- **Locations:** keeps only jobs in the listed cities, plus remote jobs.
- **Security clearance:** leaves out jobs that require a security clearance by default (`SecurityClearance: skip`). Set it to `include` to keep them; they're then marked "(requires clearance)".
- **Applied and saved jobs:** skips jobs you've already applied to or saved on LinkedIn.
- **Compensation:** reports the pay range from LinkedIn's job card or from the job description.
- **Date posted:** can limit the search to the past N days.
- **No page limit:** keeps going until LinkedIn runs out of results (usually about 40 pages, or 1,000 jobs).

## Defaults

| Parameter | Default |
|---|---|
| SearchFilter | `("software engineer" OR "software developer") AND ("C++" OR "Python" OR "Java" OR "SQL Server")` |
| RequirementFilter | `COBOL, DB2` |
| Locations | `Los Angeles, Chicago, New York, Boston, Miami, Remote` |
| SecurityClearance | `skip` |
| Date posted | any |

You can override any of them in your request, for example:

> Run the linkedin-job-search skill for jobs posted in the past 2 days, locations Seattle and Remote, SecurityClearance include.

## Requirements

- Claude with skills enabled, and a browser Claude can control. The skill is written for the built-in browser in the Claude desktop app.
- A LinkedIn account. You sign in yourself; the skill never types or asks for your password.

## Installation

The skill is the `linkedin-job-search/` folder, which contains `SKILL.md`.

- **Claude apps:** zip the `linkedin-job-search` folder and upload it as a skill in Claude's settings, where your plan allows custom skills.
- **Claude Code:** copy the folder to `~/.claude/skills/linkedin-job-search/` for personal use, or to `.claude/skills/linkedin-job-search/` in a project.

## How it works

1. Opens the LinkedIn Jobs search and checks that you're signed in.
2. Starts a scanner script in the page that runs in the background, because a single browser tool call is limited to about 45 seconds.
3. For each job card on each page, it:
   - skips jobs marked **Applied** or **Saved**, and jobs outside your locations, without opening them;
   - opens every other job and reads its full description;
   - checks the description against the filters and the security clearance setting;
   - records the pay range.
4. Clicks **Next** until LinkedIn has no more pages, checking progress every 30–40 seconds.
5. Reopens any job whose details didn't load, then reports the jobs that passed along with counts for each reason others were left out.

The full procedure, the matching rules and the scanner script are in [`linkedin-job-search/SKILL.md`](linkedin-job-search/SKILL.md).

## Limitations

- The skill depends on LinkedIn's current page layout. If LinkedIn changes it, the selectors in the script may need updating.
- LinkedIn's AI search returns a slightly different set of jobs on each run, so two runs close together can differ.
- Requirement terms are matched anywhere in the description, including "nice to have" sections.
- Location matching is by name. Suburbs listed under their own names, such as Santa Monica or Jersey City, aren't matched unless you add them.

## Responsible use

The skill is read-only: it never clicks Apply, Save, Dismiss or messaging, and never changes your profile or settings. It paces itself between pages, and stops and tells you if LinkedIn shows a CAPTCHA, security check or rate-limit page; it never tries to get past one. Automated use of LinkedIn may be restricted by [LinkedIn's User Agreement](https://www.linkedin.com/legal/user-agreement). You're responsible for making sure your use complies with it.

## License

[MIT](LICENSE)
