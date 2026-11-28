# Dead Street — Zombie Shooter (WebGPU)

Un zombie shooter en tiempo real que corre en el navegador, renderizado con WebGPU y todo procedural, en un solo `index.html`.

## De dónde salió

Este proyecto **es solo una prueba de Gemini 4 Hydrogen**. Lo generé con **un único prompt** para ver cómo funcionaba el modelo y qué tan lejos llegaba solo con eso. No hubo iteraciones a mano ni código escrito por mí: lo que ves es lo que salió de ese prompt.

El prompt completo está en [`prompt.txt`](prompt.txt).

## Inspiración

Me inspiré bastante en **[Noniv/abyssal-garden](https://github.com/Noniv/abyssal-garden)**.

## Cómo correrlo

Necesitás un navegador con WebGPU (Chrome reciente).

```bash
python3 -m http.server 8000
```

y abrí <http://localhost:8000>. También se puede abrir `index.html` directamente.

## Controles

| Tecla | Acción |
|---|---|
| WASD | Moverse |
| Mouse | Mirar (pointer lock) |
| Shift | Correr |
| R | Recargar |
| E | Activar/desactivar zoom |

## Restricciones que se le pidieron al modelo

- Sin Three.js, Babylon.js ni otros motores
- Render con WebGPU
- Todo procedural: sin texturas ni modelos, un solo `index.html`
- Cero allocations por frame en JS (buffers preasignados)

## Jugarlo online

<https://tomasocastagnino.github.io/zombie-shooter/>

## Licencia

[MIT](LICENSE)
