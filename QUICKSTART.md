# Quickstart

From nothing to your first tailored resume. You do not need to be technical.

## What you need

- A paid Claude plan: **Pro or higher**. The free plan does not include the Code tab this plugin uses.
- The Claude desktop app, signed in. [Download it here](https://claude.ai/download).
- Your old resume (Word or PDF). A PDF of your LinkedIn profile helps too.
- One job description you might apply to.

## Step 1. Install the plugin

1. Open the Claude desktop app.
2. In the left sidebar, click **Customize**, then **Plugins**. (If you see **Plugins** directly in the sidebar, click that.)
3. Click **Add marketplace**. A marketplace is a list of plugins someone publishes.
4. In the box that appears, type `aksheyw/career-command-center-template`. This is the plugin's address on GitHub, the website where it is published. Click the button that adds it (it may say **Add** or **Sync**).
5. A list of plugins appears. Find **career-cc** (short for Career Command Center) and click **Install**. You should then see it marked as installed, or a switch next to it turned on.

Menu names change between app versions. If a label does not match, pick the closest one.

You do not need a terminal. If you already use one, the terminal steps are in the README.

## Step 2. Make your Job Search folder

1. Make a new, empty folder called `Job Search`, for example inside Documents. Do not use a downloaded copy of this plugin as your folder.
2. Keep your old resume and your LinkedIn PDF handy. Setup makes a folder called `sources` inside `Job Search` for them. You can drag them into the chat when setup asks, or put them in that `sources` folder.

This folder is where everything about you will live. The plugin never stores your data inside itself, because the plugin is replaced on every update. See [references/workspace-layout.md](references/workspace-layout.md) for the full layout.

## Step 3. Open the folder in Claude

1. **Click Code.** It is at the top of the left sidebar of the Claude desktop app. The Code tab is the part of the app where Claude can read and save files in a folder on your computer. It is not only for programmers. If the sidebar shows only small pictures, hover over each one to see its name. You should now see a message box with a row of small buttons under it.
2. **Choose "Local".** Click the first button under the message box. Pick **Local** (it means "on this computer"). If you do not see this button, skip this step.
3. **Choose your folder.** Click the folder button next to it, choose **Open folder…**, find your `Job Search` folder and open it. You should now see `Job Search` named under the message box.
4. **Check it.** Type `Which folder are you working in?` and press Enter. Claude should answer with a folder whose name ends in `Job Search`. If it names another folder, repeat step 3.

When Claude asks for permission to create or change a file in your folder, allow it. That is how it saves your fact sheet and resumes.

Button names in the app change from time to time. If a label does not match, look for the closest one. Anthropic's own guide, with pictures: [Get started with the desktop app](https://code.claude.com/docs/en/desktop-quickstart).

**Cowork** (another tab in the app, for longer tasks) may also work, but this plugin has not been tested there yet. Use the Code tab. Do not use plain Chat: Chat does not work with a folder on your computer, so the skills cannot save your files.

To check the plugin is ready, type `/` in the message box. You should see entries that start with `career-cc:`.

## Step 4. Run setup

Type:

> /career-cc:onboard-me

Setup asks for your old resume and LinkedIn PDF first, and reads them. It asks whether your old resume should be your master resume, the one every tailored version starts from. Say yes if it is your latest. Then it asks about what is missing, one question at a time. Answer in your own words. If you do not know something, say so. It will mark it `[TO CONFIRM]` instead of guessing.

When it finishes, your folder has:

- `me/profile.md`: your fact sheet. Roles, dates, what you owned, numbers you can defend, and things you must never claim.
- `me/stories.md`: your first few interview stories.
- `me/targets.md`: the roles, functions, industries and cities you want.
- `CLAUDE.md`: a one-page briefing Claude reads at the start of every conversation in this folder.
- `wiki/_hot.md`: a short note on what is happening in your search right now.
- `wiki/index.md`: a map page that links all the files above. Type `show me my map` to see it.

Read your fact sheet once. You do not need to open the file yourself: type `show me my fact sheet`. To fix anything, just tell Claude, for example "my start date at Northstar was March 2019, fix it in my fact sheet". Claude shows the change before it saves it. Every resume is built from this sheet.

Short on time? Ask for the quick version (about 25 minutes, an estimate). It still collects what the next steps need: your roles and dates, contact line, a few key numbers, your targets and one story.

## Step 5. Check a job before you apply

Type `/career-cc:evaluate`, then a space, then paste the job description into the same message. Press Enter.

> /career-cc:evaluate *(paste the job description here)*

A link to the job post also works. If Claude cannot open the link (LinkedIn often needs a login), paste the text instead.

You get a verdict on whether the job fits you, what is strong, what is missing and whether it is worth a day of your effort.

## Step 6. Make your first tailored resume

If the verdict is GO, or CAUTION and you still want to go ahead, type:

> /career-cc:apply

You get a tailored resume, a cover letter and a few likely interview questions. The files are saved in the `output` folder inside `Job Search`.

You get a Word file if your computer can make one without new software. If not, you get a text version of your resume. Open it in Word (File, then Open, then choose the file) and save it as a Word document. On a Mac, Pages also works. Both keep the file on your computer. Google Docs is another way, but uploading the file gives Google a copy of your resume. You never need to install anything.

Read both documents before you send them. They go out under your name.

## Step 7. Log it

> /career-cc:track-application

This adds a row to your tracker in `wiki/applications.md`. After a few applications, `patterns` can show you what is working, and `followup` reminds you who to chase.

## When an interview is booked

| Type this | What you get |
|-----------|--------------|
| `/career-cc:research-interviewer` | A brief on the company and the person interviewing you. The company brief uses what you give it plus public company facts it can cite. The person's profile uses only what you give it |
| `/career-cc:interview` | Your pitch, the stories to use, likely questions and a 90-day plan |
| `/career-cc:mock-interview` | A practice round, one question at a time, answered out loud, with scores and follow-up pushback |
| `/career-cc:debrief` | After the real round: what to fix before the next one |
| `/career-cc:salary-negotiate` | Your range, scripts and how to handle a counter-offer |

To practise by listening and speaking away from your desk, see [docs/notebooklm-and-recording.md](docs/notebooklm-and-recording.md).

## Other skills

| Type this | Use it for |
|-----------|-----------|
| `/career-cc:outreach` | A message to a recruiter, an alumnus or a referral |
| `/career-cc:generic-letter` | A short letter friends can forward for you |
| `/career-cc:followup` | Applications that have gone quiet |
| `/career-cc:patterns` | What converts and what to change, once you have a few outcomes |
| `/career-cc:update-memory` | What worked and what did not, after each outcome |

## If something goes wrong

- **No `career-cc:` entries when you type `/`.** Open Customize, then Plugins. Check career-cc is installed and switched on. Then start a new conversation in the Code tab (look for **New session** or a plus sign near the top of the sidebar).
- **"I cannot find your profile."** You are in a different folder. Open `Job Search`. If you never ran setup, run `/career-cc:onboard-me`.
- **`[TO CONFIRM]` in a document.** The plugin is asking, not inventing. Answer it in the chat, or tell Claude the fact and ask it to add it to your fact sheet.
- **Claude asks to install a program.** You do not need to. Say no, and ask for the text version instead. You can open it in Word or Pages.
- **On Windows, the Code tab says Git is required.** Git is a free program the Code tab needs on Windows. Follow the app's link to install it, then restart the app.

## Set up with version 3.0?

Update the plugin: open **Customize**, then **Plugins**, and look for an update option on career-cc. If there is none, uninstall career-cc and install it again (Step 1). Your `Job Search` folder is not touched. Then check that **Customize**, then **Plugins**, shows career-cc version 3.1.0. If it still shows the old version, remove the marketplace and add it again with the same address, `aksheyw/career-command-center-template`. Then install career-cc again. Next, start a new conversation in the Code tab, in your `Job Search` folder. A conversation that was already open may still run the old version. Then run `/career-cc:onboard-me` once to get the map of your folder.

## Used version 2 before?

**Back up before you update.** Follow "Upgrading from v2" in the [CHANGELOG](CHANGELOG.md), in its order. Then open your new `Job Search` folder and run `/career-cc:onboard-me`. It finds your old files, copies them in and leaves the originals untouched.

## The one rule this plugin keeps

It uses only your own facts. It never invents a number, a job title or a story. When something is missing, it asks. That is the part a generic resume tool will not do for you.
