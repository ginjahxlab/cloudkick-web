# CloudKick — Web Frontend

**Product:** CloudKick Beta Web App  
**Status:** 🔴 NOT STARTED — Depends on EXP-A or EXP-B passing  
**Owner:** Neo Stark (R&D) — GINPLAY / Quonord  

---

## Vision

CloudKick is a cloud gaming + competitive betting + social platform.  
Users play PSP football games (PES, Winning Eleven) directly from their browser.  
They bet against each other using platform coins. Matches stream live. Leagues build community.

**Phase Zero focus:** Prove the cloud gaming tech works.  
**This repo:** The web interface users will see.

---

## Games (Phase Zero)
- ⚽ **PSP (Pro Evolution Soccer)** — primary game, clearly branded as PSP
- ⚽ **Winning Eleven** — second game, users bet per game title
- Future: more PSP titles as the platform grows

Users will see clearly which game they're playing and betting on — full transparency, strong brand recognition since people already know these games.

---

## Architecture

```
[CloudKick Web App]
  ├── Landing Page (game lobby)
  ├── Game Launcher (connects to EXP-A stream OR EXP-B WASM)
  ├── Match Room (live game view + chat)
  ├── User Auth (Firebase)
  ├── Wallet (coins — Phase 1)
  ├── Betting Interface (Phase 1)
  └── League System (Phase 2)
         ↓
[Backend]
  ├── Firebase Auth + Realtime DB
  ├── VPS Game Server (EXP-A) OR WASM client (EXP-B)
  └── AdHoc Relay Server (multiplayer)
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Frontend | React (Vite) |
| Styling | TailwindCSS |
| Auth | Firebase Authentication |
| Database | Firebase Realtime DB |
| Storage | Firebase Storage (game files) |
| Hosting | Firebase Hosting (frontend) |
| Game Engine | EXP-A (WebRTC stream) or EXP-B (WASM) |
| Payments | Phase 1 |

---

## File Structure (Planned)

```
cloudkick-web/
├── public/
│   └── index.html
├── src/
│   ├── pages/
│   │   ├── Home.jsx          # Game lobby
│   │   ├── GameRoom.jsx      # Active match
│   │   ├── Profile.jsx       # User stats
│   │   └── Leaderboard.jsx
│   ├── components/
│   │   ├── GameLauncher.jsx  # Loads EXP-A or EXP-B
│   │   ├── GameCard.jsx      # PSP / Winning Eleven cards
│   │   └── BetPanel.jsx      # Phase 1
│   ├── firebase/
│   │   └── config.js         # Firebase keys (Phase Zero — hardcoded)
│   └── App.jsx
├── package.json
└── vite.config.js
```

---

## Firebase Config (Phase Zero — Keys Injected Directly)

```javascript
// src/firebase/config.js
// PHASE ZERO ONLY — keys will be moved to env vars in Phase 1
const firebaseConfig = {
  apiKey: "PASTE_KEY_HERE",
  authDomain: "PASTE_HERE",
  databaseURL: "PASTE_HERE",
  projectId: "PASTE_HERE",
  storageBucket: "PASTE_HERE",
  messagingSenderId: "PASTE_HERE",
  appId: "PASTE_HERE"
};
export default firebaseConfig;
```

---

## Roadmap

| Phase | Feature | Status |
|---|---|---|
| Phase 0 | Game launcher (EXP-A + EXP-B) | 🔴 Not started |
| Phase 0 | Basic game room UI | 🔴 Not started |
| Phase 1 | User auth + profiles | 🔴 Not started |
| Phase 1 | Coin wallet + betting | 🔴 Not started |
| Phase 2 | Leagues + social | 🔴 Not started |
| Phase 3 | Mobile app (Capacitor) | 🔴 Not started |

