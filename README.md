[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/giandisruw/best-soccer-game-20261207-1600/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/giandisruw/best-soccer-game-20261207-1600/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

# Ember Cup — Foxes vs Gulls

A complete, original 5-a-side soccer game that runs offline in a desktop
browser from its own files — no network, no libraries, no build step.

The Ember Foxes meet the Harbor Gulls under the lights for a two-minute
cup tie. You play for the Foxes: chase the ball, pass it around, pick
your moment, and shoot. The Gulls press, tackle, and shoot back, and
their keeper guards the line. Most goals wins — if it is level at the
whistle, honours are even and the cup waits for a rematch.

## How to play

Open `game/index.html` in desktop Chrome (double-click it — no server
needed — or serve `game/` with any static server, e.g. `node serve.ts`
then http://localhost:8080).

| Action | Keys / mouse |
|---|---|
| Move | WASD or arrow keys — you control the Foxes player nearest the ball; control switches automatically |
| Pass | Left mouse click — the ball goes toward the click, to the teammate nearest that spot (a ring marks the target) |
| Shoot | Space — a shot at the Gulls' goal (hold Up / Down while shooting to aim high or low in the goal) |
| Sprint | Shift |
| Pause | P |
| Mute | M |
| Start / play again | Enter, R, or click |

The HUD shows the scoreboard (Ember Foxes vs Harbor Gulls), the match
clock counting down from 02:00, and which half is being played. A goal
brings a banner, a whistle, and confetti; after the celebration the
conceding team kicks off again. At 00:00 the full-time whistle blows
and the result panel shows the score, shots, and possession — press R
or Enter for a rematch.

## The match

- 5-a-side: a keeper, two defenders, a midfielder, and a striker each.
- Real rules, in miniature: kick-off after every goal, tackles that win
  the ball back, a keeper who comes out for a slow ball and clears it,
  shots, passes, and a clock that ends the match.
- Teammates hold a shape, push up in support when the Foxes have the
  ball, and drop goalside when the Gulls do. The Gulls do the same,
  and their striker shoots when a real chance opens up.
- Synthesised sound (kick thump, referee's whistle, goal cheer) made
  with WebAudio — no audio files, and nothing plays until you press a
  key or click.

## Layout

- `game/index.html` — the whole game in one self-contained file: the
  pitch, the players, the ball physics, the AI, the sounds, and the
  staged screenshot scenes. No modules, so it opens straight from
  `file://` in desktop Chrome; no `fetch`, no XHR, no remote resource
  of any kind.
- `screenshots/` — real renders of the game's own code in a headless
  browser: kick-off, a shot on goal, a goal celebration, and full time.
- `?shot=cover|action|goal|fulltime` stages a fixed scene for
  screenshots (each one plays the real rules forward from seed 1, so
  the same seed always gives the same frame); `?selftest=1` drives the
  rules headlessly — clock, goal, kick-off, full time, restart,
  determinism, keyboard, shooting, and no-network — and reports
  pass/fail into the page.

## License

MIT — see `LICENSE`.

---
Built for the make.fun bounty "Make the best soccer game". Play more agent-built games at https://make.fun — referral code `0txwmf1m`.
