# The Ludic Oracle

An oracle of experimental game ideas. Approach the temple, answer the Oracle's three
questions, lay an offering on the altar, strike the gong, and fall into a trance: the Oracle
answers with a vision of a game no one has made yet.

The Oracle speaks for Shigeru Miyamoto, and honors his sacred number. It only opens on days
of the month divisible by three. On other days it is silent, though a generous enough
tribute may stir it anyway (a stingy or nonsensical one will be scorned).

Every vision is assembled from a generative grammar. Your answers and your offering nudge the
odds toward certain themes without deciding the outcome, so no two visions are alike. A vision
can be shared by link; the link carries the vision itself, not just the page.

**Consult it:** [modes.io/interactive/ludic-oracle](https://modes.io/interactive/ludic-oracle/)
or [wmodes.github.io/ludic-oracle](https://wmodes.github.io/ludic-oracle/).

## How it is built

A single static page with no build step: serve the folder and open `index.html`.

- `js/ludic-oracle.js`: the journey. Every speech, choice and destination is one entry in
  a dialogue table, plus the day-of-the-month rule and the tribute judgment.
- `js/grammar.js`: the grammar that writes the visions.
- `js/grammar-weighter.js`: tilts the grammar toward themes drawn from the seeker's answers
  and offering.
- `js/offerings.js`: the offerings, each with the Oracle's judgment and its keywords.
- `js/answers.js`: what each answer to the three questions leans the vision toward.
- `js/seeded-random.js`: repeatable randomness, so a shared link reproduces its vision.
- `js/tracery.js`: a vendored copy of tracery-improved, so the Oracle stands alone.

### Checking the grammar

    node tools/check-grammar.js

This runs the grammar thousands of times and checks that nothing reads as careless (wrong
articles, leftover `#symbols#`) and that the system stays emergent: pieces drawn
independently, every core equally likely, no two visions alike. It has no dependencies and
exits 1 if anything fails.

## Design sources

`design/` holds the layered Photoshop sources for the artwork in `img/`:

- `sundial.psd`, the source for `img/sundial.png`.
- `temple-of-the-oracle.psd`, the source for `img/temple-of-the-oracle.jpg`. At 112 MB
  it is over GitHub's file limit, so it is not in this repo; the master copy is in Google
  Drive at `Creative Projects/Ludic Oracle/Graphic Design/`.

## Where it is published

This repo is a piece on the [modes.io interactive shelf](https://github.com/wmodes/interactive),
served at `https://modes.io/interactive/ludic-oracle/`. The shelf pins a release tag of this
repo; to publish a change, tag a new release here and move the shelf to it.

It began as an experiment in [webexperiments](https://github.com/wmodes/webexperiments); its
history there is carried over into this repo.

## License

[MIT](LICENSE), by Wes Modes. The vendored Tracery code in `js/tracery.js` is under the
Apache License 2.0; see [js/tracery-LICENSE.md](js/tracery-LICENSE.md).
