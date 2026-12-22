# Cast & Compile (working title) by Studio Syntax Sorcery

## Problem
Engineering students who game have short gaps between classes. Daily games like Wordle fit those gaps but aren't thrilling. Action games are exciting but repetitive: skill comes down to reflexes and grinding, not creativity. And nothing connects to what they actually study. There is no quick, exciting game that rewards the way engineers think.

## Users
**Primary:** Engineering students who play games and have 3 to 5 minutes between lectures, mostly on a phone or laptop browser.
**Later:** Other students and casual gamers who like word games or puzzles.

## Solution (MVP)
A 3D browser action game played in short runs:
- **Spells from words:** Collect word drops and combine them into spells (FIRE + STORM = Firestorm). 8 starting words, about 15 spells.
- **Programmable helper:** One drone that players program with simple code using 3 to 5 commands (for example `IF enemy_near THEN cast(FIRE)`, `LOOP 3: heal()`). Invalid code causes a "Syntax Error" and the command fizzles.
- **Short runs:** One campus-themed arena. Survive waves for 3 minutes and get a score.
- **Daily challenge:** Same map and words for everyone each day, generated from the date.
- **Share result:** A Wordle-style text summary to paste into group chats.
- **Progression:** Unlock a new word or drone command every few runs, saved on the device.
- **Healthy breaks:** One daily challenge plus limited practice runs, then a nudge to take a break.

## Out of scope
- Online multiplayer, servers, accounts and online leaderboards
- Calling AI live during play (it needs a server and costs money)
- Reading free text that players type
- More than one arena or helper type; custom bosses (a personal touch planned for later)
- Native mobile apps and app store release

## How it works
- **Stack:** JavaScript with Babylon.js (3D in the browser, built-in physics and collisions), free low-poly asset packs, hosted free on itch.io or GitHub Pages.
- **Spells:** A combination table in a data file (word + word = spell, with effect, damage and cooldown).
- **Drone code:** A tiny command interpreter supporting IF, LOOP and a few actions, with clear error messages.
- **Daily challenge:** Date-seeded procedural map and word set, so it needs no server.
- **Saving:** Progress and unlocks stored in the browser.
- **Role of AI:** Claude Code writes and tests the game code. Claude designs and balances the word combinations and writes spell names and descriptions ahead of time. These ship in a data file, so there is no AI at runtime.

## Milestones (week by week)
- **Week 1:** Babylon.js basics. A player moving in a 3D arena with a camera, running in the browser.
- **Week 2:** Enemies that chase the player, health, death and restart.
- **Week 3:** Word drops and an inventory. First 3 spells working.
- **Week 4:** Full combination table (8 words, about 15 spells), balanced with Claude.
- **Week 5:** A 3-minute run timer, waves and scoring.
- **Week 6:** The drone, plus the code interpreter with 2 commands.
- **Week 7:** 3 to 5 commands, a code editor panel, and Syntax Error feedback.
- **Week 8:** Campus-themed arena art from free assets.
- **Week 9:** Date-seeded daily challenge and Share result text.
- **Week 10:** Progression unlocks and local saving. Break nudges.
- **Week 11:** Mobile browser controls and a performance pass.
- **Week 12:** Playtest with 15 friends via a WhatsApp group.
- **Week 13:** Fix the top issues from playtesting.
- **Week 14:** Measure metrics, publish on itch.io, record a demo video.
- **Buffer:** Remaining spring weeks.

## Success metrics
- **Run length:** at least 80% of runs end between 3 and 5 minutes.
- **Fun:** at least 8 of 15 testers play again the next day without being reminded.
- **Retention:** at least 40% of testers play the daily challenge on 4 or more days in week one.
- **Performance:** loads in under 10 seconds on mobile data, and 30+ FPS on a mid-range phone browser.
- **Measured through** testers posting their daily Share result in a group chat.

## Risks and open questions
- **First game and first engine:** the learning curve may slow weeks 1 to 3. Mitigation: keep the art simple and let Claude Code write small, tested pieces.
- **3D on phone browsers** may run poorly. Fallback: lower graphics settings, or a top-down camera.
- **Two systems (spells and code)** may be too much for players in a 3-minute run. Test whether the drone is fun or a distraction.
- **"Relatable" turning into "homework":** coding must feel like a power-up, not a quiz.
- **Competing with PageWave for time:** treat PageWave as the priority and protect a fixed weekly slot for this game.
- **Similar games exist** (Echoes of Syntax, Magicka). The 3D, programmable helper and daily format must feel clearly different.
- **Open:** final game name, boss design, and whether teammates join (and in which roles).
