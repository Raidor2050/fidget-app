# The fidget app by Raiyan

An Android fidget app with 134 small toys: strings, a zipper, bubble wrap, a click dial,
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
A Sacred geometry and cymatics section adds 20 more: the Flower of Life, Metatron's Cube, a vesica piscis,
an endless golden spiral, a sunflower that finds the golden angle, nine interlocking triangles, the Platonic
solids, a spinning merkaba, Maurer roses, a torus of light, moiré rings, Faraday waves, a drum skin's hidden
shapes, a ripple tank, a harmonic scope, a singing bowl, a flame tube, a cymascope, a harmonic string and a
pendulum wave, with the sand plate and harmonograph moved in beside them.
A Particle physics and quantum section adds 16 more: a double slit that builds fringes one electron at a time,
a particle in a box with locked energy levels, an atom that glows in hydrogen's true colours, tunnelling through a wall,
a spin sorter, a qubit on its sphere, an entangled pair, a collider, a cloud chamber, quarks on a string that won't
let go, the photoelectric effect, an atom builder up to krypton, a half-life clock, the uncertainty principle,
Schrödinger's cat and a quantum walk.
Version 3.3 adds 12 more: a spinning coin that whirs faster and faster as it settles, a gear train whose marks line up
every fifth turn, a jar of fireflies that fall into step when you rest a finger on it, a plasma globe, a toaster that
pops, a gumball crank, a tally counter that rolls over, a typewriter that dings, a snowball to roll and stack into a
snowman, water drops that skate on a hot pan, cotton candy to stir up and a tear-off pad of kind notes.
Version 3.0 brings the Reel, a new home screen: every toy is a big animated card on an endless, fanned reel.
Swipe or fling through it, pull the glowing tab on the right edge and let go to slingshot up to 12 toys ahead,
swipe up or down to jump between sections, tap a section at the top, or slide along the scrub bar at the bottom.
As cards pass, they play short tunes in your key, a different one after each pause, and each landing ends a different way (a chord, a harp roll, a flick or a sparkle, now and then coming home to the root) with a squash,
a bloom of light and one firm click. The full grid of every toy is one tap away.
Every toy has tuned haptics and sounds made in code. Settings has three themes (Neon, Kitten and
Ocean), a musical key and scale that every toy's notes follow, Calm mode, reduced motion, and switches for sound and haptics.

The grid view keeps your recent toys in a row, pinned favourites at the top and the rest
grouped by type, with every musical toy together in a Music section that shows your key, the pattern and wave toys in a Sacred geometry and cymatics section, the physics toys in a Particle physics and quantum section, and a Surprise me button in thumb reach. A toy opened by Surprise me has a Next button at the top right that jumps to another. Each toy shows its gesture with a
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
- The sacred geometry and cymatics toys draw each pattern from its own maths: Chladni (1787) and Faraday (1831) for the shaken plates and dishes, Bessel modes for the drum, Rubens (1905) for the flame tube, Vogel (1979) for the sunflower, Maurer (1987) for the roses, and Hans Jenny's Cymatics (1967) for the cymascope
- The particle physics and quantum toys run the real rules: Young's double slit, the particle-in-a-box energies (n squared), the Rydberg formula for hydrogen's lines, tunnelling odds that fall off exponentially with the barrier, Stern and Gerlach's cos-squared split (1922), the Bloch sphere, Einstein's photoelectric threshold (1905), exponential decay, Heisenberg's trade-off and the Hadamard quantum walk. They are toys, not simulations to study from
- Galton Board, Geode, Swell and the other 2.2 toys follow our own research notes on what makes a fidget satisfying: a payoff you can see coming, sound and touch that land on the same frame, and slow, even strokes that feel best

## Updates

The app checks this repository for updates (Settings > Updates). It reads `version.json`
from the main branch and installs the APK it names, through Android's own installer, after
checking the file's SHA-256. Only APKs inside this repository's `apk/` folder are accepted.

## Files

- `version.json`: the latest version, its APK and the APK's SHA-256
- `apk/`: signed APKs
