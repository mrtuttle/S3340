# S-3340 · Semi-modular Synth Simulator

*English · [Italiano](README.it.md)*

A browser simulator of an analog semi-modular synthesizer laid out like the Behringer Crave: 3340 oscillator, ladder filter, 32-step sequencer and Poly Chain up to 16 voices. It runs on computers, tablets and phones, and also **offline** as an installed app.

> Unofficial project, not affiliated with Behringer / Music Tribe. "Behringer" and "Crave" are trademarks of their respective owners and are mentioned only to describe the instrument the layout is based on. Graphics, code and sounds are original.

> The interface is in English, with an **IT** button in the header to switch to Italian (the choice is remembered). Panel labels use the same names as the hardware.

## Features

- **3340 VCO**: reverse sawtooth and pulse with adjustable width (PULSE WIDTH), FM, width modulation, slight analog drift.
- **Mixer** oscillator / noise, with external audio input.
- **4-pole ladder filter (24 dB/octave)**: low-pass and high-pass, resonance up to self-oscillation.
- **Envelope** Attack / Decay / Sustain with SUSTAIN ON/OFF switch, and **VCA** in ENV or always-open mode (drone).
- **LFO** triangle / square with selectable destinations.
- **Full patch bay** with internal connections (normalizations): a cable in an input jack replaces the internal connection.
- **32-step sequencer**: gate 1–8, rest, accent, glide, ratchet, swing, live recording, 8 banks × 8 patterns.
- **Arpeggiator** with 8 modes (up, down, down-and-up, random, and up/down over an extra octave above or below), ARP HOLD, arpeggio note length, live transposition.
- **Poly Chain**: 1 to 16 voices.
- **Sequencer settings**: tempo input (1PPS, 2PPQ, 24/48 PPQN, CV), assign out, clock type and clock edge.
- **MIDI** in/out via Web MIDI (channel, THRU, note output, MIDI clock output with start/stop).
- **On-screen keyboard** and computer keyboard (A W S E D F …, Z/X for octave, space = PLAY). **Q** acts as HOLD/REST while held and, with **Shift** (SHIFT) or **Q** held, A S D F G H J K press pads 1–8 and W E T Y U the dark pads: for example Shift + Q + K = SHIFT + HOLD/REST + 8, the settings. In the settings and in pattern and bank selection the keys press the pads on their own too.
- **SETTINGS button** in the top bar, next to SAVE: enters and leaves the sequencer settings with one tap (on the instrument: SHIFT + HOLD/REST + 8).
- Long display messages scroll slowly so they can be read in full.
- **Effects pedalboard** (FX button, below the keyboard): the nine effect types found in Vital — overdrive, compressor, filter (LP/BP/HP with LFO, free or synced), EQ, chorus, flanger, phaser, delay (free or synced to the sequencer tempo) and reverb. Add the ones you want from the «＋ Add effect» menu, remove them with ×, reorder by dragging the name or with ◀ ▶; each pedal has its own footswitch and LED; settings and order are remembered.
- **Factory presets**, each with its own example pattern, and **user presets**, with export and import of the **whole session**.

## Ranges (from the official specifications)

| Parameter | Range |
|---|---|
| Oscillator | 8.18 Hz – 8.37 kHz, FREQUENCY ±1 octave |
| Pulse width | 5–95 % |
| LFO | 0.1–350 Hz |
| Cutoff | 20 Hz – 20 kHz |
| Attack / Decay | 2 ms – 3 s / 2 ms – 5 s |
| Sustain, ENV out | 0–8 V |
| Glide | 0–2 s |
| Inputs / outputs | ±5 V; gate 0/+5 V |

Values not given in the specifications are the author's choices: sequencer tempo 40–240 BPM, swing, knob curves, and the trigger-input threshold of 2.5 V (PLAY/STOP, RESET, HOLD, ENV GATE, TEMPO as clock). PLAY/STOP is level-sensitive: above 2.5 V the sequencer plays, below it stops.

## Quick start

1. Open the page and tap **▶ Switch on** (browsers only enable audio after a tap).
2. Pick a sound from the **PRESET** menu, then play the keyboard at the bottom or press **PLAY/STOP** to hear the preset's pattern.
3. To patch a cable, tap an **output** and then an **input**. Tapping an input that is already patched removes the cable.
4. The **?** button opens the guide with every key combination.

