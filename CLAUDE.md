# Tenor horn intonation

A browser page for practising intonation on the E♭ tenor horn. It plays a tuned backing (a drone or a chord loop) in any key while the player plays scales, 3rds or arpeggios over it. For each note it shows the fingering, the horn's usual tendency and how many cents to aim off a tuner's 0 to lock in with the harmony. An optional microphone tuner shows how far the player is from that target.

## What it does

- **Key**: 12 keys in **written horn pitch**, each with its concert key shown underneath (written G sounds B♭). The default is written G major.
- **Scale**: major, natural minor, harmonic minor, or melodic minor (raised 6th and 7th going up, natural going down).
- **Backing** (`s.bk`):
  - `d1`: a drone on the keynote, with its octave.
  - `d5`: the keynote, the 5th and the octave.
  - `tri`: the keynote chord, held.
  - `p145`: I–IV–V–I in major, i–iv–V–i in minor.
  - `p1645`: I–vi–IV–V in major, i–VI–iv–V in minor.
  - Chord loops change chord every 4 beats.
- **Tuning** (`s.tun`):
  - `just` (pure, the default): the backing uses 5-limit just intervals, so it doesn't beat.
  - `eq`: equal temperament.
- **Other backing settings**: sound (organ, reed or soft brass, all `PeriodicWave`s so there's no chorus beating), drone register (low or middle), tuning note (A = 436–446 Hz) and volume.
- **Exercise** (`s.ex`):
  - The pattern: `none`, `scale` (up and down), `thirds` or `arp`.
  - 1, 2 or 4 beats per note, over 1 or 2 octaves, starting low or in the middle.
  - A one-bar count-in, an optional click (accented on beat 1), and a tempo of 30–200 per crotchet.
- **Readout**:
  - The current target note (written), its fingering and the aim in cents ("Aim 14¢ low: major 3rd above the keynote").
  - The horn's tendency for that fingering, and the current chord.
- **Note chips**: every note of the scale with its fingering and target in cents. Tapping one plays its in-tune pitch and shows it in the readout.
- **Tuner**:
  - It uses `getUserMedia` with echo cancellation, noise suppression and auto gain all off, and detects pitch with YIN.
  - The needle shows the deviation from the **in-tune target for the current harmony**, not from equal temperament. ±5¢ counts as in tune and shows in brass; beyond ±15¢ shows red.
- **Settings** persist in `localStorage` under the key `hit-settings`. The screen wake lock keeps the phone awake while playing.

## Where it runs

- **GitHub Pages** serves `main` at `https://christopherjwatkins1-ui.github.io/horn-intonation/`, once the repository is public and Pages is turned on. The tuner needs HTTPS, so this is the copy for real use. On Android it's added to the home screen from Chrome.
- **claude.ai artifact**: there is also an artifact copy of the page (slug `31ea3c4c-1bcd-4127-b3f6-1525d296aaf2`). Republish it from `index.html` after changes, if wanted.
  - The artifact sandbox blocks the microphone, so there the tuner shows a message instead.
  - The artifact also needs the `<meta name="claude:search">` tag kept accurate.

## Structure

The whole app is **one file, `index.html`**: no build step, no framework, no dependencies apart from Google Fonts (Barlow, Barlow Condensed). Keep it that way unless there is a strong reason not to.

Within `index.html`:

1. **CSS**: `:root` custom properties using `light-dark()` for light and dark themes.
   - Colours: claret band (`--band`), brass accent (`--brass`, `--brassbg`) and red for "off" (`--red`).
   - Mobile-first. One column, becoming two from 900px, with the stage sticky on the left.
2. **Markup**:
   - `#stage` holds the readout, meter, Play, Tuner and Click.
   - Then sections for Key (`#keys`, `#scales`), Backing, Exercise and Notes (`#chips`).
   - Then the "How to practise" help (`<details class="help">`) in the footer.
3. **One `<script>` with a block `{ … }`** so nothing leaks to `window`, in this order:
   - **Constants**:
     - `NMAJ`/`NMIN`: key names. `SHP`/`FLT`: chromatic names for the tuner.
     - `SC`: scales, with `up`, optional `dn`, and `mi` for minor.
     - `R`/`JI`: the just ratios per semitone, and their cents away from equal temperament.
     - `INT`: interval names.
     - `PART`/`VAL`/`VT`: harmonics, fingerings and tendencies.
     - `DEG`/`ROM`: chord roots as scale degrees and Roman numerals.
     - `DEF`: the default settings.
   - **Settings `s`**: loaded over `DEF`. A stored value is used only if it is the same type as its default. `save()` writes it.
   - **Music helpers**:
     - `sp(m, li)`: spells MIDI note `m` on letter index `li`.
     - `spW(m, deg)`: spells a written note by scale degree.
     - `chromName()`: names a pitch with no scale context (the tuner).
     - `fing(m)`: fingering and tendency, from the harmonic just above the note (never the 7th).
     - `chordAt(bar)`: the chord in force: `rs` (root, in semitones above the keynote), `third`, `tones`, `prog`.
     - `tgt(wm, ch)`: the target offset in cents for a written note against a chord (details below).
     - `lists()`: the rising and falling scale notes, each `{m, deg}`. `seqOf()`: the exercise sequence, which loops.
   - **State**:
     - `run`: the playing state, holding `next`, `b`, `vs` (voices sounding) and `ev` (queued UI events).
     - `curCh`, `curIdx`, `ci` (count-in), `focus` (a tapped chip), `seq`.
     - For the tuner: `mic`, `an`, `buf`, `hist`.
   - **Audio**:
     - `ensure()` creates the `AudioContext`, the master gain and the waves. It is only called from a user gesture.
     - `hz(cm, c)` gives the frequency of concert MIDI note `cm` plus `c` cents.
     - `tone()` starts a voice with a 0.25 s attack. `rel()` releases voices, using `cancelAndHoldAtTime` where available.
     - `chordVoices(ch, t)` voices the backing. The concert keynote `T` is 36 or 48 plus `(k+3) mod 12`. A chord is bass root plus a close triad an octave up.
     - `click()` plays the metronome click.
     - `sched(b, t)` schedules beat `b`: chord changes, the click, count-in and exercise-note events.
     - `pump()` is a look-ahead scheduler: every 25 ms it queues beats up to 150 ms ahead. Tempo changes take effect from the next beat.
     - `start()`, `stop()` and `restart()`. Changing a setting while playing restarts, except tempo, volume and click, which act live (`set(k, v, live)`).
   - **Tuner**:
     - `yin(x, sr)` uses a 1024-sample window and 75–1100 Hz, with parabolic interpolation.
     - `tunerOn()`, `tunerOff()`.
     - `listen()` gates on RMS, takes the median of the last 5 readings on the same note, and draws the needle and text.
     - `loop()` is the one `requestAnimationFrame` loop. It applies queued `run.ev` events when their audio time arrives, and runs `listen()`.
   - **Drawing**: `draw()` redraws everything from state: the key line, readout, chord, chips, key buttons, scale buttons, accompaniment options and control values.
   - **Controls**: the event handlers at the end.

## Conventions

### Written pitch for the horn, concert pitch for the sound

- Everything the player sees is in **written** horn pitch. The E♭ tenor horn sounds a major 6th lower: **concert = written − 9 semitones**. Concert key names are `(mi()?NMIN:NMAJ)[(k+3) mod 12]`.
- `s.k` is the **written** keynote's pitch class. Exercise notes (`m`) are written MIDI note numbers. Audio converts with `m-9` (`hz(m-9, c)`).
- Notes are spelled by scale degree, from the keynote's letter, so harmonic minor gets F𝄪 in G♯ minor, not G. Use `spW()`, not a chromatic table, for scale notes.
- The written range used is about F♯3 to D6. `lists()` drops a 2-octave range by an octave if it would go above D6.

### Tuning maths

- The keynote is always at equal temperament. Everything else is an offset in cents from equal temperament.
- `JI[i]` is the just offset of interval `i` semitones: for example, major 3rd −13.7¢, 5th +2.0¢, major 6th −15.6¢, minor 3rd +15.6¢.
- **Backing frequency**: `hz(note, JI[rs] + JI[ic])`, where `rs` is the chord root and `ic` is the interval above it. The chord root is itself just-tuned against the keynote.
- **Target for a played note** (`tgt()`):
  - With a chord loop, a chord tone is tuned against the current chord: `JI[rs] + JI[ic]`.
  - Any other note, and every note over a drone, is tuned against the keynote: `JI[iT]`.
  - In equal temperament every target is 0.
- **Keep the backing and the targets using the same tables**, so a note that matches its target is beat-free against the backing.

### Fingerings and tendencies

- `PART` lists the open harmonics of the horn in written pitch: 2nd C4, 3rd G4, 4th C5, 5th E5, 6th G5, 8th C6, 9th D6 (open only), 10th E6. The 7th is never used.
- A note's fingering lowers the nearest open harmonic above it by 0–6 semitones: open, 2, 1, 1–2, 2–3, 1–3, 1–2–3.
- Tendencies (`VT`, and −14 for the 5th harmonic) are typical for an uncompensated horn. They are shown as advice, not added to the target.

### British terms

Use British musical terms in the UI, code and docs:

- crotchet, quaver, bar, keynote;
- "1st", "2nd", "3rd" valves and intervals;
- note letters with ♭ ♯ ♮;
- octave numbers in scientific pitch (C4 = middle C).

### Phone, tablet and desktop

The main use is an Android phone (about 412 px wide) on a music stand.

- **Touch targets** are at least 44 × 44 px. Form controls use a 16px font, to avoid zoom on focus.
- **Layout** wraps instead of scrolling sideways. Keep `<select>` option text short, because a select is as wide as its longest option.
- **Press-and-hold** buttons (tempo − and +) use pointer events, with `touch-action: manipulation`.
- **Audio** starts only from a click: Play, Tuner or tapping a chip.
- **Space** plays and stops; that is the only keyboard shortcut. Every action has a visible control.
- **Also keep**: light and dark themes, `:focus-visible` outlines, and `prefers-reduced-motion` (the needle transition).

## Working on it

- **Test in a real browser** with Playwright (Chromium is pre-installed) at about 412 px and 1100 px wide:
  - take screenshots;
  - check for console errors;
  - for audio changes, wrap `AudioContext.prototype.createOscillator` to record start times and frequencies, and check them against the just ratios (B♭3 = 233.08 Hz at A = 440).
- **Tuner**: launch Chromium with `--use-fake-ui-for-media-stream --use-fake-device-for-media-stream` to exercise the microphone path. Check `yin()` against synthetic tones.
- **Help text**: when behaviour changes, update the "How to practise" text and the README.
- **New settings**: give each one a default in `DEF`. Loading ignores stored values of the wrong type, so older saved settings still work.
