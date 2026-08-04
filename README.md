# ZeroStream

A browser-based personal IPTV and video library interface built with plain HTML, CSS, and JavaScript.

## Features

- Channel browsing by category
- Channel and movie search
- Built-in video player
- Support for direct video and compatible HLS URLs
- Custom movie collection stored in the browser
- Responsive interface for desktop and mobile

## Run locally

No build step is required:

```bash
git clone https://github.com/naziulsiam/zerostream.git
cd zerostream
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Project files

- `index.html` — page structure and player dialogs
- `style.css` — layout, theme, and responsive styles
- `script.js` — channel filtering, playback, search, and local collection logic

## Streaming notes

Playback depends on browser support, CORS rules, HTTPS compatibility, and the availability of each source. Use only streams and media that you own or are authorised to access.
