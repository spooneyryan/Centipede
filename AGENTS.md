# Agent instructions: Rustipede, the TypeScript port

Centipede, ported from the Rust original to TypeScript and rebuilt on
GameBase. [README.md](README.md) says what it does, how to run it, how it is
proved and how it deploys.

This file was started on 2026-12-07 to give an agent the way in. It does not
record a working agreement for this repository, because none is written
down here yet: how work is branched, committed and pushed is a question for
Ryan until one is.

## Built on GameBase, by path: read its guide for agents

`@ccllc/coop`, `@ccllc/arcade`, `@ccllc/studio` and the relay are GameBase's,
and this project takes them **by path** from a GameBase checkout beside it,
not from the package feed: `vite.config.ts` and `tsconfig.json` alias them
into `../../../GameBase/GameBase/packages`, and `server/Server.csproj`
references the relay's project. The README's *How it references GameBase*
says why.

GameBase has a guide written for an agent building on it, and nothing in
this file repeats it. With the checkout in place it is on disk, at
`../../../GameBase/GameBase/AGENTS.md`; the guide as of GameBase's latest
release is also at

<https://github.com/spooneyryan/GameBase-public/blob/main/AGENTS.md>

Read it before choosing, adding or working around a GameBase API. Section 1
is the map of the packages, section 2 is which piece to reach for when and
the rules behind that, and section 4 is the procedure for co-op, which this
game followed: `npm run check` is its step 10.

- The reference for each import is the package's own README, at
  `../../../GameBase/GameBase/packages/<package>/README.md`. Where a guide
  and a `.d.ts` disagree, the declaration is right.
- The aliases point at a live checkout, so GameBase can change underneath
  the game. After pulling GameBase, run `npm run check` and
  `npm run typecheck` here.
- Something missing or wrong in GameBase is changed in that checkout, under
  GameBase's own rules, and is never copied into this repository.

## Commands

Run each separately.

```
npm install
npm run check       # the determinism and netcode proof, headless in Node
npm run typecheck
npm run build
npm run relay       # serves dist/ and the relay on http://localhost:5190
npm run dev         # Vite on 5173, passes /ws/mp to 5190
```

Co-op is tried in two windows, not two tabs: a hidden tab sends the shared
pause.
