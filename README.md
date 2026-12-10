<p align="center">
  <a href="https://wmainstream.pl"><img src="media/card.png" width="100%" alt="Celuj w mainstream: the majority wins"></a>
</p>

<p align="center">
  <a href="https://wmainstream.pl"><img src="https://img.shields.io/badge/%E2%96%B6%20play%20now-wmainstream.pl-e98b3a?style=for-the-badge&labelColor=1f2a2e" alt="Play now"></a>
  <img src="https://img.shields.io/badge/new%20quiz-every%20day-5aa39a?style=for-the-badge&labelColor=1f2a2e" alt="New quiz every day">
  <img src="https://img.shields.io/badge/free-no%20account-f3e7c9?style=for-the-badge&labelColor=1f2a2e" alt="Free, no account">
</p>

# <img src="media/kayak.svg" height="30" align="top"> Celuj w mainstream

**A daily quiz in Polish where the most popular answer wins.**

Most quizzes reward the right answer. This one rewards the answer everyone else gave. Name a tool, an autumn vegetable or a road sign, and if most players typed the same thing, you get the most points.

<p align="center">
  <img src="media/river.gif" width="85%" alt="Kayaks on the Vistula in Warsaw at golden hour">
</p>

## How to play

1. **8 questions a day**, the same for everyone, with a new set at midnight Warsaw time.
2. **20 seconds** to type your answer to each one.
3. **The crowd decides the points:** the most common answer is worth 100, rarer ones less. An answer that is not on the list still counts for 1 point and goes to moderation, where it can earn more.
4. **Points are kilometres.** A perfect day of 800 points takes your kayak down the whole Vistula, from Kraków to the Baltic. Your result is a place on the river, like *"592 km down the Vistula, past Płock"*.

## A trip down the Vistula

The world changes as you go: golden afternoon by Kraków, sunset halfway, then dusk with city lights and fireflies over the Baltic.

| Kraków, km 0 | Warsaw, km 433 |
|:-:|:-:|
| <img src="media/km0.png" alt="Kraków at km 0"> | <img src="media/km433.png" alt="Warsaw at km 433"> |
| **Toruń, km 650** | **Gdańsk, km 861** |
| <img src="media/km650.png" alt="Toruń at sunset, km 650"> | <img src="media/km861.png" alt="Gdańsk at dusk, km 861"> |

## Screenshots

<p align="center">
  <img src="media/question.png" width="64%" alt="A question on desktop">
  <img src="media/question-phone.png" width="16%" alt="A question on a phone">
  <img src="media/summary-phone.png" width="16%" alt="The day's result on a phone">
</p>

## What's inside

- **Everything is drawn in code** on a canvas, with no image files: parallax hills with churches and windmills, storks, anglers, ducks with ducklings, reeds and water lilies
- **Living water** that reflects everything above it, with ripples, glints of sunlight, mist, and rings from the paddles
- **One pixel grid** across the whole game, with colour transitions dithered by hand instead of blurred
- **My own pixel fonts**, *Nurt* and *Nurt Display*, built to fit that grid exactly
- **Sound synthesized live** with Web Audio: the river, birds, paddles and a bell as you pass a town
- **Companions:** the better your last answer, the more kayaks paddle along with you
- **Streaks, stats and a shareable result card**, all kept on your device, with no account

## Built with

Vanilla JavaScript and esbuild, with a canvas renderer and no framework or game engine. It runs on Cloudflare Workers + D1, with tests in node:test and Playwright.

---

<p align="center">
  <sub>This repository is the public page for the game. The source code is private.<br>
  Made by <a href="https://github.com/KubaFracek">@KubaFracek</a> · also by me: <a href="https://waggle.quest">Waggle</a>, a daily geography puzzle</sub>
</p>
