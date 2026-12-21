# VNXY PET ARENA

**MVP 0.1.0** — browser-based creature arena with Solo vs AI and peer-to-peer multiplayer rooms.

## Features
- Responsive cyber-blue/neon-green interface.
- Three starter creatures: Flarefox, Aquafin, and Mossling.
- Solo battle against a basic AI.
- Create a room and share its Room ID.
- Join a room with a Room ID; designed for up to 4 players.
- Host-authoritative battle state with peer-to-peer WebRTC data connections.
- No player account or paid game server required for this prototype.

## Run locally
Open `index.html` from a local web server (recommended), or publish the repository with GitHub Pages. Internet access is required to load the PeerJS client and establish multiplayer signaling.

## Multiplayer notes
This prototype uses the public PeerJS cloud signaling service and WebRTC peer-to-peer connections. It is a prototype dependency, not a guaranteed production backend: public signaling availability, browser network restrictions, and NAT/firewall conditions can affect connections. The host must keep the browser tab open for the room to remain available. Do not treat this MVP as cheat-proof or production-secure.

## Publish with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions**.
3. Push to `main`; the included workflow publishes the static site.
4. Open the Pages URL shown in Settings → Pages.

## Current scope
This is the first playable foundation. 3D GLB character loading, persistent profiles, matchmaking, reconnect handling, authoritative server validation, and polished turn-based multiplayer flow are future milestones.
