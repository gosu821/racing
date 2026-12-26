# Midnight Apex

Multiplayer street racing in the browser: https://gosu821.github.io/racing/

This repository holds the built website only. The source is in [gosu821/game](https://github.com/gosu821/game).

To publish a new version, run this in a checkout of `game` that sits next to this one, then commit and push here:

```bash
npm run build:pages && rm -rf ../racing/build && cp -r dist-pages/. ../racing/
```
