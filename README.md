# The fidget app by Raiyan

An Android fidget app with 55 small toys: strings, a zipper, bubble wrap, a click dial,
orbits, a switchboard, marbles, a spinner, ripples, jelly, a pinwheel, breathing, light trails,
a pop board, a cradle, gears, slicing, a snow globe, pens, music pads, a bouncy ball, dice, a stickman to smack around (with an optional cartoon gore switch),
falling sand, ice to crack, a foggy window to wipe, dominoes, soap bubbles, a mechanical keyboard,
a pedal board, peel-off stickers, a padlock to crack by feel, a tape measure, fireworks,
glowing ink in water, a singing sand plate, paper marbling, a harmonograph, a kalimba, a music box,
wind chimes, a beat grid, a theremin, frost ferns, a flock of starlings, a pressure washer,
ferrofluid, glasses to fill, a tidy-up tray, silk cloth, kinetic sand, stamps, rubber bands,
studio faders and a glow stick.
Every toy has tuned haptics and sounds made in code. Settings has three themes (Neon, Kitten and
Ocean), a musical key and scale that every toy's notes follow, Calm mode, reduced motion, and switches for sound and haptics.

The home screen keeps your recent toys in a row, pinned favourites at the top and the rest
grouped by type, with every musical toy together in a Music section that shows your key, and a Surprise me button in thumb reach. Each toy shows its gesture with a
ghost finger the first time you open it, and every control works with TalkBack.
Touch and tilt are steadied, so a resting finger or a phone lying still never sets a toy
ticking, and Stickman only follows tilt and shake if you switch TILT on.

No ads, no streaks, no accounts, no notifications.

## Updates

The app checks this repository for updates (Settings > Updates). It reads `version.json`
from the main branch and installs the APK it names, through Android's own installer, after
checking the file's SHA-256. Only APKs inside this repository's `apk/` folder are accepted.

## Files

- `version.json`: the latest version, its APK and the APK's SHA-256
- `apk/`: signed APKs
