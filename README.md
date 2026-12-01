# Stockfish 18 (WebAssembly): código fuente correspondiente

Este repositorio publica el **código fuente completo y correspondiente** del motor de ajedrez Stockfish que se
distribuye, como **programa independiente**, junto con el juego Ajedrez 3D (web y app Android). El juego no
contiene código de Stockfish: ejecuta el motor por separado (en un Web Worker) y se comunica con él únicamente
mediante el protocolo de texto UCI.

*English: complete corresponding source code of the Stockfish chess engine (WebAssembly build) that is
distributed as a separate program alongside the game. The game talks to it only through the UCI protocol.*

## Qué versión es

| | |
|---|---|
| Motor | Stockfish 18, compilado a WebAssembly por el proyecto [Stockfish.js](https://github.com/nmrugg/stockfish.js) |
| Versión | Stockfish.js **v18.0.8** (paquete npm `stockfish@18.0.8`) |
| Commit | [`93c994592dcf3b4b21052ab925e9b534df9c0918`](https://github.com/nmrugg/stockfish.js/commit/93c994592dcf3b4b21052ab925e9b534df9c0918) (etiqueta `v18.0.8`) |
| Variante distribuida | *lite*, un solo hilo: `stockfish-18-lite-single.js` + `stockfish-18-lite-single.wasm` |
| Red NNUE | `nn-9067e33176e8.nnue` (incrustada en el `.wasm`) |
| Compilador | Emscripten **3.1.7** (`emsdk`), Node.js para el script de compilación |
| Licencia | GNU General Public License v3 (ver `COPYING`) |

Las sumas SHA-256 de los archivos distribuidos y de la red están en `SHA256SUMS`.

## Contenido

- `fuente/`: el árbol de Stockfish.js en el commit indicado, **sin cambios** (código C++ de Stockfish en
  `fuente/src/`, código de Emscripten en `fuente/src/emscripten/`, script de compilación `fuente/build.js`,
  avisos de autores y copyright en `fuente/AUTHORS`, `fuente/Copying.txt` y en la cabecera de cada archivo).
  Incluye `fuente/node_modules/uglify-js` (BSD-2-Clause) porque así viene en el repositorio original y lo usa
  el script de compilación.
- `red-nnue/nn-9067e33176e8.nnue`: la red neuronal que la variante *lite* lleva incrustada. Los 12 primeros
  caracteres hexadecimales de su SHA-256 coinciden con su nombre, como en todas las redes de Stockfish.
- `parches/`: parches propios. **No hay ninguno**: el motor se distribuye exactamente como lo publica
  Stockfish.js.
- `COPYING`: texto completo de la licencia GPL-3.0.
- `SHA256SUMS`: sumas de los archivos distribuidos.

## Cómo reconstruir el `.wasm` y el `.js` paso a paso

Probado con Linux o macOS; en Windows, usar WSL.

1. Instalar Node.js (18 o posterior), `git`, `make` y Python 3.
2. Instalar Emscripten 3.1.7:
   ```bash
   git clone https://github.com/emscripten-core/emsdk.git
   cd emsdk
   ./emsdk install 3.1.7
   ./emsdk activate 3.1.7
   source ./emsdk_env.sh
   emcc --version   # debe decir 3.1.7
   cd ..
   ```
3. Poner la red NNUE junto al código (el script la busca en `src/` y comprueba su suma; si no está, intenta
   descargarla de `https://tests.stockfishchess.org/api/nn/nn-9067e33176e8.nnue`):
   ```bash
   cp red-nnue/nn-9067e33176e8.nnue fuente/src/
   ```
4. Compilar la variante *lite* de un hilo:
   ```bash
   cd fuente
   node build.js --single-threaded --lite -f
   ```
   (equivale a `npm run build-single-lite`; `node build.js --help` muestra todas las opciones y
   `node build.js --all` compila todas las variantes).
5. El resultado queda en `fuente/bin/` (`stockfish-18-lite-single.js` y `stockfish-18-lite-single.wasm`). Compara
   con `SHA256SUMS`:
   ```bash
   sha256sum bin/stockfish-18-lite-single.js bin/stockfish-18-lite-single.wasm
   ```
   El comportamiento del motor es el mismo; la suma puede variar si cambian la fecha (el año aparece en el aviso de
   copyright del `.js`) o el entorno de compilación.

También se pueden obtener los archivos ya compilados del paquete npm `stockfish@18.0.8` (carpeta `bin/`) o de la
[versión v18.0.0 en GitHub](https://github.com/nmrugg/stockfish.js/releases/tag/v18.0.0).

## Cómo lo usa el juego

El juego carga `stockfish-18-lite-single.js` como un Web Worker (pasándole la dirección del `.wasm` tras `#`), le
envía comandos UCI con `postMessage` (`uci`, `setoption …`, `position fen …`, `go depth …`) y lee las
respuestas UCI (`bestmove …`, `info …`). Puedes sustituir el motor por tu propia versión modificada: basta con
reemplazar esos dos archivos por los que compiles.

## Avisos de copyright y licencia

- Stockfish: © T. Romstad, M. Costalba, J. Kiiski, G. Linscott y los demás autores de Stockfish
  (ver `fuente/AUTHORS`). https://github.com/official-stockfish/Stockfish
- Stockfish.js: © 2026 Chess.com, LLC. https://github.com/nmrugg/stockfish.js
- Red NNUE `nn-9067e33176e8`: Linmiao Xu (linrock) y el proyecto Stockfish.

Stockfish es software libre: puedes redistribuirlo y/o modificarlo bajo los términos de la GNU General Public
License publicada por la Free Software Foundation, versión 3 de la licencia o (a tu elección) cualquier versión
posterior. Se distribuye con la esperanza de que sea útil, pero SIN NINGUNA GARANTÍA. Ver `COPYING`.
