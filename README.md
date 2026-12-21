# Family birthday card

A shared birthday card with a love and family theme: a photo collage on a 3D cover, a pop-up inside, notes signed with each person's name, and an Encore shower of hearts.

- `index.html` is the whole card (markup, styles and script).
- `p1.jpg` to `p8.jpg` are the cover photos.

The card was built as a Claude artifact. Notes are saved through Claude's artifact storage (`claude.use("db")`), so signing and loading notes only work when the page runs inside Claude. Opened anywhere else, the card still opens and animates, but notes will not save.
