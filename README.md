# Recording Desk

A one-page teleprompter for recording days. The phone does the recording; this page scrolls the script
under the lens and can show what the phone sees, so the presenter can check framing without looking away.

- Single file, no build step, no server: `index.html`.
- Scripts and settings stay in the browser's local storage on the computer in use. Nothing is uploaded.
- The picture panel shows a camera, a USB capture stick, or a window picked from the computer. It is display
  only: nothing is recorded or sent.
- A script can be handed over in the link: `#s=` followed by base64url of the JSON `{"id","title","text"}`.
  The part of a link after `#` is never sent to the server.

Brand: the root page is PsikiQ. The AskLara version lives at `asklara/` and is a copy of the same file, which picks its
styling from the folder it is served from. Nothing is remembered between the two. After editing `index.html`, copy it
to `asklara/index.html`. An old root link carrying `?b=asklara` is sent on to `asklara/` with its script intact.

Keys while reading: Space start and pause, Left back a paragraph, Up and Down pace, R another take,
plus and minus text size, P picture, V picture full screen, O picture in its own window, Esc finish.

v0.2 · 14 Dec 2026 · Built by PsikiQ Solutions.
