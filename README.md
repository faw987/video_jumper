# Video Jumper

A single-file web app that plays a video and jumps to a list of starting points. The TypeScript is embedded in the HTML and compiled in the browser.

**Live:** https://faw987.github.io/video_jumper/

## Use
Open `video-jumper.html`, enter a video URL or YouTube link, or pick a local file, then list the jump points, one per line. **Copy link** gives a URL that restores the setup (local files are not included).

Keys: **N** next, **P** previous, **1** to **9** jump to that point.

## URL parameters
| Parameter | Meaning | Example |
|---|---|---|
| `video` | Path or URL of the video, or a YouTube link | `movie.mp4` |
| `t` | Jump points | `12,1:30 Intro,1h2m3s Finale` |
| `play` | Seconds to play at each point before jumping to the next (0 = off) | `10` |

Example: `video-jumper.html?video=movie.mp4&t=12,1:30 Intro,30 Mid&play=5`

## Time formats
`90`, `90.5`, `90s`, `2m`, `1m30s`, `1h2m3s`, `1:30`, `1:02:03`. Text after a time is its label.

## Notes
- YouTube links (`watch?v=`, `youtu.be`, `shorts`, `live`, `embed`) play in YouTube's embedded player. The page must be opened over http(s), not from disk, and the video's owner must allow embedding. After you click inside the YouTube player, click back on the page to use the keyboard shortcuts.
- The page needs internet access: it loads the TypeScript compiler from cdnjs each time. This differs from the "no external libraries" rule in `PRD.md`.
- Over HTTP, jumping needs a server that supports range requests. GitHub Pages does; Python's `http.server` does not.
- `movie.mp4` is a generated 100-second test pattern.
