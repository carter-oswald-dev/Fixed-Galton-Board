# Fixed Galton Board

A Galton board that doesn't land at random: every tile falls into place as part of your picture.

## How it works

A bit of sleight of hand. The physics was simulated once, ahead of time: tiles pour through the pegs and settle into the slots. Then your image is painted onto where each tile finished, the run is rewound, and the exact same fall plays again from the start, so the "random" tumble always lands as your picture.

### 1 · Bake once

A Box2D run, done offline. A sliding slot gate meters each hopper, and a level sensor closes it while tiles are waiting on the tray. Slots only 6% wider than a tile force every tile flat. The brush steps one slot at a time, then lifts and returns over leftovers until every column is full. Spare tiles (about 4%) are removed from the bake afterwards.

### 2 · Colour by final spot

On the last frame, each tile's slot gives its pixel column and its place in the stack gives its row.

### 3 · Replay

Each tile's path is stored as a few keyframes, only where its motion bends, so 12,288 tiles fit in a few megabytes. Played backward, the picture explodes back into the hoppers. Swapping the picture skips the physics.
