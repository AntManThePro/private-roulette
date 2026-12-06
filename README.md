# Private Roulette

Free, unlimited, random 1-to-1 video chat — no accounts, no tokens, no recording.

Open the page, confirm you're 18+, allow camera and mic, hit **Start**, and you're paired with a random stranger who is online at the same time. Hit **Next** to spin again. Share a room code to invite one specific person instead.

## How it works

- **18+ only.** The gate is in the page before anything else loads.
- **PeerJS + PeerBasket for matching.** The page uses the public PeerJS cloud broker (`0.peerjs.com`) for WebRTC signalling and the public PeerBasket lobby (`peerbasket.bittu.dev`) to find who's waiting. No server of ours runs the matchmaking.
- **Video is direct browser-to-browser.** Once matched, audio and video go straight between the two browsers over WebRTC (Google STUN + Open Relay TURN as fallback for strict NATs). Nothing is recorded or stored by this page.
- **No accounts, no tokens, no timer.** Free and unlimited.

## Cold start

This only works when two people are online at the same time. If no one is waiting, the page says so honestly — "No one waiting right now" — instead of faking a stranger. Traffic has to arrive together, so posting the live link at the same time people are likely to open it is what makes matches happen.

## Run it

Static site, no build step. Host `index.html` anywhere static files are served (GitHub Pages, Netlify, any static host) and open it in a browser with camera/mic permission.
