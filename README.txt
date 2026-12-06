THE LAST ROOM — PWA Escape Game

FILES
- index.html             Game UI, puzzles and interactions
- manifest.webmanifest   PWA install metadata
- sw.js                  Offline cache service worker
- icon.svg               App icon

HOW TO PLAY
Inspect the desk, painting and bookshelf. Each reveals one digit clue.
Desk: triangle corners = 3
Painting: vowels in BLUE = 2
Bookshelf: letters in KEY = 3
Click the door and enter 323.

FREE HOSTING WITH GITHUB PAGES
1. Create a PUBLIC GitHub repository, e.g. the-last-room.
2. Upload all four files directly into the repository root (not inside a nested folder).
3. Commit the files to the main branch.
4. Open Settings > Pages.
5. Under Build and deployment choose "Deploy from a branch".
6. Select branch "main" and folder "/ (root)", then Save.
7. Wait for GitHub Pages to publish. Your link will look like:
   https://YOUR-USERNAME.github.io/the-last-room/

INSTALL
Android Chrome: open the HTTPS URL > browser menu > Install app or Add to Home screen.
iPhone Safari: open URL > Share > Add to Home Screen.
Desktop Chrome/Edge: use the install icon in the address bar or browser menu.
Install prompts vary by browser. The game also works as a normal website.

PWA REQUIREMENTS
Service worker registration and installation require HTTPS (GitHub Pages provides HTTPS)
or localhost. Open index.html directly for a basic local preview, but installation/offline
caching will not be available from a file:// URL.

PRIVACY
No login, tracking, microphone, camera, contacts, or personal information required.
