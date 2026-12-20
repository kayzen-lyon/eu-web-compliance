<h1 align="center">eu-web-compliance</h1>

<p align="center">
  <a href="https://eu-web-compliance.kayzen-lyon.com"><img src="https://img.shields.io/badge/Site-eu--web--compliance.kayzen--lyon.com-B7481F" alt="Site : eu-web-compliance.kayzen-lyon.com"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-MIT-1F3B61" alt="Licence : MIT"></a>
  <a href="https://eu-web-compliance.kayzen-lyon.com"><img src="https://img.shields.io/badge/Plateformes-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Copilot%20%C2%B7%20Cursor-0BBE6D" alt="Plateformes : Claude Code · Codex · Copilot · Cursor"></a>
</p>

<p align="center">
  <a href="https://eu-web-compliance.kayzen-lyon.com"><img src="docs/captures/apercu-site.png" alt="Screenshot of the eu-web-compliance website" width="860"></a>
</p>

[Version française](README.fr.md)

A skill for AI coding agents: make the code of a website meet the European obligations that apply to it, from the first line written.

> **Project status: version 1.1.5.** The skill can be installed and used. It has not been reviewed by a lawyer, a data protection professional or an accessibility auditor; treat its output as help, not as an audit or legal advice.

## What the skill covers

| Domain | Reference texts |
|--------|-----------------|
| Accessibility | European Accessibility Act, EN 301 549, WCAG 2.2 level AA, national frameworks such as the French RGAA |
| Data protection | GDPR, ePrivacy Directive, national guidance on cookies and trackers |
| Artificial intelligence | EU AI Act, mainly the transparency duties of Article 50 |
| Security | ANSSI guides, completed by OWASP |
| Consumer and information law | Legal notice, online sales, withdrawal function, prices, DSA |

Scope: EU law and French law are verified. Each of the other 26 Member States has a file that states plainly what has and has not been verified: Germany is partly verified, the others not yet, and the EU baseline applies until they are.

The skill does three things: it works out which obligations apply to the project, has the agent write compliant code from the start, then checks the result while separating what is proven from what a person still has to verify.

## What the skill does not do

It does not guarantee that a website is legally compliant, and it replaces neither an accessibility audit, nor a data protection officer, nor a lawyer. Some accessibility criteria need human judgement, and the legal qualification of a service is a matter for a legal professional. Reports say so and list the points left for human review.

The skill is reviewed by an AI agent using specialised tools. No legal professional or accessibility auditor has reviewed it yet; independent review is welcome.

## What this skill adds

It was built from four open skills, credited in [NOTICE.md](NOTICE.md): each is good at its own subject, and none of them was copied as is (0.7 % of shared text, measured). What this skill adds:

| | Before: the four source skills, each on its own | This skill |
|---|---|---|
| Scope | One subject each: RGAA accessibility, French public-sector practices, AI Act, Copilot instructions | Five domains in one place: accessibility, data protection, AI Act, security, consumer law, with legal documents |
| Which rules apply | Left to the reader | An applicability matrix of 62 obligations, computed from a project profile; each one marked mandatory or recommended |
| Sources | Partly cited | Every rule ends with its official source; every date and version sits in one file, each with a source read and dated in `references/sources.json`; unconfirmed facts go to `OPEN-QUESTIONS.md`, not into the rules |
| Checking the result | Mostly checklists, one subject at a time | Four scripts that load the pages in a real browser: accessibility (axe-core and checks of its own), trackers set before consent, security headers, content (legal pages, AI disclosures, withdrawal function), merged into one report with verdicts C / NC / NA / NT |
| Proof that the checks work | No measured test sites | Six example sites, each in a fixed and a faulty version: zero non-conformity on every fixed version, every defect detectable from code reported on the faulty ones, as a non-conformity or as a point to review ([results](docs/evaluation/results.md)) |
| Ready-made parts | Code examples | Accessible components ready to paste: consent banner and loader, AI chat and AI content notices, order step, withdrawal function, price reduction display |
| Countries | France | EU law and French law verified; one file per Member State saying what is and is not verified |
| Agents | One tool each | Claude Code (skill or plugin), Codex and any agent that reads `AGENTS.md`, GitHub Copilot, Cursor |

