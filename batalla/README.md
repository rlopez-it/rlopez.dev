# Batalla de los libros

A flashcard game to help Daniel's team practice for the 3rd-grade Battle of the Books (Inter-American, contest on Thu Dec 10, 2026). It has 130 questions over 9 books, taken from the question sheet the school sent home.

It lives at `rlopez.dev/batalla/` and is meant to be added to an iPad's Home Screen from Safari (Share > Add to Home Screen).

## What it does

- **Team password.** The game is encrypted. The page served from GitHub Pages holds only ciphertext and an unlock screen, so nobody can read the questions or play without the team password. Once a device unlocks, it remembers the key in that browser's localStorage. "Cerrar con clave en este iPad" on the player screen makes the device forget it.
- **Players.** A "¿Quién juega?" screen allows up to 5 players on one device. Each player has a name, a color, and their own progress, points, medals and level.
- **Spaced repetition.** Missed cards come back in the same round. Known cards come back after 20 min, then 20 h, then 44 h, then 4 days. Rounds have 20 cards, and the daily goal is 4 rounds.
- **Rewards.** Points, streaks, a medal per book (bronze, silver, gold) and a 7-step "Camino a la Batalla" that ends at "¡Listo para la Batalla!". A countdown shows the days left to the contest.
- **Storage.** Progress stays in that device's browser (localStorage). It does **not** sync between iPads, and clearing Safari's website data erases it.
- **No network calls.** The page loads nothing from outside: no fonts, scripts or analytics.

## How it's built

The files in this folder are the only ones that get published:

| File | What it is |
| --- | --- |
| `index.html` | Generated. The unlock screen plus the encrypted game. |
| `README.md` | This file. |
| `.gitignore` | Keeps `build/`, `app.html` and `shell.html` out of local commits. |

The source is **kept outside this repository**, on Ruben's computer, in a `build/` folder. It must never be committed here, because `app.html` is the game unencrypted and would get around the password. The `.gitignore` in this folder blocks `build/`, `app.html` and `shell.html` as a safety net for local commits (it does not stop a browser upload on github.com, so check what you upload).

| `build/` file (not in this repo) | What it is |
| --- | --- |
| `app.html` | The full game in plain HTML (questions, styles, logic). |
| `shell.html` | The unlock screen template. `__PAYLOAD__` is replaced with the ciphertext. |
| `encriptar.mjs` | The build script (Node 18+, no dependencies). |

Encryption uses AES-GCM 256 with a key from PBKDF2-SHA256 (600,000 iterations, random 16-byte salt, random 12-byte IV), all through the Web Crypto API. A new salt and IV are made on every build.

## Update the questions

1. Open `build/app.html` and find `const B=[` near the start of the last `<script>`. Each book is `{"t": title, "a": author, "q": [questions...]}`.
2. Edit the questions there, keeping it valid JSON.
3. Re-encrypt (next section) and upload the new `index.html`.

A player's progress is tied to each question's position (book number and question number). Adding a question at the end of a book keeps everyone's progress. Inserting one in the middle shifts the questions after it.

## Set or change the password

```
cd build
node encriptar.mjs
```

Run this on your own computer, in the `build/` folder. The script asks for the password twice without showing it, then writes `../web/index.html`. Use `--salida path/to/index.html` to write somewhere else. It must be at least 6 characters, for example a word and two numbers. Upper and lower case count as the same letter, so kids can type it either way. The password is never saved in any file.

Without a computer: the same encryption runs in a private page on Ruben's Claude account ("Clave de la Batalla"). He types the password on his phone, the page encrypts the game there and saves only the encrypted `index.html`, which Claude then commits here. The password never leaves the phone.

After a password change, each iPad asks for the new password once. Players' progress is kept.

## Publish

Upload only the generated `index.html` (and this README if it changed) to the `batalla/` folder of this repo, then merge to `main`. GitHub Pages serves it at `rlopez.dev/batalla/`.

GitHub Pages is public: anyone can download `index.html`, but it holds only ciphertext and is unreadable without the team password. The password is never written in this repo, in a commit, an issue or a pull request.

## History

- Dec 7, 2026: folder added (README and `.gitignore`). `index.html` is added after Ruben encrypts the game with the team password he chose, on his phone.

A short, easy password is a light lock: it keeps casual visitors out, but someone determined could guess it offline. That is fine for a practice quiz; use a longer one for anything private.
