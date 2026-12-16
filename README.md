# Puduhue Lechería

Desde el 09-12-2026 el check list de ordeña y el panel están en **Puduhue Terreno** (https://puduhue.github.io/puduhue-terreno/),
versión 268 en adelante, módulo «Ordeña». Esta dirección solo lleva allá:

- `index.html`: la dirección de los QR pegados en las salas (`?k=…`) abre Terreno con la misma clave de la sala. El teléfono conserva
  su sala y lo que tenga por enviar (Terreno usa el mismo almacenamiento del teléfono).
- `panel/index.html`: lleva a Terreno, donde las mismas personas ven «Ordeña» con su cuenta de Puduhue.
- **Servidor** (`servidor/worker.js`): sigue en uso. Cloudflare Worker que valida la clave de cada sala y guarda registros y fotos en
  OneDrive (`Apps de terreno / Check list ordeña`); atiende el panel (`/api/admin/*`) con la lista de autorizados. Se autentica ante
  Microsoft con certificado; la clave privada vive solo como secreto en Cloudflare, nunca en este repositorio. Se publica solo con
  GitHub Actions al cambiar `servidor/`. Desde la v13, puntos A13, A14 y B9 (con la temperatura de entrada y salida del pre-enfriador). Desde la v14: A15 (válvulas drenadoras, 4 fotos), varias fotos por punto (`fotos`), A14 solo los lunes AM, «Después de ordeñar» sin B1, B3 y B8, y el administrador del campo de cada sala (`administrador` en salas.json; sin él, el del último check list). Desde la v15: los hallazgos los cierra solo quien tiene `cierra: true` en `_datos/acceso.json` («Cierra hallazgos» en Permisos de Puduhue Terreno), con foto de la solución opcional (`POST /api/admin/foto`, `seguimiento.foto`). Desde la v16 (con la v284 de Terreno): A16, ordeñar con el generador (prueba semanal), solo los viernes en el turno AM desde el 18-12-2026, con las horas del horómetro (`medida: { horas }`). Desde la v17: sin A4 (equipo electrógeno) desde el 16-12-2026 (`QUITADOS_K`). Desde la v18: B10, cierre de la prueba del generador (viernes PM, desde el 18-12-2026), con `medida: { horas, inicio }` (las horas de la mañana). Desde la v19: el generador guarda también los kWh del medidor (`kwh`; en B10, `kwhIni` con los de la mañana).

El código anterior de la app y del panel queda en el historial de este repositorio.
