# arena-assets

Assets 3D abiertos del prototipo de avatares de ARENA (Analysat), servidos por jsDelivr:

    https://cdn.jsdelivr.net/gh/analysat/arena-assets@vN/<ruta>

Cada tag (v1, v2…) es inmutable: el front apunta a uno fijo. Lo genera el pipeline del repo de
ARENA (`tools/assets/proto-assets.mjs`, `proto-scene.mjs`) y lo publica
`tools/assets/upload.mjs --target jsdelivr`; no se edita a mano.

Solo contiene material con licencia abierta (CC0, MIT con su aviso, Apache-2.0). Las fuentes,
autores y licencias de cada archivo están en [proto/CREDITS.md](proto/CREDITS.md); los avisos MIT en
`proto/LICENSE-*.txt`. Ver [LICENSE.md](LICENSE.md).