Where a source skill goes further, use it alongside: Rails and DSFR examples (`Isalafont/claude-skill-rgaa-dev`), obligations of AI providers for general-purpose and high-risk systems (`morellid/ai-act-skill`).

In an end-to-end test, fresh agents built the same small websites with and without the skill. Without it, an online tea shop had 122 non-conformities found by the checkers and no withdrawal function; with it, the three sites built had none left after the checkers' own false positive was fixed. The briefs are in [docs/evaluation/](docs/evaluation/README.md).

## Installation

The repository is <https://github.com/kayzen-lyon/eu-web-compliance>. Whatever the method, the skill's folder must be named `eu-web-compliance`, the `name` of its `SKILL.md`.

**Claude Code, as a plugin.** In a session:

```text
/plugin marketplace add kayzen-lyon/eu-web-compliance
/plugin install eu-web-compliance@eu-web-compliance
```

**Claude Code, as a personal skill.** Clone into your skills folder (or into `.claude/skills/` of one project):

```bash
git clone https://github.com/kayzen-lyon/eu-web-compliance.git ~/.claude/skills/eu-web-compliance
```

**Codex.** Clone into the user skills folder (or into `.agents/skills/` of one project):

```bash
git clone https://github.com/kayzen-lyon/eu-web-compliance.git ~/.agents/skills/eu-web-compliance
```

**The `skills` CLI.** It finds the `SKILL.md` at the root of the repository and installs it for the agent you name (`claude-code`, `codex`, `cursor`, `github-copilot`, among others); `-g` installs it for all your projects:

```bash
npx skills add kayzen-lyon/eu-web-compliance -a codex
```

**GitHub Copilot, Cursor and other agents that read `AGENTS.md`.** Vendor the skill in the project (for example in `.vendor/eu-web-compliance/`) and copy the matching pointer file: see [adapters/README.md](adapters/README.md) and part A of [AGENTS.md](AGENTS.md).

**Browser checks.** The Python scripts need only Python 3.8 or later. The checks that load pages in a browser (`scripts/*.mjs`) need Node 20 or later and the dependencies installed once, inside the skill's folder:

```bash
cd ~/.claude/skills/eu-web-compliance   # or wherever the skill is installed
npm install
npx playwright install chromium         # only if no Chromium, Chrome or Edge is found
```

For a plugin install, the folder is the plugin's installed copy under `~/.claude/plugins/`.

## Using the skill

Once installed, the agent loads the skill when a task concerns a website for the European market; you can also name it. Examples of requests:

- "Build the landing page and contact form for my bakery in Lyon, with Matomo analytics and a cookie banner." The agent asks a few scoping questions once (who runs the site, what it sells, which data it collects), writes `compliance/profile.json`, then builds to the rules that apply.
- "We are adding a support chatbot built on a model API to our online shop: what do we have to show visitors?" The agent checks the AI Act stop list, applies the transparency rules and uses the reference chat notice.
- "Audit the site in `dist/` before we go live." The agent runs the checks, then lists what is non-conformant, what blocks people, and what a person must still verify.

To run every check yourself, from the root of the website project, on the built pages or on a running local server:

```bash
node <skill folder>/scripts/check-all.mjs dist --project .
node <skill folder>/scripts/check-all.mjs http://localhost:3000 --project . --profile compliance/profile.json
```

The report is written to `compliance/reports/compliance-report-YYYY-MM-DD.md`, with a `.json` twin for continuous integration. An empty list of findings does not mean the site is compliant: read the "not tested" part of the report.

## Other ways in: terminal, GitHub Action, MCP server

