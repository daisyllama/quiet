# quiet

A personal ambient-sound mixer in the style of A Soft Murmur. Each sound has its own volume slider, you can layer as many as you like, and the mix is remembered between visits.

## Run

```sh
python3 -m http.server
```

Open http://localhost:8000. Audio files go in `sounds/`. See [sounds/SOURCES.md](sounds/SOURCES.md) for where to get them. A sound whose file is missing shows dimmed.

## Add a sound

Add an entry to the `SOUNDS` array in `index.html` and put the file in `sounds/`.
