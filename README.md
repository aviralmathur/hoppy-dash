# 🟦 Hoppy Dash

A bright, kid-friendly endless runner inspired by *Geometry Dash* — built as a **single, self-contained HTML file** (HTML + CSS + JavaScript, no libraries, no build step, no external assets).

### ▶️ Play it live: **https://hoppy-dash.vercel.app**

Or just open `index.html` in any modern browser — it works offline by double-clicking.

---

## 🎮 How to play

Press **Space**, **click**, or **tap** to jump. Your little square runs on its own — your only job is good timing!

- Hop over the **spikes** 🔺
- **Don't** jump under the striped **caution blocks** — run underneath them
- Land on top of the **teal platforms**
- Ride the **purple gravity-flip gates** (the world turns upside-down!)
- Hit **green pads** for a speed boost ⚡
- Grab **stars** ⭐ for bonus points and to grow your **streak** multiplier

Touch a hazard and you get a cheerful **"Try Again!"** screen — tap to restart.

## ✨ Features

- **7 stages**, each introducing one new mechanic so kids learn the rhythm: *Hop → Double Trouble → Up High → Duck Under → Zoom → Flip → Master*
- **Forgiving collisions** — spike hitboxes are much smaller than the triangles, so near-misses don't feel unfair
- **Gravity-flip zones** and **speed-boost pads** (the signature moves)
- Double/triple spikes, tall vs. short spikes, head-height blocks, and multi-height platforms
- Deliberate, learnable patterns (not pure randomness); spacing tightens gently as your score climbs
- **Streak/combo** multiplier, collectible stars in risky spots, live **Score / Streak / Stage**, and a persistent **Best** score
- Warning flash + sound before tougher sections; happy stage-up banners
- Cheerful cartoon visuals: smiley square with squash-&-bounce, parallax sky/clouds/hills, clear ground line
- Full **Web Audio** sound effects + a soft, toggleable background tune (🔊 button)
- **Responsive** for desktop (keyboard/mouse) and touch/mobile

## 🛠️ Tech

Plain HTML5 Canvas and vanilla JavaScript in one file. Physics, level generation, audio, and rendering are all hand-rolled — no dependencies. High score is saved in `localStorage`.

## 💻 Run locally

No tooling required — open `index.html` directly. To serve it over HTTP instead:

```bash
# Python
python -m http.server 5544
# then visit http://localhost:5544
```

---

Made with ❤️ for young players. Deployed on [Vercel](https://vercel.com).