All of them go through the same checkers (`scripts/check-all.mjs`) and the same files (`references/`, `templates/`) as the skill. None of them says that a site is compliant. The starting audit, what is delivered and what remains are in [docs/ROADMAP.md](docs/ROADMAP.md) (in French).

**Command line.** From the root of the website project (Node 20 or later; Python 3.8 or later for `init` and `qualify`):

```bash
npx github:kayzen-lyon/eu-web-compliance audit dist
```

| Command | Purpose |
|---------|---------|
| `audit <folder or URL>` | Runs the four checkers and writes the report in `compliance/reports/` (same options as `check-all.mjs`) |
| `init` | Asks the scoping questions in the terminal and writes `compliance/profile.json`; press Enter when you do not know, nothing is invented |
| `qualify [profile]` | Prints the matrix of obligations |
| `template [name]` | Lists the templates, prints one, or copies it with `--out` |
| `rule <tag>` | Finds the rules that cite a source, for example `rule "RGAA 11.1"` |
| `mcp` | Starts the MCP server |

The tool is installed from its GitHub repository, as above, and is not published on npm. Always write the full `github:kayzen-lyon/eu-web-compliance` address: a bare `npx eu-web-compliance` would fetch whatever package holds that name on npm, which is not this project. Add `#v1` to follow the latest 1.x version, or `#v1.1.3` to pin one.

**GitHub Action.** In a workflow, after the site is built:

```yaml
- uses: kayzen-lyon/eu-web-compliance@v1
  with:
    target: dist            # built folder, or a URL reachable without login
    fail-on-violation: "true"
```

The report is shown in the job summary and uploaded, in Markdown and JSON, as an artifact. Other inputs: `only`, `lang`, `project`, `profile`, `timeout`, `artifact-name` (see [action.yml](action.yml)). `@v1` follows the latest 1.x release; pin an exact tag (`@v1.1.0`) or a commit SHA if you want the checks to stay fixed.

**MCP server.** For agents that do not load skills. After `npm install` in the skill folder, declare in your MCP client:

```json
{
  "mcpServers": {
    "eu-web-compliance": {
      "command": "node",
      "args": ["<skill folder>/mcp/server.mjs"]
    }
  }
}
```

Four tools: `qualify_project` (profile to matrix of obligations), `audit_site` (URL or folder to report), `get_template` (document template) and `get_rule` (rules by tag). The server is local (stdio): it runs on your machine and loads pages with the same blocking of third-party requests as the checkers. Tool arguments are written by a language model, which may have read a booby-trapped page, so the server checks them: an audited URL is `http` or `https` and never a link-local address (`169.254.0.0/16`, `fe80::/10`, where cloud metadata services answer), and one checker runs for 30 minutes at most. To keep the server inside one folder, set the environment variable `EU_WEB_COMPLIANCE_MCP_ROOT` in the declaration above: any folder, project or profile path outside it is refused. Without the variable, the server can read any folder your account can read, like the command line.

**WordPress, PrestaShop, Shopify.** The files in [references/cms/](references/cms/) tell the agent where to act in each CMS (hooks, child theme, consent API, order button). They add no rule and say what was not verified.

**Regulatory watch.** Every Monday, a workflow compares the official pages of `references/sources.json` with their fingerprints and opens an issue when one changed. A changed page does not mean the law changed, and nothing is corrected without re-reading the source. Pages that refuse robots, Légifrance among them, are not watched this way.

## Repository contents

