# Ikasgidak / Study guides

Static study pages published with GitHub Pages: https://endikafac.github.io/gorputz-hezkuntza/

| Folder | Subject |
|---|---|
| `atletismoa/` | Physical Education: athletics |
| `ingelesa/` | English: Unit 2 "At the safari park" |
| (soon) `inguru/` | Environment |

## Adding English vocabulary

Everything lives in `ingelesa/index.html`, in the `DATA` block at the top of the script:

- `SETS`: add `{id, title, unit, items:[{en, eu, es}]}`. Vocabulary, flashcards, dictation and quiz pick it up automatically.
- `ADJ` / `SENT`: grammar practice (comparatives and superlatives).
- `IDIOMS`: add `{id, en, eu, es, how:{eu, es}}`.

Push to `main` and the site updates in about a minute. Progress is stored only in each student's browser (localStorage).

## Adding a new subject

Create a new folder with its own `index.html` and add a link in the root `index.html`.
