# 🔥 Hot Takes — Spicy Party Debate Card Game

A mobile-friendly, single-file web application inspired by debate-style party card games. Gather your friends around one screen for **Pass & Play**, or connect remotely from any phone using **Multi-Device Room Mode** with live microphone controls, optional WebRTC video tiles, Text-to-Speech, and an **AI Imperial Judge**.

---

## 🎮 How to Play

1. **Choose Your Play Style:**
   * **📱 Pass & Play (Default):** Everyone shares one phone, tablet, or laptop screen.
   * **🌐 Multi-Device Room:** The host creates a room and shares the **4-character room code**, invite link (`?room=CODE`), or scannable **QR code** so everyone can join from their own phone.
2. **Set Up Players & Decks:**
   * Switch between **Players** mode (with a rotating Judge each round) or **Teams** mode.
   * Select which categories to include (Spicy Food, Everyday Life, Pop Culture, Relationships & Dating, Unpopular Tech, Work & School) or **➕ Add Card** to create your own custom prompts (saved locally in `localStorage`).
   * Set the target score needed to win.
3. **Flip a Card & Pick a Stance:**
   * Each round reveals a spicy opinion card.
   * Players choose their stance: **Agree 🔥**, **Disagree 🧊**, or **It Depends 🤷**.
4. **Debate (60 Seconds):**
   * Use the built-in countdown timer to argue your side.
5. **Deliver the Verdict:**
   * **Human Judge Mode:** The Judge awards **+1 point** to the side with the most convincing argument.
   * **AI Imperial Judge Mode:** Record both arguments with your microphone (or type/edit them), then summon the AI Judge to roast both sides and automatically award the point.
6. **Crown the Champion:**
   * First player or team to reach the goal wins with a confetti celebration!

---

## ✨ Key Features

* **72+ Built-In Prompts & Custom Cards:** Six themed categories plus a built-in custom card creator saved to the browser via `localStorage`.
* **Read Cards Aloud (TTS):** Toggleable Text-to-Speech using the Web Speech API (`window.speechSynthesis`) to automatically read cards when drawn, plus a manual **Read Again** button.
* **AI Imperial Judge Mode:** Toggleable mode that captures spoken arguments via `SpeechRecognition` (with text fallback), sends transcripts to the Gemini API, and delivers a witty verdict.
* **Multi-Device Room Mode:** Real-time room syncing powered by Firebase Firestore using 4-character room codes, shareable links, and QR codes.
* **Per-Phone Microphone Controls:** Each connected player gets a dedicated **Unmute to Speak / Mute** button with live mic-status indicators (`🎙️` / `🔇`).
* **Optional WebRTC Video + Audio Tiles:** Default-OFF peer-to-peer camera and audio streaming for remote game nights, displayed in a compact horizontal strip with avatar fallbacks.
* **Graceful Offline Fallback:** If Firebase or microphone permissions aren't available, **Pass & Play** continues working smoothly without interruption.

---

## 🛠️ How the App Is Built

This project is designed as a **single, self-contained HTML file** with zero build steps required:

* **Frontend & Styling:** HTML5, **Tailwind CSS** (via CDN), and Google Fonts (*Fredoka* & *Inter*) with CSS 3D card-flip animations and a custom HTML5 Canvas confetti engine.
* **Audio & Speech:**
  * `window.speechSynthesis` for reading prompts and AI verdicts aloud.
  * `SpeechRecognition` / `webkitSpeechRecognition` for live voice-to-text argument transcription.
* **Real-Time Sync & Signaling:**
  * **Firebase Firestore** (loaded via ES module CDN) syncs game state, scores, stances, mic/camera status, and WebRTC signaling (`offers`, `answers`, `iceCandidates`).
  * **Firebase Anonymous Auth** signs players in automatically before accessing room documents.
* **Peer-to-Peer Video:**
  * Native **WebRTC** (`RTCPeerConnection`) using Google's public STUN server (`stun:stun.l.google.com:19302`). Live video and audio travel directly between players' browsers with DTLS/SRTP encryption.
* **AI Judging:**
  * Structured JSON output from the **Gemini API**, designed to be routed through a lightweight serverless proxy (`AI_JUDGE_PROXY_URL`) when hosted publicly.

---

## 🔒 Privacy & Security Notes

* **Default-OFF Hardware:** Cameras and microphones are always off by default and require explicit user action plus browser permission.
* **Peer-to-Peer Media:** Live video and audio are never recorded or stored on a database server.
* **Local-Only Pass & Play:** In Pass & Play mode, scores and custom cards remain strictly in `localStorage` on your device.
* **Public Hosting Hardening:**
  1. Enable **Anonymous Sign-In** in your Firebase Console (*Authentication → Sign-in method*).
  2. Apply **Firestore Security Rules** to restrict access to authenticated users with a valid 4-character room code and block room listing.
  3. Set a **24-hour TTL policy** on finished rooms so old transcripts and signaling data auto-delete.
  4. Route Gemini API calls through a serverless proxy (Cloudflare Worker, Netlify Function, or Firebase Cloud Function) instead of placing a raw API key in client-side code.

---

## 🚀 Hosting on GitHub Pages

1. Create a **Public** repository on GitHub.
2. Upload your HTML file (recommended filename: `index.html` for the shortest link, or `mad_services_hot_take.html`) and this `README.md`.
3. In your repository, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Select the **main** branch and **/(root)** folder, then click **Save**.
6. After ~1 minute, your app will be live over **HTTPS** (required for mobile microphones and cameras):
   * With `index.html`: `https://<username>.github.io/<repo-name>/`
   * With `mad_services_hot_take.html`: `https://<username>.github.io/<repo-name>/mad_services_hot_take.html`