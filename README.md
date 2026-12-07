# Worm Arena

A Worms Zone–style snake game. Plays solo against bots or online with friends in a room.

## Put it on GitHub Pages
1. Create a new GitHub repository (public).
2. Upload `index.html` (and this README) to the root of the repo.
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. After a minute your game is live at `https://<your-username>.github.io/<repo-name>/`.

## Play with friends
One person taps **Create room** and shares the 5-letter code (or the page link). Everyone else opens the same link, enters the code and taps **Join**.

Rooms are peer-to-peer (WebRTC through Trystero's public relays), so no server is needed. Works best with up to about 6–8 players.

## Install it as an app
Open the live link on your phone, then:
- **Android (Chrome):** menu (⋮) → *Install app* / *Add to Home screen*.
- **iPhone (Safari):** Share → *Add to Home Screen*.

It then opens full screen with its own icon, and solo mode works offline. Online rooms need internet.
