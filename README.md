# Ikasgidak / Study guides

Static study pages published with GitHub Pages: https://endikafac.github.io/gorputz-hezkuntza/

| Folder | Subject |
|---|---|
| `atletismoa/` | Physical Education: athletics |
| `ingelesa/` | English: Unit 2 "At the safari park" |
| `irakurmena/` | Reading comprehension (EU / ES / simple EN), random texts with questions |
| (soon) `inguru/` | Environment |

## Adding English vocabulary

Everything lives in `ingelesa/index.html`, in the `DATA` block at the top of the script:

- `SETS`: add `{id, title, unit, items:[{en, eu, es}]}`. Vocabulary, flashcards, dictation and quiz pick it up automatically.
- `ADJ` / `SENT`: grammar practice (comparatives and superlatives).
- `IDIOMS`: add `{id, en, eu, es, how:{eu, es}}`.

Push to `main` and the site updates in about a minute. Progress is stored only in each student's browser (localStorage).

## Adding a new subject

Create a new folder with its own `index.html` and add a link in the root `index.html`.

## Evaluations

Each subject groups content by term (`ev:1`, `ev:2`, `ev:3`). In `ingelesa/` set `ev` on every set and idiom; the selector in the top bar filters everything.

## Reading texts

Add a file `irakurmena/texts-x.js` (same shape as `texts-a.js`) and a `<script>` line in `irakurmena/index.html`. Each text has `eu`, `es`, `en` versions with 5 questions each.

## Audio

`tools/audio/gen-new.mjs ingles|texts` writes mp3 files (Edge neural voices if the network allows WebSocket, otherwise Google TTS). Commit the generated `audio/` folders. Pages fall back to the browser voice when an mp3 is missing.
