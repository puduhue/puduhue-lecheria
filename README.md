# Puduhue Lechería

Desde el 09-12-2026 el check list de ordeña y el panel están en **Puduhue Terreno** (https://puduhue.github.io/puduhue-terreno/),
versión 268 en adelante, módulo «Ordeña». Esta dirección solo lleva allá:

- `index.html`: la dirección de los QR pegados en las salas (`?k=…`) abre Terreno con la misma clave de la sala. El teléfono conserva
  su sala y lo que tenga por enviar (Terreno usa el mismo almacenamiento del teléfono).
- `panel/index.html`: lleva a Terreno, donde las mismas personas ven «Ordeña» con su cuenta de Puduhue.
- **Servidor** (`servidor/worker.js`): sigue en uso. Cloudflare Worker que valida la clave de cada sala y guarda registros y fotos en
  OneDrive (`Apps de terreno / Check list ordeña`); atiende el panel (`/api/admin/*`) con la lista de autorizados. Se autentica ante
  Microsoft con certificado; la clave privada vive solo como secreto en Cloudflare, nunca en este repositorio. Se publica solo con
  GitHub Actions al cambiar `servidor/`. Desde la v13, puntos A13, A14 y B9 (con la temperatura de entrada y salida del pre-enfriador).

El código anterior de la app y del panel queda en el historial de este repositorio.
