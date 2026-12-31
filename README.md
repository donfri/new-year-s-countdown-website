# new-year-s-countdown-website

A New Year's Eve countdown that runs on the device's own clock and time zone, so midnight isn't held up by a broadcast delay. A ball drops through the last 60 seconds, then fireworks.

- `index.html`: the full page, with a panel for a YouTube live stream. Click **Add live stream** and paste a link, or put the link in `STREAM` in the script to load it for everyone.
- `no-stream/index.html`: the same page without the stream panel. This is the version hosted on Claude.

Each page is a single file with no build step. Serve it over http(s); YouTube often refuses to play in a page opened straight from disk.
