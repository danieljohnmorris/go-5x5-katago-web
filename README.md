# go-5x5-katago-web

Frontend for [go-5x5-katago.danieljohnmorris.com](https://go-5x5-katago.danieljohnmorris.com). Same single-file pattern as [go-5x5](https://github.com/danieljohnmorris/go-5x5), with the 2-ply local bot replaced by HTTP calls to [the KataGo server](https://github.com/danieljohnmorris/go-5x5-katago).

## Run locally

```bash
python3 -m http.server 8765
```

Set `API` in `index.html` to your local KataGo server (defaults to `http://127.0.0.1:8088` when served on `localhost`).
