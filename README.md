# Vinyl — a journal with a soundtrack

Vinyl is a single-file, browser-based journal for collecting memories alongside a soundtrack-inspired interface. Create and organize entries by mood, mark favorites, archive memories, and browse a listening-style queue.

## Run it

Open `reframe.html` in a modern browser. No build step or server is required. The page loads React, ReactDOM, Babel, Tailwind CSS, and fonts from public CDNs, so an internet connection is needed for the full styling and app runtime.

## Data

Entries and preferences are saved in the browser's `localStorage` on the device and browser where you use the app. They are not synced to Spotify or a server. Clearing browser site data can remove saved entries.

## Project files

- `reframe.html` — the complete app, styles, and UI logic.
- `README.md` — project and usage notes.
- `.gitignore` — common local/editor files excluded from Git.

## Git

This folder is initialized as a Git repository. To publish it, create an empty repository on your Git hosting service, then add its remote and push the current branch. For example:

```sh
git remote add origin <repository-url>
git push -u origin HEAD
```

