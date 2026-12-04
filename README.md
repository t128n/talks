# talks

Workshops and talks, one folder per edition. Slides come from [`t128n/slides`](https://github.com/t128n/slides) over jsDelivr, so there is no build step.

Published: <https://t128n.github.io/talks/> — the index lists every edition, each deck at `/<edition>/slides/`.

## Quick start

```sh
open beyond-autocomplete/slides/index.html
```

Or serve a folder with any static server if a deck needs to fetch local assets:

```sh
npx serve beyond-autocomplete/slides
```

Keys: `→` next, `o` overview, `t` light/dark, `f` fullscreen, `Esc` exit overview.

## Editions

| Folder | Title | Status |
| :--- | :--- | :--- |
| `beyond-autocomplete/` | Beyond Autocomplete | in preparation |

## Layout

```text
<edition>/
  slides/       the deck: index.html, loading t128n/slides
  exercises/    exercise cards, one file per day
  assets/       screenshots, borrowed charts, licensed images
  references/   source notes, raw/ for the unedited input
```

Held-out tests and scoring sheets never go into a public repo: once the room can read them, the labs they score are worthless.

## Adding an edition

1. Copy `beyond-autocomplete/` to `<new-edition>/`.
2. Retitle `slides/index.html` and the edition README.
3. Add the row to the table above.
