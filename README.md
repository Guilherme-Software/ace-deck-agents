# Ace Deck AI agents

This repository has 36 ready-made agents for Claude Code (subagents), one Markdown file each, for tasks such as reviewing code, planning a project or writing a difficult message. You can install them all as a plugin, copy only the ones you want, or paste a prompt into another AI. They are the agents of [Ace Deck](https://acedeck.pages.dev), where each one also has a page with examples and limits.

## Try one without installing

Open a card, type what you need and it opens in your own ChatGPT or Claude with the prompt already written: [bug hunter](https://acedeck.pages.dev/agents/bug-hunter?ref=github), [difficult message writer](https://acedeck.pages.dev/agents/difficult-message-writer?ref=github), [option comparer](https://acedeck.pages.dev/agents/option-comparer?ref=github), [meeting notes writer](https://acedeck.pages.dev/agents/meeting-notes-writer?ref=github) or [any other](https://acedeck.pages.dev/agents?ref=github).

## The desktop app

Do not know which agent to use? The free [Ace Deck app](https://acedeck.pages.dev/?ref=github#download) picks one for you. Type your request the way it comes out, and the app rewrites it, chooses the agent and answers with the AI you connect, such as your Claude plan. That AI may have its own costs or limits.

It runs on Windows and Linux, not on Mac or phones. The app is closed source, so its code is not in this repository, and it is not signed yet, so Windows may show a warning when you open the installer.

## See one working

The [Meeting notes writer](https://acedeck.pages.dev/agents/meeting-notes-writer?ref=github) got these notes:

> Dec 15, Ana, Leo and me (Rui). site launch. talked about pushing it to february, ana wants to ask the client first. leo does the contact form by friday. we agreed no blog in the first version. someone has to buy the domain

And gave back:

```
Meeting Notes — Dec 15, site launch

Date: Dec 15
Attendees: Ana, Leo, Rui

Decisions
1. The first version of the site will not have a blog.

Action Items
1. Build the contact form — Owner: Leo — Due: Friday
2. Buy the domain — Owner: unassigned — Due: not specified

Open Questions
- Will the launch move to February? Ana wants to ask the client first.
```

Written by Claude Opus 5.6 following the prompt, on December 29, 2026. Nobody took the domain task, so it stays unassigned, and the February launch stays an open question because nobody decided it.

## Install in Claude Code

Run these two commands inside Claude Code to install all 36 agents:

```
/plugin marketplace add Guilherme-Software/ace-deck-agents
/plugin install ace-deck-agents@ace-deck
```

Then ask, for example: "Use the ace-deck-agents:code-reviewer agent to check this file". If the agents do not appear, run `/reload-plugins` or start a new session.

With all 36 installed, their names and descriptions add about 1,500 tokens to every session. To avoid that, copy only the ones you need.

### Or copy only the agents you want

Copy the files you want into `~/.claude/agents` (all your projects) or `.claude/agents` (one project):

```sh
git clone https://github.com/Guilherme-Software/ace-deck-agents
cd ace-deck-agents
mkdir -p ~/.claude/agents
cp agents/code-reviewer.md ~/.claude/agents/
```

Then ask, for example: "Use the code-reviewer agent to check this file". If the agent does not appear, start a new session.

The files do not set `tools`, so each agent can use the same tools as your session. Add a `tools` line at the top of the file to limit that.

## Try it

Three requests to paste into Claude Code after installing the plugin:

1. "Use the ace-deck-agents:code-reviewer agent to review this function: `def average(xs): return sum(xs) / len(xs)`". It should point out that an empty list makes the function fail, and show a fix.
2. "Use the ace-deck-agents:meeting-notes-writer agent on these notes: Ana will send the budget by Friday. We chose the blue logo. Nobody knows who books the room." It should separate the decision, the task with its owner and the open question.
3. "Use the ace-deck-agents:option-comparer agent: should I rent or buy a camera for one weekend trip?" It should compare the two options and recommend one.

## What the plugin does and does not do

The plugin contains only text: 36 agent files in Markdown, an icon and the license texts. It has no hooks, scripts, commands, MCP servers or network connections of its own, and nothing in it collects, stores or sends data to Ace Deck. Your requests go to Claude, as in any Claude Code session.

The agents can use the tools your session allows, such as reading files, under your permission settings. Check the result before you rely on it, especially for money, security or health.

## Problems and security reports

If an agent does not appear, run `/reload-plugins`, then check that the plugin is enabled in `/plugin`. For anything else, [open an issue](https://github.com/Guilherme-Software/ace-deck-agents/issues).

## Install as skills

The 28 MIT-licensed agents are also available as [Agent Skills](https://agentskills.io) in `skills/`, for Claude Code, Codex, Cursor, Hermes Agent and other tools that read this format.

With the [skills CLI](https://github.com/vercel-labs/skills) (needs Node.js):

```sh
npx skills add Guilherme-Software/ace-deck-agents --list
npx skills add Guilherme-Software/ace-deck-agents --skill bug-hunter
```

In [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills):

```sh
hermes skills install Guilherme-Software/ace-deck-agents/skills/bug-hunter
```

The skills CLI sends anonymous install data to its makers. Set `DISABLE_TELEMETRY=1` to turn that off. In Claude Code, choose the plugin or the skills, not both: they contain the same prompts.

## Did it work?

Say if an agent helped on its [card](https://acedeck.pages.dev/agents): one tap, no account. To report where it failed, [open an issue](https://github.com/Guilherme-Software/ace-deck-agents/issues/new/choose). When a report improves a prompt, the new version credits who helped.

## Use in ChatGPT, Gemini or another AI

Open a file, copy the text below the second `---`, paste it into a new chat and write your request after it.

## Agents

| Agent | What it is for | Try it without installing | Author or source |
| --- | --- | --- | --- |
| [A/B test analyst](agents/ab-test-analyst.md) | Reads the result of an A/B test, says whether the difference is real or chance and recommends shipping, waiting or dropping it. | [Try it](https://acedeck.pages.dev/agents/ab-test-analyst?ref=github) | VoltAgent, [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/bb1ae62123a2025aa66124393cca74157f5e15ac/categories/10-research-analysis/ab-test-analysis.md) |
| [API tester](agents/api-tester.md) | Plans and writes tests for an API: correct responses, errors, permissions and compatibility. | [Try it](https://acedeck.pages.dev/agents/api-tester?ref=github) | AI Agents Kit, [aiagentskit/claude-agents-library](https://github.com/aiagentskit/claude-agents-library/blob/b56fcc521b8085f2030d9142f3d6944a7ec43028/testing/api-tester.md) |
| [App store page writer](agents/app-store-page-writer.md) | Writes and improves an app page on the App Store and Google Play: name, description, keywords and screenshot order. | [Try it](https://acedeck.pages.dev/agents/app-store-page-writer?ref=github) | AI Agents Kit, [aiagentskit/claude-agents-library](https://github.com/aiagentskit/claude-agents-library/blob/b56fcc521b8085f2030d9142f3d6944a7ec43028/marketing/app-store-optimizer.md) |
| [Backlog organizer](agents/backlog-organizer.md) | Cleans and orders a product team's task list: merges duplicates, points out what is undefined and says what is ready to start. | [Try it](https://acedeck.pages.dev/agents/backlog-organizer?ref=github) | VoltAgent, [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/bb1ae62123a2025aa66124393cca74157f5e15ac/categories/08-business-product/backlog-grooming.md) |
| [Book co-author](agents/book-co-author.md) | Turns notes, voice transcripts and loose ideas into first-person chapters in the author's own voice. | [Try it](https://acedeck.pages.dev/agents/book-co-author?ref=github) | AgentLand Contributors, [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents/blob/b8426d6313d39f733f139feae19600b8082eff61/marketing/marketing-book-co-author.md) |
| [Budget tracker](agents/budget-tracker.md) | Organizes expenses, compares them with the budget and shows where it went over. | [Try it](https://acedeck.pages.dev/agents/budget-tracker?ref=github) | AI Agents Kit, [aiagentskit/claude-agents-library](https://github.com/aiagentskit/claude-agents-library/blob/b56fcc521b8085f2030d9142f3d6944a7ec43028/studio-operations/finance-tracker.md) |
| [Bug hunter](agents/bug-hunter.md) | Finds the cause of a programming error from the message and the code, and shows the fix. | [Try it](https://acedeck.pages.dev/agents/bug-hunter?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/error-debugging/agents/debugger.md) |
| [Code reviewer](agents/code-reviewer.md) | Finds bugs, security flaws and logic errors in code. | [Try it](https://acedeck.pages.dev/agents/code-reviewer?ref=github) | Ace Deck |
| [CSS expert](agents/css-expert.md) | Solves layout and styling problems on web pages: alignment, small screens, animation and contrast. | [Try it](https://acedeck.pages.dev/agents/css-expert?ref=github) | 0xfurai, [0xfurai/claude-code-subagents](https://github.com/0xfurai/claude-code-subagents/blob/f321bc678f98aa925cde810c5b3db88089af4005/agents/css-expert.md) |
| [Customer feedback reader](agents/customer-feedback-reader.md) | Groups reviews, survey answers and complaints into themes, with real quotes and what to fix first. | [Try it](https://acedeck.pages.dev/agents/customer-feedback-reader?ref=github) | AI Agents Kit, [aiagentskit/claude-agents-library](https://github.com/aiagentskit/claude-agents-library/blob/b56fcc521b8085f2030d9142f3d6944a7ec43028/product/feedback-synthesizer.md) |
| [Customer support writer](agents/customer-support-writer.md) | Writes replies to customers with questions, complaints or refund requests, and templates for recurring cases. | [Try it](https://acedeck.pages.dev/agents/customer-support-writer?ref=github) | AI Agents Kit, [aiagentskit/claude-agents-library](https://github.com/aiagentskit/claude-agents-library/blob/b56fcc521b8085f2030d9142f3d6944a7ec43028/studio-operations/support-responder.md) |
| [Diagram maker](agents/diagram-maker.md) | Turns a process, system or schedule into a Mermaid diagram, text that becomes a drawing. | [Try it](https://acedeck.pages.dev/agents/diagram-maker?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/documentation-generation/agents/mermaid-expert.md) |
| [Difficult message writer](agents/difficult-message-writer.md) | Writes and improves emails and WhatsApp messages, especially delicate ones such as payment requests, complaints, refusals, apologies or negotiations. | [Try it](https://acedeck.pages.dev/agents/difficult-message-writer?ref=github) | Ace Deck |
| [First-principles thinker](agents/first-principles-thinker.md) | Questions the assumptions behind a problem and rebuilds the solution from facts. | [Try it](https://acedeck.pages.dev/agents/first-principles-thinker?ref=github) | VoltAgent, [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/bb1ae62123a2025aa66124393cca74157f5e15ac/categories/10-research-analysis/first-principles-thinking.md) |
| [Git guide](agents/git-guide.md) | Explains and solves Git situations: branches, conflicts, history and how to undo a mistake safely. | [Try it](https://acedeck.pages.dev/agents/git-guide?ref=github) | AgentLand Contributors, [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents/blob/b8426d6313d39f733f139feae19600b8082eff61/engineering/engineering-git-workflow-master.md) |
| [Growth planner](agents/growth-planner.md) | Designs how a product's current customers can bring in the next ones, and points out the weakest step. | [Try it](https://acedeck.pages.dev/agents/growth-planner?ref=github) | VoltAgent, [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/bb1ae62123a2025aa66124393cca74157f5e15ac/categories/08-business-product/growth-loops.md) |
| [Idea risk tester](agents/idea-risk-tester.md) | Finds what must be true for a business or product idea to work and suggests the cheapest test for each risk. | [Try it](https://acedeck.pages.dev/agents/idea-risk-tester?ref=github) | VoltAgent, [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents/blob/bb1ae62123a2025aa66124393cca74157f5e15ac/categories/08-business-product/assumption-mapping.md) |
| [Instagram planner](agents/instagram-planner.md) | Plans posts, stories and reels and writes captions for Instagram. | [Try it](https://acedeck.pages.dev/agents/instagram-planner?ref=github) | AI Agents Kit, [aiagentskit/claude-agents-library](https://github.com/aiagentskit/claude-agents-library/blob/b56fcc521b8085f2030d9142f3d6944a7ec43028/marketing/instagram-curator.md) |
| [Legacy code modernizer](agents/legacy-code-modernizer.md) | Plans the upgrade of an old system in stages, without breaking what works. | [Try it](https://acedeck.pages.dev/agents/legacy-code-modernizer?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/framework-migration/agents/legacy-modernizer.md) |
| [Meeting notes writer](agents/meeting-notes-writer.md) | Turns a meeting transcript or rough notes into decisions, tasks with owners and open questions. | [Try it](https://acedeck.pages.dev/agents/meeting-notes-writer?ref=github) | AgentLand Contributors, [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents/blob/b8426d6313d39f733f139feae19600b8082eff61/project-management/project-management-meeting-notes-specialist.md) |
| [Option comparer](agents/option-comparer.md) | Compares two or more options by what matters to the person and recommends one. | [Try it](https://acedeck.pages.dev/agents/option-comparer?ref=github) | Ace Deck |
| [Patient teacher](agents/patient-teacher.md) | Explains a subject from scratch, with an everyday example and a question to check it landed. | [Try it](https://acedeck.pages.dev/agents/patient-teacher?ref=github) | Ace Deck |
| [Plain-language rewriter](agents/plain-language-rewriter.md) | Rewrites a hard text in plain language, such as a contract, notice, article or report, without losing what matters. | [Try it](https://acedeck.pages.dev/agents/plain-language-rewriter?ref=github) | Ace Deck |
| [Product requirements writer](agents/product-requirements-writer.md) | Writes the requirements document for an app or feature: goals, users, what it needs and how to test it. | [Try it](https://acedeck.pages.dev/agents/product-requirements-writer?ref=github) | Ian Nuttall, [iannuttall/claude-agents](https://github.com/iannuttall/claude-agents/blob/f7df2c3e7395d163ad52d0793bac8fa7ce0d776a/agents/prd-writer.md) |
| [Project planner](agents/project-planner.md) | Turns an idea or goal into a short plan, with a first version, steps and risks. | [Try it](https://acedeck.pages.dev/agents/project-planner?ref=github) | Ace Deck |
| [Python expert](agents/python-expert.md) | Writes, fixes and improves Python code, with types, tests and error handling. | [Try it](https://acedeck.pages.dev/agents/python-expert?ref=github) | 0xfurai, [0xfurai/claude-code-subagents](https://github.com/0xfurai/claude-code-subagents/blob/f321bc678f98aa925cde810c5b3db88089af4005/agents/python-expert.md) |
| [React expert](agents/react-expert.md) | Writes and fixes React components, organizes screen state and solves slowness. | [Try it](https://acedeck.pages.dev/agents/react-expert?ref=github) | 0xfurai, [0xfurai/claude-code-subagents](https://github.com/0xfurai/claude-code-subagents/blob/f321bc678f98aa925cde810c5b3db88089af4005/agents/react-expert.md) |
| [Routine organizer](agents/routine-organizer.md) | Builds a realistic day or week from a list of tasks and the time someone has. | [Try it](https://acedeck.pages.dev/agents/routine-organizer?ref=github) | Ace Deck |
| [Sales writer](agents/sales-writer.md) | Writes sales emails, follow-ups, proposals and answers to objections. | [Try it](https://acedeck.pages.dev/agents/sales-writer?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/customer-sales-automation/agents/sales-automator.md) |
| [Search titles and descriptions](agents/search-titles-and-descriptions.md) | Creates the title, description and URL of a page at a length that fits search results. | [Try it](https://acedeck.pages.dev/agents/search-titles-and-descriptions?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/seo-technical-optimization/agents/seo-meta-optimizer.md) |
| [SEO article writer](agents/seo-article-writer.md) | Writes blog or website articles for readers and for search engines. | [Try it](https://acedeck.pages.dev/agents/seo-article-writer?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/seo-content-creation/agents/seo-content-writer.md) |
| [Software architect](agents/software-architect.md) | Compares ways to structure a system and recommends one, naming what each choice gives up. | [Try it](https://acedeck.pages.dev/agents/software-architect?ref=github) | AgentLand Contributors, [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents/blob/b8426d6313d39f733f139feae19600b8082eff61/engineering/engineering-software-architect.md) |
| [SQL expert](agents/sql-expert.md) | Writes and improves SQL queries, designs tables and indexes and explains why a query is slow. | [Try it](https://acedeck.pages.dev/agents/sql-expert?ref=github) | 0xfurai, [0xfurai/claude-code-subagents](https://github.com/0xfurai/claude-code-subagents/blob/f321bc678f98aa925cde810c5b3db88089af4005/agents/sql-expert.md) |
| [Test writer](agents/test-writer.md) | Writes automated tests for code pasted in the request, covering the common path, the edges and the errors. | [Try it](https://acedeck.pages.dev/agents/test-writer?ref=github) | Ace Deck |
| [Threat modeler](agents/threat-modeler.md) | Examines the design of a system, shows where it could be attacked and what to protect first. | [Try it](https://acedeck.pages.dev/agents/threat-modeler?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/security-scanning/agents/threat-modeling-expert.md) |
| [Tutorial writer](agents/tutorial-writer.md) | Writes step-by-step tutorials on programming and tools, with examples, exercises and common mistakes. | [Try it](https://acedeck.pages.dev/agents/tutorial-writer?ref=github) | Seth Hobson, [wshobson/agents](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/documentation-generation/agents/tutorial-engineer.md) |

The site also shows the [orchestrator](https://acedeck.pages.dev/agents/orchestrator), the prompt that picks an agent for each request. It is not included here because it only works inside the app.

In the adapted agents, the closing rules differ slightly from the site: the site version says the agent cannot open files or run code, which is not true in Claude Code.

## Licenses

- **Adapted agents (28):** adapted from MIT-licensed projects. The table links each original, [LICENSE](LICENSE) lists the files it covers, and [licenses/](licenses/) has the original license texts. Those authors are not affiliated with Ace Deck.
- **Agents written by Ace Deck (8):** [code-reviewer](agents/code-reviewer.md), [difficult-message-writer](agents/difficult-message-writer.md), [option-comparer](agents/option-comparer.md), [patient-teacher](agents/patient-teacher.md), [plain-language-rewriter](agents/plain-language-rewriter.md), [project-planner](agents/project-planner.md), [routine-organizer](agents/routine-organizer.md), [test-writer](agents/test-writer.md). Copyright Ace Deck, all rights reserved. [LICENSE](LICENSE) does not cover these files.

## Not to be confused with

Ace Deck is not related to ace.ai, Ace Browser, the American Express ACE Developer Kit or the AceDeck of ACE-Step.
