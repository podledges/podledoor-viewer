# Podledoor viewer

The phone page for the Podledoor doorbell, hosted on GitHub Pages so it works from any network over HTTPS.

The same page is also served by the ESP32-CAM itself at `http://<camera-ip>/recordings`. That copy is plain HTTP, so browsers block microphone access there; push-to-talk needs this HTTPS copy.

## Why this repository is public

GitHub Pages on a free account requires a public repository. Only two values are published here: the Supabase project URL and its **publishable** key. Neither grants access on its own - every read and write is gated by sign-in and row-level security. The secret key is never in this repository and never reaches a board.

Sign in with the viewer account. The doorbell's own login is not used here.

## Updating

`index.html` and `live.js` are copies from the Podledoor repository at `source/esp32/supabase/viewer/`. When that page changes, copy both files here again. `config.js` is local to this deployment and is not copied from there.
