# The Legend of Zelda: Ocarina of Time 3D Co-op Kit

## Overview

A cooperative multiplayer kit for The Legend of Zelda: Ocarina of Time 3D (Nintendo 3DS) that enables 2 to 4 players to 2-4 players explore Hyrule together. The kit provides an original session adapter for coordinating party membership, item sharing, dungeon progress, time coordination, and player lifecycle.

## Requirements

- The Legend of Zelda: Ocarina of Time 3D USA v1.0 ROM (player-owned, not included)
- A Nintendo 3DS emulator or port with multiplayer support
- Node.js 24.10 or later for running tests and kit checks
- A local network or VPN for multiplayer sessions

## Setup

1. Clone this repository and navigate into the kit directory.
2. Install Node.js 24.10 or later if not already present.
3. Run `node --test` to verify the session adapter tests pass.
4. Run `node tools/check-kit.mjs` to validate the kit structure.
5. Install your chosen emulator or port separately following its own documentation.

## Play

1. One player starts a host session.
2. Other players join using the host address.
3. Up to 4 players can be in a party at once.
4. If the host disconnects, the first remaining player is promoted to host.
5. Players who disconnect and reconnect can rejoin the session.

## Troubleshooting

- If a player cannot join, verify the session is active and the party has not reached capacity.
- If tests fail, confirm you are running Node.js 24.10 or later.
- For emulator-specific issues, consult your emulator's documentation.
