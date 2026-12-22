# Where to eat? 🍀

A gacha machine that picks a restaurant in Surabaya, Indonesia for you. Rotate the dial, watch a capsule open, and go eat.

## The pain point

"Where do you want to eat?" "Anything." "Okay, sushi?" "Hmm, not that."
Deciding where to eat can take longer than it should:

- **Too many options.** Scrolling maps and social feeds adds choices without making the decision.
- **Nobody wants to choose.** In a group, picking means being blamed if it's bad.
- **Saved places get forgotten.** Favorites pile up in screenshots and bookmarks.
- **Dead ends.** You agree on a place, then find out it's closed.

Assuming you spend 30 minutes deciding where to eat, 2x–3x a week...
That's 52–78 hours a year spent answering that one question?!
There has to be a better way!

## The solution

Let the machine decide. It draws from a curated list, skips places that are closed, and makes the reveal fun enough that people accept the answer.

## A product decision worth sharing

My first version had preference filters, group rooms, voting and a restaurant manager. It asked people to make many choices in order to make one choice. I cut all of it. Now there is one action: rotate the dial.

## Features

- 3D capsule machine with a draggable dial (a tap works too)
- Random capsule colors and an animated opening
- Pop-up reveal with sparkles, photo, price range, area and directions
- Only suggests places open for at least 30 more minutes (Surabaya time)
- Avoids your last six picks when other places are open
- Synthesized music and sound effects, with a mute button
- Mobile-first, single page, no sign-up or backend

## Built with

HTML, CSS and JavaScript in one file, [three.js](https://threejs.org/) r128 for the machine and the Web Audio API for sound.

## Run it

Download `index.html` and open it in a browser. It needs an internet connection to load three.js.

To host it, add `index.html` to your repository and turn on GitHub Pages under **Settings → Pages**.

## Add a restaurant

Add a row to the `POOL` array in `index.html`:

```js
// name, photo key, cuisine, description, price, area, opens, closes, maps link, emoji
['My Place', '', 'Thai / Casual', 'Great tom yum.', 'Rp 50k–75k / person',
 'Gubeng', 11, 22, 'https://maps.google.com/...', '🍲'],
```

Hours use a 24-hour clock, so `21.5` means 21:30. Leave the photo key empty to show the emoji.

## Limitations

- Restaurant hours and prices were collected in December 2026 and don't update on their own.
- Holidays and temporary closures aren't tracked.
- Some prices are not listed yet.

## Ideas for next

- Optional area or budget filter for people who want one
- A shared link so friends see the same pick
- Automatic hours updates

## Credits

- Restaurant information: Google Maps and public listings
- Fonts: DK Jambo by David Kerkhoff (Hanoded Fonts) and Baby Doll by Denise Bentulan, both used here for personal, non-commercial purposes
- Restaurant photos belong to their respective owners

Made by Fonda Irena Santoso.
