# Petra 3D Tour

An Arabic-language, offline 3D tour of Petra. The Treasury, Siq, Monastery,
Nabataean Theatre, Royal Tombs, and Colonnaded Street are available through the
on-screen controls. Drag on the scene to look around.

## Run locally

Install Python 3, open a terminal in this folder, and run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/petra.html> in a WebGL-enabled browser. The server
serves files from the current folder, so start it only from this project folder.
Press Ctrl+C to stop it. A local web server is required because browsers may
block JavaScript module imports when the HTML file is opened directly.

The site uses the bundled `three.module.js` and does not require an internet
connection. Keep it alongside `petra.html`.

## Upload to GitHub

Create a new repository and upload the contents of this folder to its root.
For GitHub Pages, publish from the repository root and visit
`https://<owner>.github.io/<repository>/petra.html`.

## Third-party license

Three.js is distributed under the MIT license; see `THREE-LICENSE.txt`.
