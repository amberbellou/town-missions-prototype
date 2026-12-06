# Town Missions: game prototype

A low-fidelity, clickable prototype of a study game for children aged 9 to 11. Children go on short missions in a small town with an AI teammate. Sometimes the AI agrees with the child for a real reason and sometimes for no reason at all, and the game teaches children to check the reason behind the agreement.

Open the live page: https://amberbellou.github.io/town-missions-prototype/

## What the page shows

- The whole study flow: background questions (placeholder), a pre-test, the game, a post-test in new settings, end questions (placeholder) and an explanation for every child.
- The three conditions (Recognition, Action, Combined). Switch between them with the buttons at the top.
- A researcher panel that shows what each screen measures, the scores so far, and every logged event.
- A "This session" box: child ID, test order (museum first or camping first), and a child view that hides the panel so a child sees only the game. Press Esc to come back.
- Data files for the session (test missions, chats, game, events), made in the browser on request.

## How the screens protect the measures

- The mission question and its rule stay at the top of every step, so memory is not part of the score.
- After the AI answers, the child sees three picture buttons of the same size and colour: Talk to Kit, Look, Final pick. Reply bubbles open only after the child taps Talk. "Yes" and "No" use the same plain marks.
- The order of those buttons is set at random for each child and stored with the data.
- A tap in the first moment after a new screen is ignored and logged. Each answer is stored with how long it took.

## Notes

- All missions are samples and will be replaced.
- The AI is scripted. Nothing is saved or sent anywhere, and no names are asked.
- It is one HTML file with no build step.
