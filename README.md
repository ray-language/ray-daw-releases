<p align="center">
  <img src="brand/icon.svg" width="112" alt="RayDaw icon">
</p>

<h1 align="center">RayDaw</h1>

<p align="center"><b>A recording and mixing studio for macOS, written in <a href="https://github.com/ray-language/raylang">raylang</a>.</b></p>

RayDaw is a digital audio workstation in the spirit of Cubase: an arrange window with audio and
instrument tracks, a mixer with its own effects, a key editor, automation, and audio recording
from a microphone or an interface. It comes with synthesizers, two classic machines and recorded
instruments, and with **Compose**, a panel that writes parts in a style on your Mac. The audio engine,
the effects and the instruments are written in raylang; the interface is
[ray-elements](https://github.com/ray-language/elements).

<p align="center">
  <img src="screenshots/steps-0.13.png" alt="A salsa written by Compose: percussion, piano, brass, sax and bass tracks, the percussion's steps below and the Ray Percussion's panel beside them" width="900">
</p>

This repository holds the **published builds** and the files RayDaw downloads to update itself.
The source lives in a private repository.

## Install

On a Mac with Apple silicon:

```sh
curl -fsSL https://github.com/ray-language/ray-daw-releases/releases/latest/download/install.sh | sh
```

The script reads the release manifest, downloads the zip, checks its SHA-256 against the manifest
before unpacking anything, and puts `RayDaw.app` in `/Applications` (or in `~/Applications` when
`/Applications` is not writable). `RAYDAW_VERSION=0.2.0` installs that version instead of the
latest; `RAYDAW_DIR=<folder>` installs it somewhere else.

Without a terminal: download
[RayDaw.dmg](https://github.com/ray-language/ray-daw-releases/releases/latest/download/RayDaw.dmg),
open it and drag RayDaw to Applications. The disk image is signed and notarized too.

The app is signed with a Developer ID and notarized by Apple, so it opens without Gatekeeper
asking. The first time a track is armed, macOS asks for permission to use the microphone.

## What it has

**Instruments.** They are all built in. The recorded ones download their sounds the first time you choose
them, once: updates do not fetch them again.

| Instrument | What it is | Download | Recordings |
|---|---|---|---|
| Synth | subtractive synthesizer, 16 voices | – | – |
| Drums | synthesized kit; two recorded kits, Virtuosity and DRS | 42 and 27 MB | [Virtuosity Drums](https://github.com/sfzinstruments/virtuosity_drums) (CC0), [DRSKit](https://github.com/sfzinstruments/DrumGizmo.DRSKit) (CC BY 4.0) |
| Ray808 | the classic analog drum machine, with a step editor | in the app | Michael Fischer's 808 sample set |
| Ray303 | acid bass line synthesizer, with accents and slides | – | none: a port of [Open303](https://github.com/RobinSchmidt/Open303) (MIT) |
| Ray Grand | concert grand, 16 velocity layers | 237 MB | [Salamander Grand Piano](https://freepats.zenvoid.org/Piano/acoustic-grand-piano.html) by Alexander Holm (CC BY 3.0) |
| Ray Bass | three electric basses and a double bass | 11 to 29 MB each | [Karoryfer Samples](https://www.karoryfer.com) (CC0) |
| Ray Electric | three electric guitars, open and palm-muted, for the Amp insert | 24, 77 and 35 MB | [EG-IPT](https://zenodo.org/records/15205644) by Marco Fiorini, Nicolas Brochec, Joakim Borg and Riccardo Pasini (CC BY 4.0), [Black And Green Guitars](https://github.com/sfzinstruments/karoryfer.black-and-green-guitars) (CC0) |
| Ray Strings | string sections, and solo violin and cello | 139 MB, soloists 83 MB | [VSCO 2 CE](https://github.com/sgossner/VSCO-2-CE) and [Karoryfer and bigcat](https://github.com/sfzinstruments/karoryfer-bigcat.cello) (CC0) |
| Ray Brass | trumpets, trombones, horns and tuba | 66 MB | [VSCO 2 CE](https://github.com/sgossner/VSCO-2-CE) (CC0) |
| Ray Sax | alto, tenor, baritone and soprano, in two sets | 98 MB | [Weresax](https://github.com/sfzinstruments/karoryfer.weresax), [Bear Sax](https://github.com/sfzinstruments/karoryfer.bear-sax) and [VCSL](https://github.com/sgossner/VCSL) (CC0), [MTG Solo Saxophones](https://github.com/sfzinstruments/MTG.SoloSax) (CC BY 4.0) |
| Ray Percussion | 24 latin percussion sounds | 30 MB | [Virtuosity Drums](https://github.com/sfzinstruments/virtuosity_drums), [VCSL](https://github.com/sgossner/VCSL) and [World Percussion](https://github.com/freepats/world-percussion) (CC0) |

<p align="center">
  <img src="screenshots/mixer-0.13.png" alt="The mixer with the same salsa: Ray Percussion, Ray Grand, Ray Brass, Ray Sax and Ray Bass, their inserts, faders and meters" width="900">
</p>

**Compose** (⇧⌘K) writes drums, percussion, electric guitar, piano, bass, strings, brass and saxophones from your
chords, in 22 styles from metal to salsa, and can follow a track you already have. The drums and the melody come from a local model, the
[Anticipatory Music Transformer](https://huggingface.co/stanford-crfm/music-large-800k) (Apache 2.0), which the panel
downloads once (796 MB); nothing you compose leaves your computer.
Each style has a mix of its own, and a new song comes out at about −14 LUFS, the level of the streaming services.

**Effects.** Parametric EQ, compressor, limiter, delay, reverb, drive, a guitar amplifier, gain and a
spectrum analyzer, besides the Audio Unit and VST3 plug-ins you have.

**Sound packages.** RayDaw downloads them by itself; there is nothing to install by hand. Each is a release of this
repository, listed among the app's by date:

| Instrument | Packages |
|---|---|
| Drums | [Virtuosity](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-kit-virtuosity-1), [DRS](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-kit-drs-1) |
| Ray Grand | [Ray Grand](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-grand-1) |
| Ray Bass | [Darkblack](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-bass-darkblack-1), [Growlybass](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-bass-growlybass-1), [Meatbass](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-bass-meatbass-1), [Swagbass](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-bass-swagbass-1) |
| Ray Electric | [Solid](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-electric-solid-1), [Green](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-electric-green-1), [Black](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-electric-black-1) |
| Ray Strings | [Sections](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-strings-1), [Soloists](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-strings-solo-1) |
| Ray Brass, Ray Sax, Ray Percussion | [Brass](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-brass-1), [Sax](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-sax-1), [Percussion](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-perc-1) |
| Compose | [the model](https://github.com/ray-language/ray-daw-releases/releases/tag/ray-composer-1) |

**Not yet:** hardware MIDI, time stretching and pitch shifting; Compose writes in 4/4 only.

What each version brought is under [Versions](#versions).

## Updates

RayDaw looks for a newer version once a day and only speaks up when there is one: a notice offers
**Install and Relaunch**, **What's new** and **Later**. *RayDaw › Check for Updates…* (or the
button on the start page) looks right away. Nothing is installed without your click; with unsaved
changes it asks first.

An update is installed only when the manifest's Ed25519 signature matches the key built into the
app and the zip's size and SHA-256 match the manifest. From a terminal:

```sh
/Applications/RayDaw.app/Contents/MacOS/RayDaw --self-update
```

## Plug-ins

RayDaw also plays the Audio Unit and VST3 plug-ins installed on the Mac, as effects (*+ Insert*) and as
instruments (an instrument track's instrument selector). It ships none of its own; any plug-in
built for Apple silicon (`arm64` or universal) will do. It looks for them in:

| Format | For you (no password) | For every user |
|---|---|---|
| Audio Unit (`.component`) | `~/Library/Audio/Plug-Ins/Components` | `/Library/Audio/Plug-Ins/Components` |
| VST3 (`.vst3`) | `~/Library/Audio/Plug-Ins/VST3` | `/Library/Audio/Plug-Ins/VST3` |

**Installing one.** Use the plug-in's installer, or, when it offers a zip or disk image, copy the
`.component` or `.vst3` bundle into the folder for you (create `~/Library/Audio/Plug-Ins/VST3` if
it is missing). Restart RayDaw: it reads the list once per session. Third-party Audio Units run in
a process of their own, so one that crashes does not take RayDaw down; VST3 plug-ins run inside
RayDaw.

**Checking it.** This loads every plug-in (or those whose name, vendor or id contains the filter)
the way RayDaw does, runs two seconds of signal through it and prints one line each: `ok`, or what
went wrong.

```sh
/Applications/RayDaw.app/Contents/MacOS/RayDaw --check-plugins surge
```

**Removing one.** Delete its bundle from the folder it was copied to (only that bundle: other apps
keep theirs there too), or run the uninstaller it came with, and restart RayDaw. A project that
used it still opens: its slot passes the signal through and says the plug-in is missing, and its
settings are kept for when it is back.

**Free plug-ins to try.** RayDaw's plug-in support was tested with these; each one's release has a
macOS download whose bundles can be copied as above.

| Plug-in | Kind | Formats | License |
|---|---|---|---|
| [Surge XT](https://github.com/surge-synthesizer/releases-xt/releases) and Surge XT Effects | synthesizer; effects | AU, VST3 | GPL-3.0 |
| [Dexed](https://github.com/asb2m10/dexed/releases) | FM synthesizer | AU, VST3 | GPL-3.0 |
| [Airwindows Consolidated](https://github.com/baconpaul/airwin2rack/releases/tag/DAWPlugin) | hundreds of effects in one | AU, VST3 | MIT |
| [CHOWTapeModel](https://github.com/jatinchowdhury18/AnalogTapeModel/releases) | tape saturation | AU, VST3 | GPL-3.0 |
| [Dragonfly Reverb](https://github.com/michaelwillis/dragonfly-reverb/releases) (Hall, Room, Plate, Early Reflections) | reverbs | VST3 | GPL-3.0 |

Loading several Dragonfly reverbs prints `Class DGL_Pugl… is implemented in both` in the terminal:
they share code, and it is harmless. **Dragonfly Early Reflections hangs RayDaw when its editor is opened**
(a bug of the plug-in: Steinberg's own example host hangs the same way, and the other three
open fine; [its issue](https://github.com/michaelwillis/dragonfly-reverb/issues/169)); as an
insert it works, and its parameters can be automated from *+ Automation*. If it hangs RayDaw, force
RayDaw to quit (⌥⌘⎋): it kept a recovery copy of the unsaved changes, and it asks before opening
that editor again.

## Versions

### 0.15.0 · 30 December 2026

**Limiter**
- A new effect for the master, or any track: it raises the level and never lets a peak over the **Ceiling**. **Gain**, **Ceiling** and **Release**, with a gain reduction meter.

**Compose**
- Songs come out at about −14 LUFS, the level the streaming services play at: a song started with Compose has a Limiter on its master. In a project that already has something in it, or effects on its master, Compose leaves the master alone.
- Every style mixed again: more body in salsa, son, chachachá and cumbia; more air and lows in the styles that sounded dull, bossa and bolero above all; less sub and more body in trap, electro and acid; the horns further forward in funk and latin house; softer shakers and maracas.

**Ray Bass**
- Darkblack's notes fall on the beat: its pluck came about 25 ms late.

Songs you already have keep their mix.

Built with raylang 1.27.140.

### 0.14.0 · 30 December 2026

**Ray Electric: recorded electric guitars**
- A new instrument with three guitars: **Solid**, a solid body with two humbuckers and both pickups to choose from; **Green**, a bright hollow body; and **Black**, a rounder one.
- **Palm Mute**: never, always, or only on the soft notes, so one part can have both. **Take** plays the same part as a second guitarist would, with other recordings: two tracks, one to each side, sound like two players.
- They come straight from the pickups: add the Amp insert to the track.
- Each guitar is downloaded the first time you choose it (24 MB, 77 MB and 35 MB).

**Compose**
- Two new styles: **Metal**, a riff that the bass and the bass drum follow, with a guitar on each side (below 110 BPM it is the slow kind), and **Dream Pop**.
- An **electric guitar** in rock, pop, funk, disco, reggae and afrobeat, if you have downloaded theirs: Solid for rock, funk and afrobeat, Green for pop and disco, Black for reggae. Without it the piano has the chords.
- Every style has a mix of its own: levels, places between the speakers and echoes.
- Rock no longer starts with strings; you can still add them.

**Credits**: Solid is made from [EG-IPT](https://zenodo.org/records/15205644) by Marco Fiorini, Nicolas Brochec, Joakim Borg and Riccardo Pasini ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), cut, tuned, levelled and resampled; Green and Black from [Black And Green Guitars](https://github.com/sfzinstruments/karoryfer.black-and-green-guitars) by Karoryfer Samples (CC0).

Built with raylang 1.27.140.

### 0.13.0 · 29 December 2026

**Three recorded instruments**
- **Ray Percussion**: 24 sounds in six families: congas, bongos, timbales, bells, güiro, maracas, shakers and more.
- **Ray Brass**: trumpets (open and muted), trombones, horns and tuba, alone or as a full section, with one to four players a note, falls and swells.
- **Ray Sax**: alto, tenor and baritone from two different sets of players, or both together, and a soprano.
- Each downloads its recordings the first time you choose it (30 MB, 66 MB and 98 MB).

**Compose**
- Eight new styles led by the percussion: **Salsa**, **Son**, **Cha-cha-chá**, **Bolero**, **Cumbia**, **Samba**, **Afrobeat** and **Latin House**. In salsa, son and Latin house the piano plays a montuno with the clave.
- **Percussion**, **Brass** and **Sax** can be added to any style. The brass plays each style's riffs and the saxophones answer it.
- The piano's line keeps to the count and to the chords.

**Also**
- The instrument and key editors can be resized.
- The project has a name of its own, which you can change; the first save suggests it for the file.

**Credits**: recordings by Versilian Studios (VSCO 2 CE, VCSL), Virtuosity Drums, FreePats' World Percussion and Karoryfer Lecolds (all CC0), and the Music Technology Group of the Universitat Pompeu Fabra, edited by kinwie ([MTG Solo Saxophones](https://github.com/sfzinstruments/MTG.SoloSax), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

Built with raylang 1.27.140.

### 0.12.0 · 25 December 2026

**Compose on Ray808 and Ray303**
- **Drums on** chooses between the drum kit and Ray808, and **Bass on** between Ray Bass and Ray303, in any style.
- Three new styles made for the machines: **Acid House**, **Electro** and **Trap**. Ray808 plays with accents (and hi-hat rolls in Trap); in Acid House and Electro each take has its own Ray303 line, with accents, slides and a filter that opens.

**Solo violin and solo cello**
- Two soloists at the end of Section in the Ray Strings. They play one note at a time and slur the ones that touch; each long note grows and gives way, and the cello has a vibrato you can set.
- Recorded by [Versilian Studios](https://github.com/sgossner/VSCO-2-CE) (violin) and [Karoryfer Lecolds and bigcat instruments](https://github.com/sfzinstruments/karoryfer-bigcat.cello), played by Kamila Borowiak (cello), both CC0. The recordings (83 MB) are downloaded the first time you choose a soloist.
- The solo cello has no tremolo: it holds the note instead.

**Default volumes**
- Ray303 starts 5 dB lower and Ray808 4 dB higher. Songs you have already saved keep their volumes.

**Fixed:** in the Ray Strings, Legato now also slurs to a note you are still holding. Songs with overlapping legato notes can sound a little different.

Built with raylang 1.27.140.

### 0.11.0 · 24 December 2026

**Ray Strings: recorded string sections**
- A new instrument with **violins 1**, **violins 2**, **violas**, **cellos** and **basses**, or the whole **ensemble** across the keyboard. Recorded by [Versilian Studios](https://github.com/sgossner/VSCO-2-CE) (VSCO 2 Community Edition, CC0).
- Four articulations: sustained, tremolo, spiccato and pizzicato. Held notes last as long as you hold them.
- **Expression** is followed while a note sounds, from soft to loud: automate it (Inst: Expression) for crescendos inside a chord.
- Chords or legato, attack, release, stereo width and a room. The recordings (139 MB) are downloaded the first time you choose the instrument.

**Compose**
- It now writes **strings** too, from your chords: held under a violin line in rock, pop, house, bossa nova, reggae and ballad, spiccato in funk and disco, pizzicato in boom bap. They play with the Ray Strings if you have downloaded them, and with the synthesizer otherwise.
- **Fixed:** in takes longer than four bars, the drums could lose the beat from the fifth bar on.

**Faster:** the recorded instruments take less processor to play.

Built with raylang 1.27.140.

### 0.10.2 · 24 December 2026

**Key editor**
- The step view (Drums, Ray808 and Ray303) now takes the same gestures as the keys. A click on a hit selects it, instead of deleting it, and shows its velocity; dragging it moves it by steps and rows; ⇧-click adds to the selection and ⇧-drag from an empty cell selects a rectangle.
- To delete a hit: ⌥-click, double-click or ⌫. ⌥-drag deletes along the row.
- To accent a hit: ⌘-click (it was ⇧-click). Accented hits carry a **>** mark, and selected ones a white outline.
- In a chord, dragging a velocity bar changes the selected note. It used to take always the same note of the chord.
- The line with the selection's start, length, pitch and velocity no longer pushes the notes down when it appears. With nothing selected, it lists the editor's gestures.

Built with raylang 1.27.140.

### 0.10.1 · 24 December 2026

**Sample rate**
- When another app (GarageBand, for example) leaves your audio device at 44.1 kHz, RayDaw's status bar shows **48 kHz ⚠**. A click there now sets the device back to 48 kHz, so macOS stops converting the audio, which made monitoring about 20 ms later. It is the Mac's own setting, shared with every app.
- A device that cannot run at 48 kHz, such as the microphone of Bluetooth headphones, says which rates it takes.

**Dropouts**
- If the audio cuts out while the song plays or you monitor an input, the status bar counts it (**2 dropouts**). A larger audio buffer (menu Audio) avoids them; a click clears the count.

Built with raylang 1.27.140.

### 0.10.0 · 24 December 2026

**Compose: a panel that writes music with you**
- Open it with ⇧⌘K. Pick one of nine styles (rock, pop, funk, boom bap, house, disco, bossa nova, reggae, ballad), the chords and up to 16 bars, and it writes drums, piano and bass.
- **Takes:** the first one goes into the song as soon as it is ready, and a click changes it for another. **Keep** or **Discard** it; trying takes is a single step of Undo, and what you keep is ordinary notes you can edit.
- **Listen to:** it can follow a track you already have: it works out the chords and writes around it. **Freedom** goes from close to the style to more fills and a busier piano.
- **On your Mac:** the drums and the piano's melody come from a local model, the [Anticipatory Music Transformer](https://huggingface.co/stanford-crfm/music-large-800k) (Stanford CRFM, Apache 2.0). The panel downloads it once (796 MB); nothing you compose leaves your computer. The bass and the piano's chords are written from your chords by rules.
- For now it writes in 4/4 only, and not yet for the Ray808 or the Ray303.

**Ray Bass: four recorded basses**
- A new instrument with **Darkblack** (plucked electric bass, the default), **Growlybass** (a bright Jazz Bass), **Swagbass** (warm old flatwounds) and **Meatbass** (a 1958 double bass, pizzicato), all by [Karoryfer Samples](https://www.karoryfer.com), CC0.
- Three or four velocity layers and several takes of each note, one note at a time or chords, string noise, and a tone control. Each bass is downloaded the first time you choose it (11 to 29 MB). Compose uses them when they are installed.

**Amp: a guitar amplifier insert**
- Clean, crunch and lead sounds, with a tone stack, sag, a choice of cabinets, microphone position and spread, and a gate.

Built with raylang 1.27.139.

### 0.9.0 · 23 December 2026

**Recorded drum kits**
- The Drums have a new **Kit** choice: **Synth** (the synthesised kit, still the default, so your projects sound as before), **Virtuosity** or **DRS**.
  - **Virtuosity:** [Virtuosity Drums](https://github.com/sfzinstruments/virtuosity_drums) by Versilian Studios and Karoryfer Samples, CC0. A club or contemporary jazz kit with up to 36 velocity layers on the snare. It has two toms; the mid tom is the high one played lower.
  - **DRS:** the [DRSKit](https://github.com/sfzinstruments/DrumGizmo.DRSKit) by the DrumGizmo team, a DRS Drums kit, CC BY 4.0. A rock or pop kit with three toms, eight velocity layers and several takes per layer.
- **Playing:** each kit follows its own map: velocity layers, round robin (two equal hits in a row never repeat a recording), its velocity curves, a closed or pedal hi-hat that cuts the open one, and how many hits of a pad ring at once.
- **Room:** each hit's microphones come mixed into a close bus and a room bus, with the kit's own levels and pans. The new **Room** knob raises or lowers the room (all the way down turns it off). Tune, Decay, the group levels and Volume work on every kit.
- **Sound packages:** the recordings are not in the app. The first time you choose a kit, the Drums' editor offers to download it (42 MB Virtuosity, 27 MB DRS), and it stays installed for good. Until then, and for the clap (neither kit has one) or a pad with your own file, the pads play as before.
- **CPU:** a groove with cymbals takes about 5 % (Virtuosity) or 2 % (DRS) of a core.

Built with raylang 1.27.139.

### 0.8.0 · 23 December 2026

**Ray Grand, a new instrument**
- A sampled concert grand: the [Salamander Grand Piano V3](https://freepats.zenvoid.org/Piano/acoustic-grand-piano.html) by Alexander Holm, a Yamaha C5 recorded at 48 kHz, licensed CC BY 3.0.
- **Velocity:** 16 velocity layers.
- **Pedal:**
  - The sustain pedal lets the strings ring, and its own mechanical noise sounds when it goes down and up.
  - The top keys ring on as they have no dampers.
  - Releasing a key adds the string resonance and the hammer falling back.
- **Panel:** Pedal, Dynamics, Release, Resonance, Hammer, Pedal noise, Width, Tune and Volume, plus a button that plays a chord, so you hear what you turn. The pedal can be automated like any knob.
- **Sound package:** its recordings are a 237 MB package that is not in the app. The first time you add a Ray Grand, its panel offers to download it, and it stays installed for good: updates do not fetch it again. The package is checked (size and SHA-256) before it is used.
- **Memory and CPU:** the recordings stay compressed in memory and each voice decodes as it plays, so a piano takes about 240 MB of memory, not 1.2 GB.

**MIDI**
- Importing a MIDI file turns an acoustic piano channel, or one that uses the sustain pedal, into a Ray Grand, and its pedal (CC64) into automation. Exporting writes them back.

Built with raylang 1.27.139.

### 0.7.0 · 22 December 2026

**Ray303, a new instrument**
- A monophonic acid bass line synthesizer, in the spirit of the classic. Its voice is a port of [Open303](https://github.com/RobinSchmidt/Open303) by Robin Schmidt (MIT). It has a saw and square oscillator, the machine's four-pole filter, and an envelope that sweeps the cutoff. The knobs are the machine's: Tuning, Cutoff, Resonance, Env Mod, Decay, Accent and Waveform, plus Slide time and Volume.
- **Slide**: a note that starts while another one is still held glides to it without restarting the envelopes, and the same pitch ties. Playing legato on a keyboard slides too.
- **Accent**: velocity 127, as on the Ray808. An accented note is louder, with a shorter decay and an extra kick on the cutoff.
- Its editor groups the knobs as on the machine. The NOTE and ACCENT buttons play a note, so you hear what you turn.

**Bass steps**
- A Ray303 part opens in steps: a row per note from C0 to C3, with Accent and Slide rows that stay on top. Each step holds one note: click to put a row's note on the step, or click it again to take it off.
- Slide makes the note overlap the next one, and Accent sets it to 127.

**Drive**
- A new insert effect: a warm tanh overdrive, with Drive, Tone, Mix and Output.

**Ray808 template**
- The template's bass is now the Ray303. It plays an acid line through a Drive, with its cutoff opening and closing over the 4-bar cycle.

Built with raylang 1.27.134.

### 0.6.0 · 15 December 2026

**Monitoring**
- While a track monitors its input, the status bar shows how late you hear it (**Monitor ≈ N ms**, orange above 30 ms). Hover it to see where the time goes: the input device, its block, the wait in the channel, the audio buffer and the output device.
- The monitored input is heard sooner. The input switches to small blocks while monitoring. Input that waits in the channel no longer piles up over time. With an audio buffer of 10 ms or less, the engine works in smaller blocks.
- A warning (**48 kHz ⚠** in orange) when the output or the input in use does not run at 48 kHz. Another app, such as GarageBand, can change that, and the conversion makes monitoring about 20 ms later. Set them back to 48 kHz in Audio MIDI Setup.

**Ray808**
- Tone, Decay and Snappy now blend the two recordings on either side of the knob, so they move smoothly (Decay used to jump between 37 % and 38 %).
- Every strip has a **Pan** knob, so the kit can be spread across the stereo field. Existing projects stay centred.

**Faster**
- Play, Stop and Locate answer at once on big projects. They no longer send the whole project back to the window, nor wait for the audio engine.

Built with raylang 1.27.134.

### 0.5.0 · 12 December 2026

**Ray808: a drum machine inside RayDaw**
- A new instrument, *Ray808*: the classic analog drum machine's 16 voices (kick, snare, toms and congas, rim shot and claves, clap and maracas, cowbell, cymbal, open and closed hihat), played from real recordings of the machine that ship inside the app. Its knobs (level, tone, decay, snappy, tuning) pick the recording nearest to where they are set, as the hardware would sound there.
- Its editor is the machine's own panel: the knobs on their strips, and plates you click to hear a voice.
- Velocity 127 is the accent. The closed hihat chokes the open one.
- The piano roll has a **Steps** mode for drum tracks: one row per pad, click or drag to set steps, Shift for an accent.
- **File > Import Ray808 Patterns…** (or drop the `.json` on the window) reads what the ray808 app saves with SAVE JSON: a Ray808 track with its knobs, and a one-bar part for each pattern that has steps, with its accents, switches and swing.
- The Hub's New has a **Ray808** starting point: its classic pattern on a 4-bar cycle and a bass to play over it.

**Recording**
- Takes now move earlier by the latency the audio devices declare; Record Offset is only what they do not declare. Recording Settings shows what they declare. (An offset saved before included the devices' latency, so it starts again from zero.)

Sample credits: the Ray808's sounds are Michael Fischer's freely distributed 808 sample set (1994). Roland and TR-808 are trademarks of Roland Corporation; the Ray808 is a tribute with no affiliation.

Built with raylang 1.27.134.

### 0.4.2 · 24 November 2026

- Each release carries a disk image, `RayDaw.dmg`: open it and drag RayDaw to Applications.

### 0.4.1 · 23 November 2026

- The instrument selector has a search field too, and groups the instruments into built-in,
  Audio Units and VST3.
- *+ Insert* in a mixer strip is one line high again.

### 0.4.0 · 23 November 2026

**Plug-ins**
- Audio Unit (v2 and v3) and VST3 effects as inserts on every channel and on the master, marked
  *AU* or *VST3* in the list; *Open Editor* opens the plug-in's own window.
- Audio Unit and VST3 instruments on instrument tracks, played sample-accurately by the parts and
  the on-screen keyboard; stopping, locating or cycling releases their notes, and their tails ring
  out, in the export too.
- A plug-in's settings are saved with the project, with every autosave and undo step. One that is
  not installed passes the signal through and says so.
- Delay compensation: a plug-in that delays its signal no longer puts the mix out of step, and
  what you hear is where the playhead is. The channel editor shows each plug-in's latency.
- Automation of plug-in parameters, drawn with the plug-in's own values and units; a track in
  **W** writes what you move in the plug-in's window.
- A plug-in that hangs RayDaw: after 5 s without an answer from the window, RayDaw writes the
  recovery copy of the unsaved changes; a plug-in whose editor froze it is remembered, and asking
  for that editor again asks first; the plug-ins are listed in a separate process, so one that
  crashes or hangs there is left out, not RayDaw.
- *+ Automation* and *+ Insert* have a search field that filters the list as you type.
- `--check-plugins [filter]` tests the installed plug-ins without opening a window.
- Built with raylang 1.27.111.

### 0.3.0 · 21 November 2026

**Projects**
- *File › Open Recent* is a submenu, with *Clear Menu*; the recent projects are also in the
  command palette.
- Opened and saved projects appear among macOS's recent documents: the Dock menu of RayDaw,
  *Apple menu › Recent Items* and Finder.
- A `.raydaw` project opens from Finder (*Open With*) or dropped on the Dock icon.

**Recording**
- Built with raylang 1.27.111, which corrects how a take is aligned with what plays. If you
  measured a Record Offset with 0.2.0, measure it again: *Audio › Recording Settings…*.
- The live waveform of a take no longer runs ahead of the playhead when the input gain is
  changed or a track is armed while recording.
- Input gain and volume show one decimal.

**App**
- The icon has its simplified version at the small sizes (Finder lists, menus).

### 0.2.0 · 20 November 2026

The first published version.

<p align="center">
  <img src="screenshots/hub.png" alt="The Hub: new project from Empty, Band or the demo song, tempo and signature, recent projects" width="440">
  <img src="screenshots/mixer.png" alt="The mixer: instrument, inserts, sends, output, pan and fader for each channel, two effect buses and the master" width="440">
</p>

**Start page (Hub)**
- New project from *Empty*, *Band* (drums, bass and keys to play, two audio tracks to record, a
  reverb bus) or the *Demo song* (17 bars in A minor, with sections, sends, automation and markers).
- Tempo and time signature chosen up front; recent projects; recovery of the autosaved copy after
  a crash.

<p align="center">
  <img src="screenshots/arrange.png" alt="The arrange window playing the demo song: instrument tracks with their parts, an automation lane and the master fader" width="900">
</p>

**Arrange**
- Audio tracks: import WAV, AIFF, FLAC and MP3, converted to 48 kHz with a windowed-sinc
  resampler; clips with waveforms that move, trim, split and change track.
- Fades in and out per clip (linear, equal-power or S-curve) and crossfades on overlaps.
- Markers, a cycle region, and a tempo track with tempo changes and ramps.
- Track and lane heights resized by dragging (⌘ for all tracks) and a vertical zoom
  (⇧H / ⇧G, ⌥ + wheel).
- Automation lanes for volume, pan, sends, effect and instrument parameters, with read and write.

**Recording**
- Arm audio tracks; choose the input device (Audio › Input) and each track's channels (mono or
  stereo pairs).
- Input gain per track (−36 to +36 dB) and input metering while armed.
- Takes recorded as 24-bit WAV, aligned with what plays; punch in while playing; in cycle, the last
  full lap is kept and every lap stays in the file.
- Record offset, set by hand or measured with the metronome; monitoring through the channel.

<p align="center">
  <img src="screenshots/recording.png" alt="A take recording on an armed audio track while the demo song plays: the red Recording clip draws its waveform, and the inspector shows the track's input, arm, monitor and input gain" width="900">
</p>

**Instruments and MIDI**
- Subtractive synthesizer: two PolyBLEP oscillators, state-variable filter with its own envelope,
  16 voices.
- Drum machine with a synthesized 12-sound kit (General MIDI map); any pad can play your own
  sample.
- Play from the computer keyboard (⌥K) and record what you play, with optional quantize.
- Import and export Standard MIDI Files (formats 0 and 1).

<p align="center">
  <img src="screenshots/key-editor.png" alt="The key editor on the lead part with the A minor scale lit, note names and velocities, beside the synthesizer's controls" width="900">
</p>

**Key editor**
- Draw, move, resize, delete and select notes; velocity lane with a ramp line.
- Info line: start, length, pitch and velocity of the selection, editable.
- Select all, cut, copy, paste at the playhead and duplicate (⌘A ⌘X ⌘C ⌘V ⌘D).
- Quantize with strength and swing.
- Functions: legato, fixed lengths, fixed velocity, delete doubles, delete overlaps, reverse,
  fit to scale.
- Scale assistant: key and mode (major, minor, harmonic and melodic minor, the church modes,
  pentatonics, blues) lights its rows, keeps drawn notes in the scale, and moves notes by scale
  degrees.
- Ghost notes of the track's other parts, note names, row-height zoom, audition on or off.

**Mixer**
- Channel strips with faders, pan, meters, mute and solo; a full-width mixer view (F3).
- Effects written in raylang: parametric EQ with low cut, compressor, stereo delay, reverb and a
  spectrum analyzer; inserts on every channel and on the master.
- Effect buses and groups, pre- and post-fader sends, buses that feed other buses.

**Editing and files**
- Undo and redo of every edit, each step named in the Edit menu; a fader or knob gesture is one
  step.
- Cubase-style key commands.
- Autosave every 30 seconds while there are changes, and recovery at the next start.
- Export the mix to WAV (16 or 24 bit, or 32-bit float), rendered faster than real time.

**Audio**
- Output device chosen in the Audio menu, remembered, and followed when it is unplugged and
  plugged back.
- Audio buffer from 5 to 250 ms (120 ms by default; 5–10 ms to play live on a wired output).

## Platforms

| Platform | Status |
|---|---|
| macOS, Apple silicon | ✓ |
| macOS, Intel | not built yet |
| Windows, Linux | not planned |

## What each release carries

- `RayDaw-<version>-macos-aarch64.zip`, the signed and notarized app;
- `update.json`, the manifest naming the version and its zip, with the zip's size and SHA-256;
- `update.json.sig`, the manifest's Ed25519 signature;
- `install.sh`, the installer above;
- `RayDaw-<version>-macos-aarch64.dmg`, the disk image with the app (signed, notarized and
  stapled), and `RayDaw.dmg`, the same file under a name that does not change.
