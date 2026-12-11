# Lore Clash

A live buzzer quiz for two players, played on phones. The host judges, everyone else watches the question, the 30 second clock, the revealed answer and the scores update in real time. Buzzes play a sound and vibrate.

Static site (GitHub Pages) + Firebase Realtime Database + Anonymous sign-in. No accounts for your friends: they just open a link.

## One-time setup

1. **Firebase project.** Create a new project, for example `LoreClash`, on the free Spark plan.
   Use a new project rather than your RoadTripBingo one: step 4 replaces the database rules, which would break any other app sharing that database.
2. **Anonymous sign-in.** Build > Authentication > Sign-in method > Anonymous > Enable.
3. **Realtime Database.** Build > Realtime Database > Create database (any region, start in locked mode).
4. **Rules.** In the Realtime Database Rules tab, paste the contents of `database.rules.json` and Publish.
5. **Web app config.** Project settings > Your apps > Add app (the `</>` web icon). Copy the config values into the `firebaseConfig` block near the top of the script in `index.html`. Make sure `databaseURL` is filled in (Realtime Database tab shows it).
6. **Authorised domain.** Authentication > Settings > Authorised domains: add `tkwanm.github.io`.
7. **GitHub.** Create a repo (for example `tkwanm/lore-clash`), upload `index.html` (and the rules file if you like), then Settings > Pages > Deploy from branch `main`, root. The site will be at `https://tkwanm.github.io/lore-clash/`.

**Heads up:** `questions.json` contains the answers. If the repo is public, anyone can read that file. For a real game, delete it from the repo after you upload it to the host screen (or keep the repo private and use a different host for Pages).

## Running a game

1. Open the site on your phone or laptop and tap **Host a new game**. Use the same browser each time: hosting is tied to that browser.
2. The Question set box opens. Upload `questions.json` (a `.txt` in the pipe format also works, or paste text), then **Save and start new game**.
3. Copy the **player link** at the top and send it to your friends. They open it, pick their name and get a buzzer.
4. Press **Start round**. Read each question aloud. The first buzz starts a 30 second clock on every phone. Press **Correct** or **Wrong**. After a wrong answer the other player can steal with their own 30 seconds.
5. **Reveal to all** shows the answer on every phone. **Peek** shows it only to you.

Host controls: rename players (tap the name), add or remove points with the +/- buttons, **Reset scores**, change the **Question set** at any time.

## Notes

- Questions and answers are stored in the database where only the host browser can read them. Players only receive the current question, and the answer once you reveal it.
- Sound needs one tap on the page first (picking a name does it). Vibration works on Android Chrome; iPhones do not support it. Everyone can mute with the Sound button.
- If the host loses the browser they hosted from (cleared data, new phone), start a new game. Scores live in the database, so nothing else is needed.
- The Firebase web config is not a secret. The rules are what protect the data.

## questions.json format

```json
{"title":"...","categories":["One Piece","Bleach"],"tiers":[{"name":"Hard","points":2},{"name":"Very hard","points":3},{"name":"Elite","points":5}],"questions":[{"category":"One Piece","tier":1,"question":"...","answer":"..."}]}
```

Tier is 1, 2 or 3. Up to 60 questions.


## The Numbers Game (numbers.html)

A second game on the same site and the same Firebase project: https://tkwanm.github.io/lore-clash/numbers.html

- Host opens `numbers.html`, taps **Host a new game**, then **Load starter questions** (the 30 in `numbers-questions.json`) or uploads or pastes their own JSON, and saves. Players open the player link, pick their name.
- Each question (the first one needs the host to tap **Show question**), everyone gets 5 seconds just to read it (no typing), then a 10-second answer window opens. One tap locks a guess. When both players have locked (or the 10 seconds end) the answer is revealed automatically. Tapping Next question goes straight to the next reading phase; only the first question waits for Show question.
- Reveal: the answer counts up from 0 while a balance scale tips toward whoever is closer.
- Multiple choice: every question has six number options. Tap one to lock it in. Right = 1 point (deck `points` changes this), wrong = 0, however close it was.
- Options: add `"options": [..]` per question (include the answer; missing ones are generated) or omit it and six options are generated automatically, with the answer in a random slot. `min` / `max` limit generated options.
- The order is shuffled when you save a deck and again on every restart (untick Shuffle to keep file order).
- Deck JSON: `{"title":"...","shuffle":true,"readSecs":5,"points":1,"questions":[{"category":"One Piece","question":"...","answer":123,"options":[...6 numbers...],"unit":"cm","note":"shown after the reveal"}]}`. Pipe lines (`category | question | answer | unit | note`) also work.
- **Republish `database.rules.json`** in the Firebase console, since it now includes the `numbers` rules next to the `rooms` rules.
- Like `questions.json`, `numbers-questions.json` shows the answers to anyone who opens the repo. Delete it from the repo once you have loaded it.
