# Banco de maquinaria departamental · Gobernación de Arauca

Página de consulta que abre el QR de las calcomanías del inventario.

- Cada calcomanía lleva el código de la codificación de la Gobernación, `SIGLA_INVENTARIO_NN` (`TR_CE_02`, `VQ_GR_05`…), y un QR a `https://maquinaria-arauca.github.io/?id=<código>`.
- `index.html` redirige a `07_PORTAL_QR/index.html` conservando el `?id=`.
- `07_PORTAL_QR/datos.js` se genera desde la Base Maestra (Excel). No editar a mano.
- `08_ARCHIVO_2014/` expedientes de entrega de 2014 (CEPROAR, UMA, UNGRD), comprimidos para web (150 ppp).
  Los originales en calidad completa están en el disco duro del proyecto.
