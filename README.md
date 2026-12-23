# Universe

An open source simulation of the whole universe, from planets to galaxies, as one Rust library that runs natively and in the browser.

**Status:** just started. Nothing here is usable yet. This page is the plan.

## Why

People keep rebuilding the same things: orbits, star positions, seeded galaxies, coordinates that don't fall apart at large distances. Now their AI agents rebuild them too, and everyone pays for the same work again.

So let's build it once, together. The universe splits naturally into pieces: a moon, a star catalogue, a type of galaxy, a faster gravity solver. If enough people each point an agent at one piece, and every piece is checked against real measurements, this can grow into something none of us could make alone.

What you get is the part underneath. You ask it what is out there, where it is and when, and you build whatever you like on top: a website, a game, a film, a lesson.

## Principles

1. **Real first.** Measured data is used wherever it exists. Generated objects fill the gaps, and every object says which kind it is.
2. **Same seed, same universe.** A star is in the same place on a phone, on a server and in a browser, down to the last bit.
3. **Precise everywhere.** An ordinary 64-bit number can only place things to the nearest 70 billion metres at the edge of the observable universe. Positions here stay accurate to under a micrometre at any distance.
4. **Everything has a source.** Each dataset and constant records where it came from and what its licence allows.
5. **True scale.** The engine reports real sizes and distances. Any exaggeration belongs to the app drawing them.
6. **No drawing.** The engine has no renderer, so it works with three.js, wgpu, Unreal or none of them.
7. **Calculate when you can, step when you must.** Orbits are worked out directly for any date, so jumping a thousand years is instant. Step-by-step simulation is for when things pull on each other.

## Structure

Each layer is its own crate, and may only use the ones listed beside it. A wrong dependency should fail the build.

| Crate | Owns | Uses |
| --- | --- | --- |
| `core` | Space, time, units, seeds, permanent IDs, and the traits the rest plug into | nothing |
| `physics` | Orbits, gravity, integrators | `core` |
| `sources` | Where things are: real catalogues and generated objects | `core`, `physics` |
| `engine` | Questions about a universe, and simulations of what happens in it | `core`, `physics` |
| `universe` | The public library, and the one place everything is wired together | all of the above |
| `wasm` | Browser bindings | `universe` |

New data, a better orbit model or a faster gravity solver should each arrive as a new implementation of an existing trait, with no edits to the engine.

## Plan

The first three steps happen in order, because everything else stands on them. After that the project opens up and the areas can all move at once.

### 1. Foundation
Positions, time, units, seeds, IDs, and the build and test setup.

**Done when** the same tests pass natively and as WebAssembly, with identical results.

### 2. The solar system
The Sun and planets from NASA JPL's published orbits, plus gravity between them. This is the worked example every later contribution can copy.

**Done when** planet positions match NASA's Horizons service within the error JPL states for those orbits, and a simulated year keeps its total energy steady.

### 3. Something to fly through
A small JavaScript package and a page where anyone can explore the solar system.

**Done when** the page runs from a link, and flying between planets shows no shaking or jumping.

### 4. Open the doors
A contributor guide, instructions for AI agents, and a list of small tasks that each come with their own check. Then these areas, in any order:

| Area | Done when |
| --- | --- |
| Milky Way | One seed gives the same stars on every platform, and the number near the Sun matches surveys |
| Real stars | Catalogue stars replace generated ones, and keep the same ID when the catalogue grows |
| Moons, asteroids and comets | Positions match Horizons within a stated error |
| Planets around other stars | Proxima Centauri and other known systems return their real planets, and the rest are generated |
| Other galaxies | Nearby galaxies sit at their measured distances, with stars generated inside them |
| Expanding space | Distances and light travel times match published cosmology tables |
| Faster gravity | A much larger number of bodies runs in the same time, with a stated error |

### 5. First real use
A live project runs on it. [3D Solar System](https://3dsolarsystem.online) is the first candidate, replacing its own generated star systems.

**Done when** it is live and the site is simpler or better for it.

## Out of scope

A game, a finished viewer app, or a general game engine. Those can be built on top.

## Contributing

Bring your agent. Code written with AI is welcome here, and the project is set up for it: small areas, clear edges, and checks that run on their own.

The same rules apply to everyone:

- **One area per pull request**, so it can be reviewed in one sitting.
- **Every number needs a source a reviewer can open.** AI is good at inventing believable constants, so an unsourced number is treated as wrong.
- **The checks decide.** A contribution brings a test against real measurements where they exist, and it has to pass on every platform.
- **You own what you submit.** Read it and understand it before you open the pull request.

Code contributions open at step 4, once the foundation stops moving. Until then, issues are open for ideas, corrections and good open data sources.

## Licence

MIT. The licence file lands with step 1. Datasets keep their own licences, listed beside each one.
