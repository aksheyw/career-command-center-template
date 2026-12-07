# NotebookLM and recording: practise one round out loud

This guide is for the days before and after one interview round. It shows how to turn your prep into audio you can listen to and a role-play you answer out loud, using Google's NotebookLM. Then it shows how to learn from a recorded round.

You do not need this guide to use the plugin. It is an extra.

**Before you start, know three things.**
- NotebookLM is a Google service. Anything you upload goes to Google, not to Claude. Run the privacy check in Part A, step 2 every time.
- Google is renaming NotebookLM. Some help pages now call it "Gemini Notebook". It is the same product.
- Button names and menus in NotebookLM change often. The steps below describe what each thing does. If a label does not match, look for the closest one, or check Google's help pages.

---

## Part A. Build a pack for one round

### 1. Make one source file for this round only

Ask Claude in your Job Search folder:

> Make a NotebookLM source file for my next round at [company]. Use only my files. Put corrections from earlier rounds first.

The file should hold, in this order:
1. **Corrections from earlier rounds.** Anything you got wrong or was corrected before. These override everything below.
2. Your answers to the likely questions.
3. The stories you plan to use, from `me/stories.md`.
4. Each number you plan to say, with where it comes from.
5. Your never-say list: claims you must not make.
6. The one thing you want the interviewer to remember.

Keep it to **one round**. What you leave out matters. If notes from other companies are in the notebook, the audio will mix them up.

### 2. Run a privacy check before you upload

Read the file once and remove:
- Anything your current or past employer would call confidential.
- Client or customer names.
- Personal identifiers: phone numbers, addresses, ID numbers, account numbers.
- Your salary and any offer details.
- Distinctive combinations that point back to one employer, such as an exact number together with a niche product. Round the number or describe it in general terms.

Keep the notebook private. Do not share the link.

### 3. Paste the guardrail into every prompt

Add this to the end of every request you type into NotebookLM:

```
Use only the uploaded source. Do not add outside facts. If the source does not cover something, say so. Never invent a number, a date or a quote.
```

The tool can still slip. The guardrail makes slips less likely and easier to spot.

### 4. Generate five things

In the Studio panel, make these five:

| # | What to make | How to use it |
|---|---|---|
| 1 | **Answer rehearsal audio.** An Audio Overview that reads your answers back and interrupts with a sceptical question. | Listen on a walk. Pause at each interruption and answer out loud. |
| 2 | **Debate audio.** The Debate format, arguing against your own point of view. | When it ends, say the other side's three best points out loud. Then answer them. |
| 3 | **Morning reminder.** The Brief format, short. Only your never-say list and key reminders. | Play it on the morning of the round. |
| 4 | **Flashcards.** Hard difficulty. | Number to its source. Question to your first sentence. Never-say phrase to what you say instead. |
| 5 | **Chat role-play.** See step 5. | Your main rehearsal. |

Audio Overviews come in several formats, including Deep Dive, Brief, Critique and Debate. They work in many languages, so you can make one in Hindi or another language if you prefer.

**For users in India:** Google's help page says generated media carries a visible watermark for users in India, including on paid plans. Keep that in mind if you planned to share a clip.

### 5. Role-play in the Chat box, out loud

Type this into the Chat box, with the guardrail:

```
Play the interviewer for this round. Ask one question at a time. Wait for my answer. Push back on anything vague. At the end, list every number I used that is not in the source.
```

Then:
- Set a timer that matches the real round.
- **Say each answer out loud** before you type it in. Speaking is the skill you are practising.
- Read the final list of unsupported numbers. Fix each one in your files, or drop it.

The plugin's own `/career-cc:mock-interview` does the same job inside Claude, with scoring. Use whichever suits you.

---

## Part B. Record and debrief a real round

### 1. Get consent first

**Ask before you record.** Ask the interviewer, or the recruiter beforehand. Follow the company's rules and the law where you and the interviewer are. If you cannot record, write notes straight after the round instead. Notes are enough to debrief.

Three separate permissions. Each one needs its own yes:
1. **To record.** Everyone on the call agrees to the recording.
2. **To process it with Claude.** When you run `debrief`, the transcript's text goes to Claude, like anything you type. `debrief` asks for your OK before it opens the file. Only say yes if the people on the call agreed to the recording and you are comfortable with this use.
3. **To upload it anywhere else.** NotebookLM, another AI tool, a shared drive. Agreeing to be recorded is not agreeing to an upload. Ask the interviewer specifically before you upload a recording or transcript with their voice or words in it. If you did not ask, do not upload it.

### 2. Save the raw files first

Save the recording and its transcript in `rounds/<company>-<role-slug>/<nn>-<round-type>/` in your Job Search folder before you do anything else. Name them `recording.<ext>` (for example `recording.m4a`) and `transcript.md`. Keep them private and on your own computer. Delete them when the process ends, if you prefer.

### 3. Check the transcript before you trust it

Transcription tools make mistakes that look fluent. Look for:
- **The same sentence repeated** many times. The tool can loop.
- **Speaker labels that flip**, so the interviewer's words show as yours.
- **Long gaps** where real speech may have been dropped.

A meeting tool's automatic summary is not a source. Never quote it as something the interviewer said.

### 4. Debrief

Run `/career-cc:debrief` in your folder and point it at the transcript or your notes. It asks for your OK before it reads a transcript (permission 2 above). It will:
1. Pull every line the interviewer said into one list. Read all of it, not a keyword search. Lines from a transcript you checked are quoted word for word. Lines from your own notes are marked as paraphrase, not quotes.
2. Note what went well.
3. Name the **one** worst thing and the fix.
4. Move each "next time" item onto your card for the next round.

Score how you did the craft. Do not try to predict the outcome from it. Small signals in one round rarely predict whether you advance.

### 5. Optional: a read of your delivery

You can upload the audio to an AI tool that can listen to it. Ask only about what it can hear: your pace, filler words, sentences that fade out, pauses before hard answers, and how the interviewer reacted. Check anything it says against the transcript. These tools sometimes credit your words to the interviewer.

This is an upload (permission 3 above). Only do it with a recording of your own voice alone, or with every person's agreement to this specific upload. The privacy check in Part A applies here too.

---

## Sharing what you learned

If you share a lesson with friends or a group, remove names, company names and distinctive number-and-industry combinations first.
