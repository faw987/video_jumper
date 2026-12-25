# PRD: Video Jumper

## 1. Summary

A single-page web app, delivered as one HTML file, that plays an MP4 in an HTML5 `<video>` element and jumps to a list of starting points. The video and the list come from URL parameters or from controls on the page. Times can be written in seconds or in hours/minutes/seconds.

A working prototype exists: `video-jumper.html`. If it is in the repo, use it as the behavioral reference. Where it and this document disagree, this document wins.

## 2. Goals

- Open a link and have the video and its jump points ready to use.
- Move between points with one click or one key.
- Build or edit the list on the page, then share the result as a link.
- Run with no install, build step, server or network dependency beyond the video itself.

## 3. Out of scope for v1

- End times or clip ranges for individual points
- Editing, trimming or exporting video
- Vimeo, HLS or DASH sources
- Accounts, saved lists or any backend
- Subtitles and thumbnails

## 4. Constraints

- **One file.** All markup, CSS and JavaScript live in `video-jumper.html`. No external libraries, fonts or CDN links.
- **Plain JavaScript.** The delivered file must run directly in a browser. See open question 1 on TypeScript.
- **Works from disk and from a server.** Both `file://` and `http(s)://` must work.
- **Browsers.** Current Chrome, Edge, Firefox and Safari.
- **Safe text handling.** Labels and URL values are untrusted. Insert them with `textContent`, never `innerHTML`.

## 5. Functional requirements

### 5.1 Video source

- **V1.** Load a video from the `video` URL parameter (relative path or full URL).
- **V2.** Load a video from a text field when the user presses Enter or leaves the field.
- **V3.** Load a local file through a file picker, using an object URL. Revoke the old object URL when the source changes.
- **V4.** Choosing one source clears the other.
- **V5.** If loading fails, show a readable message on the page.
- **V6.** Play YouTube links through YouTube's IFrame Player API, with the same jump, auto-jump and sharing behavior. This loads a script from youtube.com, only when a YouTube link is used, and needs the page to be served over http(s).

### 5.2 Jump list input

- **L1.** Read the list from the `t` URL parameter. Repeated `t` parameters are combined in order.
- **L2.** Edit the list in a text area. Changes apply as the user types.
- **L3.** Separate points with new lines, semicolons, or commas followed by a number. Other commas stay in the label.
- **L4.** Text after a time, separated by a space, is that point's label.
- **L5.** Keep points in the order listed. Do not sort them.
- **L6.** Report invalid entries by name and keep using the valid ones.
- **L7.** "Add current time" appends the playhead position to the list.

### 5.3 Time formats

| Input | Result |
|---|---|
| `90` | 90 s |
| `90.5` | 90.5 s |
| `90s` | 90 s |
| `2m` | 120 s |
| `1m30s` | 90 s |
| `1h2m3s` | 3723 s |
| `1:30` | 90 s |
| `1:02:03` | 3723 s |
| `1:30 Intro` | 90 s, label "Intro" |
| `1h 2m 3s Fin` | 3723 s, label "Fin" |
| `1:75` | Invalid: seconds must be under 60 |
| `x` | Invalid |

Unit letters are case-insensitive. In `H:MM:SS`, minutes must also be under 60.

### 5.4 Jumping

- **J1.** Show one button per point with its time and label. Clicking it seeks there and plays.
- **J2.** Previous and Next move in list order and wrap around at the ends.
- **J3.** When the video loads, cue the first usable point without playing.
- **J4.** Highlight the active point: the latest one at or before the playhead. Update it during playback and after manual seeking.
- **J5.** Disable points at or past the end of the video. Previous, Next and auto-jump skip them.
- **J6.** If two points share a time, Next must still move past both.

### 5.5 Auto-jump

- **A1.** An optional number of seconds to play at each point before jumping to the next. `0` turns it off, and is the default.
- **A2.** Set it with the `play` URL parameter or a number field.
- **A3.** After the last usable point, pause. Do not loop.
- **A4.** If the video ends before the time is up, move to the next point in the list.
- **A5.** If the user seeks manually, restart the countdown from the new position.

### 5.6 URL and sharing

| Parameter | Meaning | Example |
|---|---|---|
| `video` | Path or URL of the video | `movie.mp4` |
| `t` | Jump points | `12,1:30 Intro,1h2m3s Finale` |
| `play` | Auto-jump seconds | `10` |

Example: `video-jumper.html?video=movie.mp4&t=12,1:30 Intro,1h2m3s Finale&play=10`

- **U1.** Keep the address bar in step with the page using `history.replaceState`. Ignore the error if the browser refuses.
- **U2.** "Copy link" copies a URL that reproduces the current setup. If the clipboard is unavailable, show the link so it can be copied by hand.
- **U3.** Leave local files out of the link, because an object URL works only in the current page.

### 5.7 Keyboard

| Key | Action |
|---|---|
| `N` | Next point |
| `P` | Previous point |
| `1` to `9` | Jump to that point |

Ignore these while the user is typing in a field or holding Ctrl, Cmd or Alt.

## 6. Interface

- Dark theme. Video on the left with jump buttons below it, and controls in a column on the right.
- Below about 820 px wide, stack everything in one column.
- Every input has a label, focus is visible, and messages use `role="status"`.

## 7. Known limitation

Seeking over HTTP needs a server that supports range requests. Without it, a jump may return to the start. Python's built-in `http.server` does not support them. Note this in the README and use a range-capable server for HTTP tests.

## 8. Acceptance criteria

Use a generated 100-second test video, for example:

```sh
ffmpeg -f lavfi -i testsrc=s=640x360:d=100:r=10 -c:v libx264 -pix_fmt yuv420p -g 10 movie.mp4
```

1. Every row in the time format table parses as shown.
2. `?video=movie.mp4&t=12,1:30 Intro,30 Mid,2:00 Past` cues to 12 s, paused, with four buttons and the last one disabled.
3. From there, pressing Next three times goes to 90 s, 30 s, then 12 s.
4. With the list `10`, `20.5 B`, `1m` and auto-jump set to 1, clicking the first point plays about one second at each point, then pauses near 61 s.
5. The list `10, abc, 20` reports `10, abc` as invalid and keeps the point at 20 s. See open question 2.
6. A list entry of `1:75` shows an error naming it, and the other points still work.
7. Opening a copied link in a new tab restores the video, list and auto-jump value.
8. A label of `<img src=x onerror=alert(1)>` appears as plain text and runs nothing.
9. Typing `n` or `1` in a field does not move the video.
10. A missing video file shows an error message.
11. The page makes no network requests except for the video (including YouTube's player for YouTube links).

## 9. Deliverables

- `video-jumper.html`: the app
- `README.md`: usage, URL parameters, time formats and the range request note
- `tests/`: automated browser tests (Playwright suggested) covering section 8. Test tooling is for development only, and the app must not depend on it.

## 10. Suggested build order

1. Time and list parsing, with tests
2. Video loading and jump buttons
3. Previous, Next, highlighting and keyboard
4. URL parameters, address sync and Copy link
5. Auto-jump
6. Layout, error messages and README

## 11. Open questions

1. **TypeScript or JavaScript?** This assumes plain JavaScript. TypeScript would need a build step that compiles into the single HTML file.
2. **Commas in labels.** A comma splits the list only when a number follows it. So `1:30 Hello, world` is one point, but `1:30 Act 1, 2 people` becomes two (1:30 and 2 s), and `10, abc` is reported as invalid as a whole. The alternative is to split on every comma and not allow commas in labels, which is simpler to explain. This assumes the current behavior.
