# Dead Street — Zombie Shooter (WebGPU)

A real-time zombie shooter that runs in the browser, rendered with WebGPU and fully procedural, in a single `index.html`.

## Where it came from

This project is **just a test of Gemini 4 Hydrogen**. I generated it with **a single prompt** to see how the model worked and how far it could get with only that. There were no manual iterations and no code written by me: what you see is what came out of that prompt.

The full prompt is in [`prompt.txt`](prompt.txt).

## Inspiration

I took a lot of inspiration from **[Noniv/abyssal-garden](https://github.com/Noniv/abyssal-garden)**.

## Play it online

<https://tomasocastagnino.github.io/zombie-shooter/>

## Running it locally

You need a browser with WebGPU support (a recent Chrome).

```bash
python3 -m http.server 8000
```

then open <http://localhost:8000>. You can also open `index.html` directly.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Mouse | Look (pointer lock) |
| Shift | Run |
| R | Reload |
| E | Toggle zoom |

## Constraints given to the model

- No Three.js, Babylon.js or other engines
- WebGPU rendering
- Everything procedural: no texture or model files, a single `index.html`
- Zero per-frame JS allocations (preallocated buffers)

## License

[MIT](LICENSE)
