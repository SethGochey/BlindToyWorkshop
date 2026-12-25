# Blind Toy Workshop

A pass-the-device party game for 2 to 8 players. You're elves on Santa's night shift, building toys in slices from top to bottom. Each elf draws one slice while seeing only a thin strip of the slice above, so nobody sees the whole toy until the reveal.

## Play

Open `index.html` in a browser. It's a single file with no build step and no dependencies.

## How it works

- Pick the number of toys, slices per toy (3 to 5), and an optional timer per slice.
- Built for a tablet with a stylus: pen pressure sets line weight and palm touches are ignored.
- A "pass the device" screen between turns keeps drawings hidden.
- Optional misprinted blueprints mode gives some elves the work order for the wrong toy, revealed at the end.
- At the end, each toy is unwrapped and the group votes to load it on the sleigh or send it to the scrap bin.

Everything runs locally in one browser. Online multiplayer would need a server to sync turns between devices.