- To turn a knob, hold the button (or your finger) on it and drag up/down or left/right; let go to release it. On a computer: **Shift** while dragging for fine steps, the mouse wheel also works, and a double-click returns the knob to its default value.

## MIDI controller and recording

- **MIDI LEARN** (computer, Chrome or Edge): open **MIDI**, press *Assign knobs and switches (MIDI LEARN)*, click a knob, switch, pedal knob, footswitch or SYNC, then move a knob/fader or press a button on your controller. Purple badges show the assigned CC or note. *Remove assignment* frees the selected control, *Clear all* removes every assignment, Esc or *Done* exits. Assignments are saved in the browser automatically; *Export/Import assignments* in the MIDI window saves them to a .json file, and *Export session* includes them together with the effects.
- Knobs and faders set the value directly; buttons (momentary or toggle, CC or note) flip switches and pedals on/off.
- If your controller has several modes, choose its user/custom mode, where knobs send standard CC messages; modes made for a specific DAW may send nothing usable.
- The **MIDI MONITOR** in the MIDI window shows the connected ports and the last messages received: use it to check that your controller is sending.
- **● REC** (or the **R** key) records the final output, effects included, and saves it as a WAV file. Files go to the Downloads folder; in Chrome and Edge on a computer the **📁** button next to REC lets you choose another folder, where recordings are then saved automatically (click 📁 again to change it or go back to Downloads).

## Presets and sessions

From the **PRESET** menu:

| Menu item | What it does |
|---|---|
| ＋ Save current sound… | Saves knobs, switches, cables and voices under a name (also with the SAVE button); optionally the working pattern too |
| ★ name | Recalls one of your presets |
| ✕ Delete «name» | Deletes the loaded preset |
| ⇩ Export session… | Saves a session file named with date and time (e.g. `S3340-session-2026-11-22-2135.json`). In Chrome and Edge on a computer the system *Save as* window lets you choose folder and name; elsewhere you can edit the name and the file goes to Downloads. A window lets you choose what to include (everything by default): user presets, current sound, all 64 patterns, settings, effects, MIDI assignments. Importing restores only the parts contained in the file |
| ⇧ Import session or presets | Adds the presets in the file and, if you confirm, restores the session |

Every factory preset carries an example pattern. Loading the preset puts the pattern into the working pattern (press PLAY/STOP to hear it); saved banks are never touched. If the working pattern has unsaved changes, the simulator first asks whether to replace it or load the sound only.

Sequencer **patterns** have their own memory (8 banks × 8 patterns), as on the hardware: hold **SHIFT + PLAY for 2 seconds**, choose the pattern with the pads (PATTERN + pad for the bank) and confirm with **SHIFT + REC**.

Everything is stored in the browser. On iPhone and iPad the installed app has its own memory, separate from Safari: use Export and Import to move between them.

## Installing the app and offline use

The simulator is a PWA: after the first visit it also works without a connection.

- **iPhone / iPad (Safari)**: open the page, tap Share → **Add to Home Screen**.
- **Android (Chrome)**: menu ⋮ → **Install app**.
- **Computer (Chrome or Edge)**: click the install icon at the right of the address bar, or menu ⋮ → **Install**. The app opens in its own window.

When a new version is available, it is downloaded automatically the next time you open the app while online.

## Compatibility

- Audio: recent Chrome, Edge, Firefox and Safari (AudioWorklet, with an automatic fallback when unavailable).
- MIDI: Chrome and Edge on computers and Android. Safari and every browser on iPhone/iPad do not support Web MIDI.

## Related projects

- **[P-8](https://github.com/mrtuttle/P8)**: the companion semi-modular percussion synth (Edge-style layout).
- **[Banco](https://github.com/mrtuttle/banco-synth)**: S-3340 and P-8 on the same bench, patchable with cables, with Eurorack case, effects, mixer, MIDI and recording. Sessions exported from this app load into the Bench.

## Credits

Developed with the assistance of AI. Design choices, testing and final review by the author.
