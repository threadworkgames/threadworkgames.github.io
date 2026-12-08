# ThreadWork Games website (GitHub Pages)
Upload the CONTENTS of this folder to the repo `threadworkgames/threadworkgames.github.io` (root).
- https://threadworkgames.github.io/ (home)
- https://threadworkgames.github.io/raise-the-dragon/privacy-policy/ (Play Console + OAuth privacy link)
- https://threadworkgames.github.io/app-ads.txt (AdMob; check the line in AdMob → Apps → View all apps → app-ads.txt)
Privacy page is generated from android/store/privacy-policy.txt — change both together (and Data safety).

Structure (one folder per game, never rename a game folder – Play Console links to it):
- `/` home: square icon + name card for every game
- `/<game>/` game page: icon, Play button (class `btn off` until live → remove `off`), Privacy Policy button
- `/<game>/privacy-policy/` the policy linked in Play Console
- New game: copy the raise-the-dragon folder, change texts + icon.png (256 px), add a card on the home page.
