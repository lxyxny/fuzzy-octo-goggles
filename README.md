# TRACE//BEAT

A local browser rhythm-game prototype where you trace geometric paths in time with music.

## Run

1. Keep the project folder intact so the relative asset paths work.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000` (or another local static server).
4. Visit `http://localhost:8000`.

A local server is recommended rather than opening `index.html` directly because browser audio and asset policies can vary for `file://` URLs.

## Included media

- Five supplied pixel-art backgrounds.
- Supplied menu and gameplay sprite assets.
- Supplied Aseprite source file.
- Four supplied MP3 tracks.

## Calibration

The BPM fields start at 120 BPM as editable prototype defaults, not verified analyses of the supplied tracks. Use Song Select's BPM and offset controls to calibrate each track. The generated beatmap uses that BPM and the track's duration.

## Prototype notes

- Mouse/touch pointer tracing with path coverage and distance scoring.
- Approach rings, beat pulse, combo, score, accuracy, pause, retry and results.
- Beatmaps are generated per selected track from the editable BPM setting. They are not hand-authored or acoustically analysed charts yet.
