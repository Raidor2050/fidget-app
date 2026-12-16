# The fidget app by Raiyan

An Android fidget app with 86 small toys: strings, a zipper, bubble wrap, a click dial,
a switchboard, marbles, a spinner, jelly, breathing, a pop board, a cradle, slicing, a snow globe,
pens, a bouncy ball, dice, a stickman to smack around (with an optional cartoon gore switch),
ice to crack, dominoes, soap bubbles, a mechanical keyboard, a pedal board, peel-off stickers,
a padlock to crack by feel, a tape measure, fireworks, glowing ink in water, a singing sand plate,
paper marbling, a harmonograph, a kalimba, a music box, wind chimes, a beat grid, a theremin,
frost ferns, a flock of starlings, a pressure washer, ferrofluid, glasses to fill, a tidy-up tray,
silk cloth, kinetic sand, stamps, a glow stick, a lava lamp, a paint mixer, colour sorting,
ring stacking, magnet tiles, a laser harp, a handpan, drawings that sing, slime trails, growing coral,
an abacus, popcorn, a chaos pendulum, a powder box, a kaleidoscope, velcro, pin art, a bead curtain,
tuning forks, crumpled paper, constellations, honeycomb, a rainy window, a Galton board,
a wind-up critter, a hydraulic press, a geode to crack, a swelling chord, stone skipping,
a spirit level, velvet, knitting, a card riffle, orange peeling, cookie cutters, origami,
a pottery wheel, flip dots, a slinky, a split-flap board and a zen sand garden.
Every toy has tuned haptics and sounds made in code. Settings has three themes (Neon, Kitten and
Ocean), a musical key and scale that every toy's notes follow, Calm mode, reduced motion, and switches for sound and haptics.

The home screen keeps your recent toys in a row, pinned favourites at the top and the rest
grouped by type, with every musical toy together in a Music section that shows your key, and a Surprise me button in thumb reach. A toy opened by Surprise me has a Next button at the top right that jumps to another. Each toy shows its gesture with a
ghost finger the first time you open it, its instructions sit under the top row and fade once you start playing, and every control works with TalkBack.
Touch and tilt are steadied, so a resting finger or a phone lying still never sets a toy
ticking, and Stickman only follows tilt and shake if you switch TILT on.

No ads, no streaks, no accounts, no notifications.

## Ideas and credits

Every toy is our own code. No code was copied from other projects. A few toys rebuild published ideas:

- Slime Trails: Physarum transport networks (Jeff Jones, Artificial Life, 2010)
- Coral Bloom: Gray-Scott reaction-diffusion (Pearson, Science, 1993; Karl Sims' tutorial)
- Sketch Song: drawing shapes that sing, after Chrome Music Lab's Kandinsky (Apache 2.0; idea only)
- Powder Box: falling-sand toys like Sandspiel and The Powder Toy (idea only)
- Chaos Pendulum: the classic double pendulum, with our own physics
- Origami, Pottery Wheel, Flip Dots, Slinky, Split-Flap Board and Zen Sand Garden copy real objects, not other apps: paper folding, a potter's wheel, flip-disc bus signs, the falling-slinky effect, station departure boards and raked rock gardens
- Galton Board, Geode, Swell and the other 2.2 toys follow our own research notes on what makes a fidget satisfying: a payoff you can see coming, sound and touch that land on the same frame, and slow, even strokes that feel best

## Updates

The app checks this repository for updates (Settings > Updates). It reads `version.json`
from the main branch and installs the APK it names, through Android's own installer, after
checking the file's SHA-256. Only APKs inside this repository's `apk/` folder are accepted.

## Files

- `version.json`: the latest version, its APK and the APK's SHA-256
- `apk/`: signed APKs
