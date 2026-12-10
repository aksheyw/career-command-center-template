<div align="center">

# 📄 Career Command Center Template: an AI-native job search

### Sixteen skills, built so the tenth application starts from what the first nine taught you.

![requires](https://img.shields.io/badge/requires-Claude%20Pro%20or%20higher-D97757)
![skills](https://img.shields.io/badge/skills-16-0E9384)
![setup](https://img.shields.io/badge/setup-no%20API%20keys-1B2A4A)
![version](https://img.shields.io/badge/version-3.1.0-0E9384)
![license](https://img.shields.io/badge/license-MIT-green)

</div>

---

This is a plugin for Claude, Anthropic's AI assistant. A plugin is an add-on you install once. Then you tell it about yourself. Each skill does one job. One tells you whether a job is worth your time. Others make a tailored resume and cover letter, interview prep and a mock interview. Facts about you come only from your own files.

It is for mid-career professionals in any function, employed or between jobs. You do not need to be technical.

<img src="docs/the-memory-loop.svg" width="100%"
     alt="Why the tenth application is better than the first. Four of the skills run on every job you apply to, and the fourth one is why the loop compounds. First, evaluate: is this job worth a day of your time? Second, apply: the tailored resume, letter and prep. Third, track-application: where it went, and what came back. Fourth, update-memory: what worked, while you still remember. That fourth step writes into a store of what the loop remembers, holding which opening line a recruiter actually answered, which story landed in the room, where your applications keep stalling, and which kind of role keeps rejecting you. That store then feeds the next application, so the cycle returns to evaluate. Once installed the four are invoked as slash career-cc colon evaluate, slash career-cc colon apply, and so on.">

## What you need

- **A paid Claude plan: Pro or higher** (Pro, Max, Team or Enterprise). The free plan does not include the Code tab, and this plugin needs it. Check the current price for your country on [claude.ai](https://claude.ai).
- **The Claude desktop app** for Mac or Windows, signed in. [Download it here](https://claude.ai/download).
- **Your old resume**, and if you can, a PDF of your LinkedIn profile. Setup reads these first, so it asks you fewer questions.
- **One job description** you might apply to.

There are no API keys to set up and nothing to code.

## Install it in the desktop app

1. Open the Claude desktop app.
2. In the left sidebar, click **Customize**, then **Plugins**. (Some versions show **Plugins** directly in the sidebar. Click that.)
3. Click **Add marketplace**. A marketplace is a list of plugins someone publishes.
4. In the box that appears, type `aksheyw/career-command-center-template`. This is the plugin's address on GitHub, the website where it is published. Click the button that adds it (it may say **Add** or **Sync**).
5. A list of plugins appears. Find **career-cc** (short for Career Command Center) and click **Install**. You should then see it marked as installed, or a switch next to it turned on.
6. If the app asks where to install the plugin, choose **your user account** (it may say **Install for you**). Then it works in every folder, not only one project.

**Check it worked:** in your `Job Search` folder (see the next section), type `/` and look for entries starting with `career-cc:`.

Menu names in the app change from time to time. If a label above does not match what you see, look for the closest one. You can also click **+** next to the message box in the Code tab and choose **Add plugins**, or **Plugins** then **Browse plugins** (or **Manage plugins**).

<details>
<summary>🔧 <b>Prefer the terminal?</b></summary>

If you already use Claude Code in a terminal, start it with `claude` and type these two lines inside that session:

```
/plugin marketplace add aksheyw/career-command-center-template
/plugin install career-cc@aksheyw-cct
```

`aksheyw-cct` is the marketplace name and `career-cc` is the plugin name. That is why every skill starts with `/career-cc:`. To update later, run `claude plugin update career-cc@aksheyw-cct` in your shell. To start your search from a terminal, go into your `Job Search` folder and run `claude`.

</details>

## Start your job search in your own folder

**First, make a folder called `Job Search`** anywhere on your computer, for example inside Documents. Make a new, empty folder. Do not use a downloaded copy of this plugin as your folder.

**Then open that folder in the Code tab:**

1. **Click Code.** It is at the top of the left sidebar of the Claude desktop app. The Code tab is the part of the app where Claude can read and save files in a folder on your computer. It is not only for programmers. If the sidebar shows only small pictures, hover over each one to see its name.
2. **Choose "Local".** Click the first button under the message box. Pick **Local** (it means "on this computer"). If you do not see this button, skip this step.
3. **Choose your folder.** Click the folder button next to it, choose **Open folder…**, find your `Job Search` folder and open it. You should now see `Job Search` named under the message box.
4. **Check it.** Type `Which folder are you working in?` and press Enter. Claude should answer with a folder whose name ends in `Job Search`. If it names another folder, repeat step 3.

Claude asks before it creates or changes a file. Allow it for your `Job Search` folder: that is how it saves your fact sheet and resumes. The skills save only inside that folder. Use the Code tab, not plain Chat: Chat cannot save files to a folder on your computer. **Cowork** (another tab in the app) may also work, but it has not been tested yet. Anthropic's own guide, with pictures: [Get started with the desktop app](https://code.claude.com/docs/en/desktop-quickstart).

**Then type `/career-cc:onboard-me`** and press Enter. It reads your old resume and LinkedIn PDF first, then asks only about what is missing, one question at a time. At the end your folder holds a fact sheet about you, your first stories, your targets, a one-page briefing Claude reads in every conversation, and a map page that links them all.

Your folder and the plugin are two separate things. The plugin holds the **method**. Your folder holds **you**. An update replaces the plugin's own folder, so no skill ever stores your data there. The full layout is in [references/workspace-layout.md](references/workspace-layout.md).

## The sixteen skills

A skill is a set of instructions for one job. You run one by typing its name with the `/career-cc:` prefix, for example `/career-cc:evaluate`. You can also just ask in plain words, and Claude picks the right skill.

| Skill | What it does |
|-------|--------------|
| `onboard-me` | First-time setup. Builds your folder from your old resume and LinkedIn PDF, asks only about gaps, and makes a map page that links your files. Finds your v2 files if you used the old version |
| `evaluate` | Scores a job description against your profile before you spend a day on it, and gives a verdict on whether to apply |
| `apply` | Paste a job description. Get a tailored resume, a cover letter and a few interview quick-hits |
| `resume-customizer` | The engine behind every resume and cover letter. Runs on its own when a document is made |
| `humanizer` | Runs on every finished draft to remove stiff, machine-sounding writing. It is a writing-quality pass, not a way to dodge detection. *(Original text. Inspired by [@blader/humanizer](https://github.com/blader/humanizer) (MIT) and Wikipedia's "Signs of AI writing" guide.)* |
| `interview` | A prep pack for a named company: your pitch, the stories to use, likely questions, a 90-day plan and salary prep |
| `research-interviewer` | A brief on the company and on the person interviewing you. The company brief uses what you supply plus public company facts it can cite. The person's profile uses only what you supply. Every line says where it came from |
| `mock-interview` | A practice round. One question at a time, you answer out loud, it scores against a simple rubric and pushes back the way a real interviewer would. It notes the weakest item on its scoring sheet, when there is one, and offers to save a weak spot that keeps coming back |
| `debrief` | After a real round: what the interviewer said, the one thing to fix, and that fix moved onto your next round's card |
| `outreach` | The right message for a contact: a recruiter, an alumnus, a cold connection or a warm referral. For a cold or weak-tie message about a posted job, it first checks the job is still open, and shows you what it checked |
| `generic-letter` | A short letter friends and alumni can forward on your behalf |
| `followup` | Flags applications that have gone quiet and drafts the follow-up message most people never send. *(Cadence model adapted from [santifer/career-ops](https://github.com/santifer/career-ops) under MIT.)* |
| `track-application` | Logs each application and its outcome in your tracker |
| `patterns` | Once you have a few outcomes, shows what converts, what wastes your time and what to change in your targeting. *(Analysis model adapted from [santifer/career-ops](https://github.com/santifer/career-ops) under MIT.)* |
| `update-memory` | Records what worked and what did not, so the next application starts smarter |
| `salary-negotiate` | Prep for the money conversation: your range, scripts and counter-offers. Covers people who can join immediately as well as people serving notice |

## A typical week with it

1. `evaluate` a job description. Skip the poor fits early.
2. `apply` to the good ones. Read the resume before you send it.
3. `track-application` the moment you apply.
4. When a round is booked: `research-interviewer`, then `interview`, then a `mock-interview` or two.
5. After the round: `debrief`, then `update-memory`.
6. Every couple of weeks: `followup` and `patterns`.

For practice away from your desk, [docs/notebooklm-and-recording.md](docs/notebooklm-and-recording.md) shows how to turn one round's prep into audio and a spoken role-play in Google's NotebookLM, and how to debrief a recorded round.

## It will not make things up

Every skill uses only facts from your own files. When a fact is missing, it leaves a marker such as `[TO CONFIRM]` and asks you, instead of inventing a number, a title or a story. Before it calls a resume final, it checks each claim against your fact sheet and shows you the weakest ones to soften or drop. Read every document before you send it. It goes out under your name.

## Your privacy: nothing is sent without you

Your `Job Search` folder holds the private half of your search: contact details, salary, the companies you are talking to, and every document made for you. The skills draft messages. You send them.

When a skill reads a file, that text goes to Claude, Anthropic's service, the same way anything you type in a chat does. Some skills also search the web for company, job and pay facts. If your search is confidential, use your own computer and your own Claude account, not work ones. Keep `_private/` for anything you never want shared, such as salary details and references. The plugin itself installs no background scripts and loads nothing on its own when a conversation starts.

<details>
<summary>📋 <b>Everything that leaves your computer</b></summary>

- **Claude sees what it reads.** When a skill reads a file in your folder, that text goes to Claude the same way anything you type does.
- **Some skills search the web.** `evaluate` may look up pay data for the role, and only if you gave it your target range. `research-interviewer` may look up public facts and recent news about the company. `outreach` may look up public company facts and check the company's careers page for the job. It searches with the company and role only, and never searches for the person. `salary-negotiate` does not search the web. It works from your own notes and the sources you name. What these skills search for leaves your computer as a search query. If your search is confidential, keep that in mind.
- **Some skills open a link** you give them, for example a job description URL.
- **Cloud-synced folders.** If your `Job Search` folder sits inside iCloud Drive, Google Drive, OneDrive or Dropbox, that service keeps a copy too.
- **NotebookLM is Google's service.** Anything you upload there goes to Google. The NotebookLM guide has a privacy check to run first.
- **Google Docs is Google's service too.** If you upload a resume to Google Docs to turn it into a Word file, Google gets a copy, with your contact details. Opening the file in Word or Pages on your own computer avoids this. Claude offers those first.

</details>

<details>
<summary><b>If you keep your folder in git</b></summary>

You do not need git. If you use it, keep the repository private. A GitHub fork of a public repository is always public, so never fork this template to store your data.

**Do not use a clone (a downloaded copy) of this template as your job-search folder.** Make a separate `Job Search` folder. The skills refuse to save your data inside the plugin or a copy of it. As a backstop only, the template's `.gitignore` ignores `me/`, `sources/`, `lessons/`, `wiki/`, `rounds/`, `_private/`, `output/`, a root `CLAUDE.md`, and resume files at the top level. Git-ignore only stops files that were never committed. If you already committed or pushed personal data, remove it from history with [git filter-repo](https://github.com/newren/git-filter-repo), and treat anything that was ever public as exposed.

</details>

## See what it produces, without installing anything

The [`examples/`](examples/) folder holds fictional people and a finished resume for one of them. **All content is fictional.** None of the people or companies are real.

<details>
<summary>📄 <b>The example files</b></summary>

| File | What it shows |
|------|----------------|
| [`jane-doe-resume.pdf`](examples/jane-doe-resume.pdf) | A 2-page resume for a fictional product director, tailored to a fictional job |
| [`example-jd.md`](examples/example-jd.md) | The fictional job description that resume was tailored to |
| [`EXAMPLE_PROFILE.md`](examples/EXAMPLE_PROFILE.md) | That product director's filled profile |
| [`EXAMPLE_PROFILE_SALES.md`](examples/EXAMPLE_PROFILE_SALES.md) | A fictional enterprise sales leader in Bengaluru |
| [`EXAMPLE_PROFILE_FINANCE.md`](examples/EXAMPLE_PROFILE_FINANCE.md) | A fictional finance professional in Gurugram, between jobs |
| [`jane-doe-resume.html`](examples/jane-doe-resume.html) | The same resume as a web page |

</details>

<details>
<summary>📋 <b>What is new in 3.1, and how to get it if you set up with 3.0</b></summary>

- **Outreach does its homework.** Before `outreach` drafts a cold or weak-tie message about a posted job, it checks that the job is still open and shows you the link and the date it checked. If the job has closed, it suggests asking for a 15-minute conversation instead of a referral.
- **A map of your folder.** `onboard-me` makes `wiki/index.md`, one page that links your profile, stories, tracker, company pages and round notes. Type `show me my map` to see it.
- **Practice that remembers.** `mock-interview` notes the weakest item on its scoring sheet, when there is one. When the same weak spot comes back, it offers to save it as a lesson. `evaluate`, `outreach`, `interview` and `research-interviewer` read your saved lessons and say which one they used.

Set up with 3.0? Update the plugin first. To update, open **Customize**, then **Plugins**, and look for an update option on career-cc. If there is none, uninstall career-cc and install it again with the steps above. Your `Job Search` folder is not touched. Then check that **Customize**, then **Plugins**, shows career-cc version 3.1.0. If it still shows the old version, remove the marketplace and add it again with the same address, `aksheyw/career-command-center-template`. Then install career-cc again. Next, start a new session in the Code tab, in your `Job Search` folder. A session that was already open may still run the old version. Then run `/career-cc:onboard-me` once. It offers to make the map. The full list of changes is in the [CHANGELOG](CHANGELOG.md).

</details>

<details>
<summary>⏳ <b>Used version 2? Back up before you update</b></summary>

Version 3 moved your data out of the plugin and into your own folder. An update replaces the plugin folder, and version 2 may have kept your files there. So back up first, following the steps under "Upgrading from v2" in the [CHANGELOG](CHANGELOG.md). Then open your `Job Search` folder and run `/career-cc:onboard-me`. It finds your version 2 files and copies them across. It never moves or deletes the originals, and it checks that every row of your tracker arrived. Old and new locations are listed in [references/workspace-layout.md](references/workspace-layout.md).

</details>

<details>
<summary>🔍 <b>Troubleshooting</b></summary>

- **The skills do not show up.** Type `/` in a Code tab session. You should see entries starting with `career-cc:`. If not, open Customize, then Plugins, and check that career-cc is installed and switched on. Then start a new session.
- **Claude says it cannot find your profile.** You are probably in a different folder. Open your `Job Search` folder and try again. If you never ran setup, run `/career-cc:onboard-me`.
- **A document has `[TO CONFIRM]` in it.** That is the plugin asking instead of inventing. Answer the question in the chat. To fix your fact sheet, tell Claude, for example "my start date at Northstar was March 2019, fix it in my fact sheet". You never need to open the files yourself.
- **You got a resume file ending in .md instead of a Word file.** Your computer did not have a tool to make Word files. Open it in Word (File, then Open, then choose the file) and save it as a Word document. On a Mac, Pages also works. Both keep the file on your computer. Google Docs also works, but uploading gives Google a copy of your resume. You do not need to install anything. If Claude asks you to install a program, you can say no.
- **It does not work in Chat.** Use the Code tab. Plain Chat does not work with a folder on your computer.
- **On Windows, the Code tab says Git is required.** Git is a free program the Code tab needs on Windows. Follow the app's link to install it, then restart the app.

</details>

<details>
<summary>📦 <b>Plugin structure</b></summary>

```
career-command-center-template/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── CHANGELOG.md
├── QUICKSTART.md
├── docs/
│   ├── notebooklm-and-recording.md      # turn one round's prep into audio and a role-play
│   └── the-memory-loop.svg
├── examples/                            # fictional profiles and one finished resume
├── output/                              # empty in the plugin; your documents go to your own folder
├── references/
│   ├── workspace-layout.md              # where your data lives (the contract every skill follows)
│   ├── function-archetypes.md           # starter role types per function
│   └── *.example.md                     # v2 skeletons, kept for reference
└── skills/
    ├── onboard-me/  evaluate/  apply/  resume-customizer/  humanizer/
    ├── interview/  research-interviewer/  mock-interview/  debrief/
    ├── outreach/  generic-letter/  followup/  track-application/
    └── patterns/  update-memory/  salary-negotiate/
```

</details>

<details>
<summary>🌉 <b>Credits, companion repos and origin</b></summary>

**Companion repos.** 
Part of my Claude Code config series:

- [`claude-code-deep-review`](https://github.com/aksheyw/claude-code-deep-review): 14-lens iterative review skill
- [`claude-code-pm-agents`](https://github.com/aksheyw/claude-code-pm-agents): 7 product-builder subagents (PM, growth, brand, ASO, SEO, YouTube, comms triage)
- [`claude-code-rules`](https://github.com/aksheyw/claude-code-rules): opinionated global rules (honesty / earned-confidence, TDD, branching)
- [`claude-code-learned-skills`](https://github.com/aksheyw/claude-code-learned-skills): 12 skills auto-extracted from real debugging and research sessions (Docker/SSH/VPS, ML pipelines, prompting guides, quality tooling, a project wiki)

**Credits.**

The `humanizer` skill at `skills/humanizer/SKILL.md` is original text written for this plugin. It draws on Wikipedia's public guide "Signs of AI writing", kept by WikiProject AI Cleanup. The idea of a named list of AI-writing patterns comes from [@blader/humanizer](https://github.com/blader/humanizer) (MIT), which earlier versions of this plugin bundled. Thanks to that project for the idea. For a larger pattern set, see [github.com/blader/humanizer](https://github.com/blader/humanizer).

The cadence and analysis models in the `followup` and `patterns` skills are adapted from the corresponding modes of [santifer/career-ops](https://github.com/santifer/career-ops), used here under the MIT license, and rebuilt to run on this plugin's own tracker schema. Credit for those two models goes to that project.

The rest of the template is original work derived from a real director-PM job search workflow.

**Origin.** This template was extracted from a real director-PM job search workflow. All personal data has been replaced with skeletons; the underlying methodology is preserved.

If you find this useful, share the result, or fork it and make it better.

</details>

## License

MIT (see [LICENSE](LICENSE)). The cadence and analysis models adapted into the `followup` and `patterns` skills come from [santifer/career-ops](https://github.com/santifer/career-ops), which is MIT. Those parts stay under their original terms, with attribution under "Credits, companion repos and origin" above. The `humanizer` skill no longer bundles third-party text. It is original, inspired by [@blader/humanizer](https://github.com/blader/humanizer) (MIT), and credited in that same section. Versions 2.x and earlier bundled the @blader text under its MIT license. This repo's MIT license covers the combined work.

Built by [Akshey Walia](https://github.com/aksheyw).
