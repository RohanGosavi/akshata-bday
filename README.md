# Family birthday card

A shared birthday card with a love and family theme: a photo collage on a 3D cover, a pop-up inside, notes signed with each person's name, and an Encore shower of hearts.

- `index.html` is the whole card (markup, styles and script).
- `p1.jpg` to `p8.jpg` are the cover photos.

Notes are stored in a Firebase project (`akshata-bday`) using Firestore, with anonymous sign-in so each phone can edit or remove only its own note. The Firebase settings near the bottom of `index.html` are public identifiers, not secrets; access is controlled by the Firestore rules in the Firebase console.
