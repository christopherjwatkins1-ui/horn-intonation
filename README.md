# Tenor horn intonation

A practice page for improving intonation on the E♭ tenor horn. It plays a tuned backing in any key while you play scales over it, and shows how far each note should sit from a tuner's 0 to lock in with the harmony.

Everything is in one file, `index.html`, with no build step. Open it in a browser, or serve the folder (GitHub Pages serves `main`). On an Android phone, open it in Chrome and use ⋮ → Add to Home screen.

## Features

- **Keys** in written horn pitch, with the concert key shown (written G sounds B♭). Major, natural minor, harmonic minor and melodic minor.
- **Backing**: drone on the keynote, keynote and 5th, held keynote chord, or a chord loop (I–IV–V–I, I–vi–IV–V; i–iv–V–i, i–VI–iv–V in minor). Organ, reed or soft brass sound, low or middle register, tuning note A = 436–446 Hz, volume.
- **Tuning**: pure (just) intervals that lock with the drone, or equal temperament.
- **Exercises**: scale up and down, scale in 3rds or arpeggio, over 1 or 2 octaves, at 1, 2 or 4 beats per note, with a one-bar count-in and an optional click.
- **For each note**: fingering, the horn's usual tendency (low 1–3 and 1–2–3 notes sharp, 5th-harmonic notes flat) and the target in cents. Tap a note to hear its in-tune pitch.
- **Tuner**: listens through the microphone and shows how far you are from the in-tune target for the current harmony. Use headphones for the backing, so the tuner hears the horn rather than the speaker. The microphone needs the page to be served over HTTPS (for example GitHub Pages) or opened locally.

Settings are remembered in `localStorage` (key `hit-settings`).
