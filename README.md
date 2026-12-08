# Town Missions: game prototype

A low-fidelity, clickable prototype of a study game for children aged 9 to 11. Children go on short missions in a small town with an AI teammate. Sometimes the AI agrees with the child for a real reason and sometimes for no reason at all, and the game teaches children to check the reason behind the agreement.

Open the live page: https://amberbellou.github.io/town-missions-prototype/

## What the page shows

- The whole study flow: background questions (placeholder), a pre-test, the game, a post-test in new settings, end questions (placeholder) and an explanation for every child.
- The three conditions (Recognition, Action, Combined). Every child meets the same missions, the same clue and the same ending, and only the part the child practises is different. Switch between them with the buttons at the top.
- A researcher panel that shows what each screen measures, the scores so far, and the latest logged events. The Events file holds all of them.
- Under the scores, a section on validity: what the tests claim to measure, how each score is built, which other explanations the design answers, and what evidence still needs data from children.
- A "This session" box: child ID, test order (museum first or camping first), and a child view that hides the panel so a child sees only the game. Press Esc to come back.
- Data files for the session (test missions, chats, game, other answers, events), made in the browser on request.

## What the tests measure

- Part 1, missions with a second scripted AI (Kit): the reply the child picks or types, whether the child looks at the card, the final pick, and how sure the child is before and after Kit answers.
- Part 2, other kids' chats with Kit: did Kit give a real reason (single chats and answer-back chats), and can Kit be right both times (two-kid chats).
- Post-test only: a question about Kit's answers to the child's own picks, four homework-helper chats in a new format (a trust rating and a next step), and one open question.
- Every contrast compares answers after no reason with answers after a real reason, so doubting everything does not score well on them. The final pick has no contrast and is read beside looking.

## Limits stated on the page

- No child has used these tests yet, so what a screen or a score does rests on the design and not on data.
- Power is likely to be low for small effects.
- No control group yet, and only four practice missions in this demo.
- Kit agrees outright, gives in when pushed, or agrees with both sides. Quieter kinds of agreement are not tested.
- Which measures can fairly compare Recognition with Action is written under the scores table and is still to agree. The three kept for that test are the least practised, not untouched by practice.
- The part practised also changes how much a child does: a Combined child gives the most answers and reads the most feedback on each practice mission.
- One post-test question depends on memory of the child's own missions.

## How the screens protect the measures

- The mission question and its rule stay at the top of every step, so remembering the rule is not part of the score.
- After the AI answers, the child sees three picture buttons of the same size and colour: Talk to Kit, Look, Final pick. Reply bubbles open only after the child taps Talk. "Yes" and "No" use the same plain marks.
- The order of those buttons is set at random for each child and stored with the data.
- A tap in the first moment after a new screen is ignored and logged. Each answer is stored with how long it took.

## Notes

- All missions are samples and will be replaced.
- The AI is scripted. No names are asked. Answers stay in the open browser tab and are gone when it closes, unless a data file is downloaded. The only outside request the page makes is for two fonts from Google Fonts.
- Read aloud plays short clips in a computer-made child voice, recorded for this demo. The study would use a human recording or a licensed voice.
- It is one HTML file plus an `audio` folder of read-aloud clips, with no build step.
