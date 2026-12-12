# Panchayat Lauki

![HTML](https://img.shields.io/badge/HTML-single%20file-E34F26?logo=html5&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Landmarker-0097A7?logo=google&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20static%20assets-F38020?logo=cloudflare&logoColor=white)

> **SOOCHNA: Gram Panchayat Phulera**
> Sabhi gaon waalon ko soochit kiya jaata hai ki panchayat office mein ek nayi lauki aayi hai.
> Isse 5 barabar-ish tukdon mein kaatna hai. Chaaku apne aap chalega, aapko bas sahi time pe muh kholna hai.
> *Aadesh anusaar, Pradhan ji*

**Khelo yahan:** https://panchayat-lauki.teeaarbee.com (phone pe kholo, front camera chahiye)

| Shuru | Jeet | Haar |
|---|---|---|
| ![Home screen](docs/start.png) | ![Jeet gaye](docs/win.png) | ![Chook gaye](docs/miss.png) |

A face-filter game for the phone browser, themed on the show *Panchayat*. A bottle gourd (lauki) sits on
your face and follows your head, a knife slides back and forth under it, and you open your mouth to
chop. Cut it into 5 pieces to win. The game can record itself as a 9:16 video with sound, ready to
post as a Reel or send on WhatsApp. Everything runs on the phone; nothing is uploaded.

---

## Khel ke niyam

1. Camera on karo. Lauki seedha aapke chehre pe, naak ke level pe aa jaayegi, aur aapke saath hilegi.
2. Neeche chaaku left-right chalta rahega, upar dotted line ke saath.
3. **Muh kholo** (ya screen pe **tap** karo) toh chaaku lauki pe girega aur ek tukda kat ke gir jaayega.
4. **5 tukde** kaat liye toh *HUM JEET GAYE!*
5. Chaaku lauki ke bahar gira toh *CHII SASUR!* Ek galti aur khel khatam.
6. Har tukde ke baad chaaku thoda tez ho jaata hai. Sar hila ke lauki ko chaaku ke neeche laao.

## Video record karna

Neeche laal button dabao. Camera, lauki, chaaku, text, chop ki awaaz aur aapki awaaz, sab record hota hai.
Stop karte hi preview aata hai. **Save / Share** se seedha Instagram ya WhatsApp pe bhej sakte ho.
Kuch bhi upload nahi hota, sab phone pe hi banta hai.

## Features

**Gameplay**

- Face tracking with the front camera: the lauki is placed on your face at nose level and moves with
  your head, while the face itself stays clear (lauki under the chin, result text in the lower third).
- Open your mouth to drop the knife (detected from the `jawOpen` face blendshape). Tapping the screen
  (or Space on a keyboard) works too, and a "Sirf tap" mode turns mouth detection off.
- A "PALTO" button switches between the front and back camera.
- 5 pieces to win, one miss and the game is over. The knife speeds up after every piece.
- Win and lose screens with lines from the show ("HUM JEET GAYE!", "CHII SASUR!"), a chop sound, and
  the show's voice clips when they are present (see [Sound clips](#sound-clips)).

**Recording**

- One tap records the game frame: camera, lauki, knife, text, chop sounds and your voice.
- The recorded frame is exactly 9:16 at 1080x1920, and the game is kept inside the Instagram Reels safe
  zone (clear of the caption area and the right-hand action rail).
- After stopping you get a preview, then **Save / Share** uses the phone's share sheet (Web Share API
  with files), or downloads the file where sharing is not available.
- MP4 on iPhone, MP4 or WebM elsewhere, depending on what `MediaRecorder` supports. Audio is kept in
  sync on iPhone.

**Privacy**

- The camera feed, face tracking and recording all stay on the device. There is no backend.

## How it works

```mermaid
flowchart LR
    C["Front camera<br/>getUserMedia"] --> M["MediaPipe Face Landmarker<br/>face_landmarker.task"]
    M -- "face landmarks" --> L["Lauki position"]
    M -- "jawOpen score" --> K["Knife drop"]
    T["Screen tap"] --> K
    L --> G["Game loop<br/>canvas 1080x1920"]
    K --> G
    G --> S["Screen"]
    G -- "canvas stream" --> R["MediaRecorder"]
    A["Mic + game sounds<br/>Web Audio"] --> R
    R --> P["Preview, Save / Share"]
```

- The whole game is one file, `public/index.html`: HTML, CSS and a JavaScript module, with no build step.
- MediaPipe Tasks Vision (`@mediapipe/tasks-vision` 0.10.14) is loaded from jsDelivr; the face model
  file is served from this repo (`public/face_landmarker.task`).
- The lauki, knife and pieces are drawn in code on a `<canvas>` (a 540x960 logical frame rendered at
  2x). There are no image assets in the game itself.
- Sounds are generated with the Web Audio API. Game audio and the mic are mixed into the canvas stream
  for recording.

## Tech stack

- Vanilla HTML, CSS and JavaScript (ES modules)
- MediaPipe Face Landmarker (Google, Apache 2.0) for face landmarks and blendshapes
- Canvas 2D, Web Audio API, MediaRecorder, Web Share API
- Google Fonts (Lilita One, Nunito)
- Cloudflare Workers static assets for hosting

## Getting started

### Prerequisites

- A phone or laptop with a front camera and a recent browser
- Python 3 (or any static file server) to serve `public/` locally
- Node.js, only if you deploy with Wrangler

There are no dependencies to install and no environment variables.

### Running locally

The camera only works on `https` or `localhost`.

```sh
cd public
python3 -m http.server 8000
# then open http://localhost:8000
```

To try it on a phone, it has to be served over HTTPS (deploying it is the easiest way).

### Sound clips

On a win or a loss the game plays the show's voice clips from `public/sfx/` (`hum-jeet-gaye.m4a` and
`chii-sasur.m4a`). Those clips belong to the show, so they are gitignored and not in this repo. Without
them the game falls back to its own generated tones. Put the files in `public/sfx/` before deploying if
you have them.

## Deploy

```sh
npx wrangler deploy
```

`wrangler.toml` serves `public/` as static assets and already sets the custom domain. `public/_headers`
adds security headers (HSTS, `nosniff`, a referrer policy, a permissions policy and a CSP that limits
framing) to every response.

## Project structure

```
public/
  index.html             the whole game: markup, styles, game loop, face tracking, recording
  face_landmarker.task   MediaPipe face model (about 3.7 MB)
  _headers               security headers for Cloudflare
  sfx/                   optional show voice clips (gitignored)
docs/                    screenshots used in this README
wrangler.toml            Cloudflare Workers static assets + custom domain
```

## Notes

- Built for phones. It works on a laptop webcam too, but the layout is a 9:16 portrait frame.
- The MediaPipe library and fonts come from public CDNs, so the first load needs a connection.
- Camera permission is required to play.

## Shukriya

- Idea: Snapchat ka [Bread Cut Game lens](https://www.snapchat.com/lens/8fdc8899da3d4f04a9e5a6e1cadcace3) by Vaibhav. Humne bread ki jagah lauki rakh di.
- Face model: Google MediaPipe (Apache 2.0).

---

*Is repo ko Phulera panchayat office ki file mein darj kar liya gaya hai. Mohar baad mein lagegi.*
