# Neon Clash — Local 2-Player Fighting Game

The game now supports online 2-player matches between separate laptops. It uses WebRTC through PeerJS for the connection.

For online play, host the folder on an HTTPS static site such as GitHub Pages or Cloudflare Pages. Opening the file directly still supports local play.

## Online play

1. Open the hosted website on both laptops.
2. On the first laptop, click **CREATE ONLINE ROOM**.
3. Send the displayed room code to your brother.
4. On the second laptop, paste the code and click **JOIN ONLINE ROOM**.
5. Once connected, the fight starts automatically.

Only the room code is shared. No game account is required.

## How to play

1. Double-click `play-local.bat`.
2. Press **START FIGHT**.
3. Play together on the same keyboard:

### Player 1 — Nova

- `A` / `D`: move
- `W`: jump
- `F`: punch
- `G`: kick
- `H`: special attack

### Player 2 — Volt

- `Left Arrow` / `Right Arrow`: move
- `Up Arrow`: jump
- `J`: punch
- `K`: kick
- `L`: special attack

The game is best played in a wide browser window. Close the browser tab when finished.
