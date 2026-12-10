# Testing Notes

Last test: December 10, 2026. Tested by Claude, not by a real owner.

## What was tested

1. **A strict read of every file.** CLAUDE.md, README.md, LICENSE-NOTE.md, .gitignore, both tracks, all four templates, and all four skills. Checked for reading level, contradictions, steps that would fail, and banned content.
2. **One dry run.** Claude played the kit's Claude and a made-up owner at the same time. The owner roasts coffee in a small US town. He sells bags at a farmers market and by text message. He wants more repeat buyers. He is a Christian who wants the business to serve people well. Claude followed CLAUDE.md step by step, in English, on the business track, with no tools connected. The outputs are in `examples/coffee-roaster-test/`. Every file there says it is a made-up test.

## What was changed

**Things that would fail in practice**
- README said "paste the link to this kit." A private link cannot be read by the Claude app, and CLAUDE.md only loads when Claude Code runs in the kit folder. README now gives two clear paths: a Claude app Project with the kit files, or Claude Code opened in the kit folder.
- CLAUDE.md told Claude to copy skills into `.claude/skills/`. New skills there are not picked up until a new session, and the copy was not needed. Claude now reads `skills/<name>/SKILL.md` directly. No install step.
- In the Claude app, Claude cannot save files, so "update my plan" next time would find nothing. Claude now tells the owner to save the pages in a note or add them to the Project.

**Things that were slow**
- Step 1 asked one question per tool, and looked for calendar and email, which the plan never uses. It is now one message and one question, and only files or notes count.
- Step 3 had each skill ask its own questions again. That was about 25 more messages. Now Claude drafts each part from the profile, shows it, and asks "Does this fit?" At most one new question per skill.
- README said 30 minutes. The dry run took about 21 interview answers plus 4 plan checks. README now says about 45 minutes, and that you can stop and come back.

**Gaps that made the plan weaker**
- No question asked how much money the owner can spend. But `growth-steps` and paid ads depend on it. Added.
- No question asked where buyers spend time. But the "easy to find" test depends on it. Added.
- No question asked about seasons. For the coffee roaster, the market closing in winter was the one thing most stuck. Added, plus a rule: check the date and season, and do not plan actions that cannot happen this week.
- No question asked what people say when they do not buy. That is the best clue for `offer-builder`. Added.
- The game plan template had a list for the money model, but `money-model` builds a table. The template now has the table, the four scores, and the simple math.
- The next actions template had no place for the draft message Claude offers. Added.

**Consistency and wording**
- Payment lists now match everywhere: cash, card, Pix, Nequi, Daviplata, Bre-B, Venmo, Zelle, transfer, WhatsApp or text orders. US owners were missing before.
- `offer-builder` suggested easier ways to pay, while CLAUDE.md said not to change how they get paid. Now both say: do not push a change, but you may ask about a way buyers already use.
- "Name and stack it" became "Name it and list what is in it." "Subscription" is now explained the first time.
- `customer-finder` now says to message only people who gave their number, and to stop when they say no. Paid ads must stay inside the owner's budget.
- README: "Your answers stay in your copy" was not true for the Claude app. Now it says your Claude account and your copy of the kit. The "Questions" heading became "Sharing this kit."
- Added README.es.md (formal usted) and README.pt.md (você), linked from the top of README.md. They are adapted, not word for word.

**Banned content check:** no author or book names, none of the banned offer names, no fees or discounts for a way of paying, no customers taken from other sellers' bad reviews. None were found before or after.

## What is still untested

- **Real tool connections.** No Drive, notes, or file tools were connected. Step 1 was only checked on paper.
- **A real owner.** A real owner types slower, skips more, and gives vaguer answers. The 45 minute estimate is a guess until someone times it.
- **Spanish and Portuguese runs.** The rules ask for usted and você at a 3rd grade level. No full run was done in either language. Spanish and Portuguese owners will see English file names and English template headings unless Claude translates them. CLAUDE.md asks Claude to write the content in the owner's language.
- **The non-profit track.** It was read and fixed, but not run.
- **The Claude app Project path.** Adding the kit files to a Project and typing "set me up" was not tried in the real app.
- **Coming back.** "Update my plan" and "I did the actions" were not run.

## Weakest part that remains

The plan depends on how well Claude follows "draft first, ask once" in Step 3. If Claude asks every question in the skills anyway, the session gets long and the owner may quit. A real run with a timer is the next test.
