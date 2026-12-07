# The offer other skills make when me/profile.md is missing

Other career skills (apply, evaluate, interview, outreach and the rest) should check for `${CLAUDE_PROJECT_DIR}/me/profile.md` before doing anything else. If it is missing, they should not fail and should not invent facts. They say this, in plain words:

> I do not have your fact sheet yet, so anything I write now would be guesswork. Shall we set it up first? It takes about 45 to 75 minutes, an estimate until we time a real run. There is also a quick version of about 25 minutes. It covers your roles, contact line, a few key numbers, your targets and one story. Say "set me up" to start.

If the person says yes, run `onboard-me`. If they say no, the skill may continue only with facts the person gives in the chat, and must mark every missing fact as `[TO CONFIRM]`.

Before offering, also check for v2 files (see `migrate-from-v2.md`). If they exist, say: "I found files from the older version. I can copy them in first, so you do not have to repeat yourself."