| Path | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Entry point read by the agent: rules, modes, task-to-file table |
| [AGENTS.md](AGENTS.md) | Instructions for agents that read `AGENTS.md`, and for contributors |
| [adapters/](adapters/README.md) | Pointer files for GitHub Copilot and Cursor |
| [references/](references/) | Rules by domain: accessibility, privacy, ai-act, security, consumer, documents, countries, scoping |
| [templates/](templates/) | Reference components and documents: consent banner, AI notices, order step, withdrawal function, price reduction, legal notices, accessibility statement and EAA information, privacy and cookie policies, terms of use, terms of sale, data processing agreement, credit line |
| [examples/](examples/README.md) | Test sites, each in a faulty and a fixed version, that measure the checkers |
| [docs/evaluation/](docs/evaluation/README.md) | Briefs for the end-to-end evaluation by a fresh agent |
| [bin/](bin/eu-web-compliance.mjs), [action.yml](action.yml), [mcp/](mcp/server.mjs) | Command line, GitHub Action and MCP server: three ways in to the same checkers |
| [references/cms/](references/cms/) | Where to apply the rules in WordPress, PrestaShop and Shopify |
| [scripts/watch-sources.mjs](scripts/watch-sources.mjs) | Watch: says whether an official page of the registry changed |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Audit of the repository and roadmap of the entry points (French) |
| [docs/PRD.md](docs/PRD.md) | Product requirements, architecture, roadmap (in French) |
| [docs/PROMPT.md](docs/PROMPT.md) | Build prompt for an agent (in French) |
| [references/regulatory-status.md](references/regulatory-status.md) | Dates and versions in force; the only place where they are written |
| [references/sources.json](references/sources.json) | Registry of the official sources consulted |
| [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) | Unconfirmed facts and pending decisions |
| [NOTICE.md](NOTICE.md) | Attribution and licences of reused content |
| [scripts/validate.py](scripts/validate.py) | Structural checks |
| [CHANGELOG.md](CHANGELOG.md) | Change log (in French) |

## Contribution rules

- **No regulatory fact without a source.** A date, a threshold, an article number or a standard version enters the repository only after the official source has been read and recorded in `references/sources.json` with its consultation date.
- **Dates and versions live in one place**: `references/regulatory-status.md`. Other files point to it.
- **Every rule carries its source** in square brackets at the end of the line, for example `[WCAG 2.4.7]`. A good practice with no official source is tagged `[best practice]`.
- **Reused content is attributed** in `NOTICE.md`.

## Checking the repository

```bash
python -m unittest discover -s tests
```

```bash
python scripts/validate.py
```

The script only needs Python 3.8 or later. With `--strict`, a source consulted more than 90 days ago makes the check fail.

The browser checks need Node 20 or later and a Chromium-based browser (Playwright's, or an installed Edge or Chrome):

```bash
npm install
```

```bash
node --test
```

```bash
node scripts/check-examples.mjs
```

The last command runs the four checkers on the six example sites and fails if a fixed version has a non-conformity, or if a checker reports less than 90 % of the defects planted in code in the faulty versions.


## Author

Tarek BELHADJ, [Kayzen](https://www.kayzen-lyon.com), by the author of [Nexus](https://nexus.kayzen-lyon.com).

## Licence

Original code and text under the [MIT licence](LICENSE). Content reused from other projects keeps its original licence, detailed in [NOTICE.md](NOTICE.md).

---

<!-- kayzen-ecosysteme -->
## The KAYZEN ecosystem

This project is one of the tools published by [KAYZEN](https://www.kayzen-lyon.com), a web agency and product studio in Lyon, France (Tarek Belhadj).
Other free tools: [Kleaner](https://kleaner.kayzen-lyon.com) (PC cleaner) · [KAYZEN Flux](https://flux.kayzen-lyon.com) (video and music downloader) · [DocuSûr](https://docusur.kayzen-lyon.com) (local PDF tools) · [Kreate](https://kreate.kayzen-lyon.com) (DESIGN.md generator) · [Konsent](https://konsent.kayzen-lyon.com) (GDPR audit) · [Sillage](https://sillage.kayzen-lyon.com) (cookieless analytics) · [Nexus](https://nexus.kayzen-lyon.com) (SEO and AI search).

Need a website, an app or a custom tool? [Get in touch](https://www.kayzen-lyon.com/contact) · contact@kayzen-lyon.fr
