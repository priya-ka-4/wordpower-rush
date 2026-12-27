<p align="center"><img src="media/logo.png" width="120" alt="WordPower Rush logo"></p>

<h1 align="center">WordPower Rush</h1>
<p align="center"><b>Say it. Run it. Find the treasure!</b><br>A voice-controlled 3D runner through Hyderabad's old city. Play with your voice, or just tap.</p>

<p align="center">
  <a href="https://pri-p.itch.io/wordpower-rush"><b>▶ Play free on itch.io</b></a> &nbsp;·&nbsp;
  <a href="https://wordpower-rush.netlify.app"><b>Play on the web</b></a>
</p>

<p align="center"><img src="media/gameplay.gif" width="640" alt="WordPower Rush gameplay"></p>

## The story
Grandpa Ravi, the old city's favourite storyteller, has vanished near Charminar while hunting for the Nizam's lost treasure. The sneaky Hush Gang wants the treasure too. Race them through Laad Bazaar, the Gulzar Houz arches, Pathergatti, the Salar Jung Museum, the Musi river bank and Chowmahalla Palace, find each clue, and bring Grandpa home.

## Play with your voice
There are no buttons to learn. You pick your own word for every power, **in any language** (English, Hindi, Telugu, Tamil, Spanish and more), and say it to make your runner leap, smash, sneak, turn or blast.

- 18 levels in 6 places around Charminar. Come 1st in each race to grab a clue and unlock the next level
- A colourful bazaar to run through: bangle, pearl, jewellery, saree, attar and sweet shops, Irani cafés, fruit and flower sellers, and string lights
- ☕ Chai boost pads, 🍥 jalebi coin combos and a final sprint at the end of every level
- 😂 Funny Telugu meme reactions when you win, fall, overtake or beat a boss (switch them on or off anytime)
- Dhol and tabla music that gets quieter while you speak
- A "How to play" screen that shows every obstacle and the word to say
- "Say your word": the game listens and saves the word the way it hears it, so spelling never matters (great for Telugu words like dhunku)
- 8 runners to unlock: Meera, Kabir, Aarav, Zoya, Lakshmi, Imran, Salman and Noor
- Easy mode: your runner waits at each trap until you say the word
- Player profiles, so the whole family can play on one device
- No sign-in, and it works on phones, tablets and computers

Friends and family of all ages have played it, from kids to grandparents. It's a fun way to practise speaking a language, and it's easy for anyone who finds buttons hard to use.

## No mic? Play with your hands 🖐
You don't have to talk to have fun. Tap **🖐 Play with buttons** on the start screen and use the round on-screen buttons (or the keyboard on a computer). The hint bar tells you which button to tap, and the funny **Telugu meme reactions** still play when you win, fall, overtake or beat a boss. It's perfect for a quiet bus ride, a noisy room, or players who'd rather tap than speak.

| Key | Action |
|---|---|
| Space or ↑ | Leap |
| B | Smash |
| S or ↓ | Hush |
| F | Blast |
| ← / → | Turn left / right |
| G | Shield |
| P | Start / pause |

<p align="center"><img src="media/hands_mode.jpg" width="60%" alt="Playing with buttons"></p>

## Screenshots
| | |
|---|---|
| <img src="media/screen_1.jpg" alt="Laad Bazaar"> | <img src="media/screen_2.jpg" alt="Gulzar Houz"> |
| <img src="media/screen_3.jpg" alt="Pathergatti"> | <img src="media/screen_4.jpg" alt="Musi river"> |

| <img src="media/chai_boost.jpg" alt="Chai boost"> | <img src="media/screen_5.jpg" alt="Chowmahalla Palace"> |

<p align="center"><img src="media/how_to_play.jpg" width="60%" alt="How to play screen"></p>

## How to play
1. Open the game in Chrome or Edge and type your name.
2. Tap **Turn on microphone** and allow it.
3. Choose a word for each power in the Word studio. Type it, or tap **Say your word** and speak it.
4. Read the quick "How to play" screen, then say your Start word and run!

## Built with
- **three.js** for the 3D world, with a cartoon toon-shaded look, outlines and merged meshes so it runs smoothly on phones
- **Web Speech API** for "Word mode", where you say your chosen word in any language
- **Offline voice matching** for "Voice mode": MFCC features and dynamic time warping (DTW) compare what you say against your own recordings, right on the device
- **Meme voice**: short lines recorded by the creator, then turned into a cartoon "hero" voice with the WORLD vocoder (pitch and formant shifting), so no real actor's voice is used
- **Web Audio API** for the dhol and tabla music, and the **Wake Lock API** so the screen stays on while you play
- **ffmpeg** to trim, balance and speed up the voice clips, and **MediaRecorder** so players can record their own sounds
- **Automated play-testing** with headless Chrome (Puppeteer): bots play whole levels to tune difficulty, find frame stutters and check that sounds never overlap
- Plain HTML and JavaScript with no build step, installable as an app (PWA) that works offline

## Tell us what you think
Played it? Leave a comment on the [itch.io page](https://pri-p.itch.io/wordpower-rush#comments) and say what you liked, which word you picked, or how it could be better.

## Privacy
There are no accounts and no data is collected. Names, words and progress stay in your browser. In Word mode, your browser's built-in speech recognition (Google in Chrome, Microsoft in Edge) turns speech into text and may send the audio to that company's servers. The game itself never records or stores your voice. Voice mode matches your own recordings on your device and works fully offline.

---
<p align="center">Made by <a href="https://github.com/priya-ka-4">Pri</a> with help from an AI assistant.</p>
