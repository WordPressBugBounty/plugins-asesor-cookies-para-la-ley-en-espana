# Asesor de Cookies RGPD para normativa europea

Plugin para gestionar el consentimiento de cookies en WordPress mediante banner,
inventario, carga condicionada de scripts y protección de contenidos embebidos.

## Versión 1.0.51

- Tabla de política con desplazamiento horizontal y ajuste de nombres largos.
- Limpieza de cookies declaradas al rechazar categorías, incluidas _ga y _ga_*.
  Conserva cookies necesarias y de categorías aceptadas. El borrado se limita a
  cookies accesibles en el dominio y rutas de la página; excluye HttpOnly y
  cookies alojadas en dominios externos.

## Versión 1.0.50

- En pantallas muy pequeñas con el panel abierto, el texto del aviso tiene
  desplazamiento propio y la lista de categorías conserva un alto mínimo de
  120 px, aunque el texto legal sea largo.

## Versión 1.0.49

- Limita la altura del banner a la pantalla y da desplazamiento interno solo a
  la lista de categorías: aceptar, rechazar y guardar quedan siempre visibles en
  móvil con el panel abierto.
- Compacta márgenes y botones en móvil solo mientras el panel está abierto.
- Recarga la página al guardar si alguna categoría pasa de aceptada a rechazada,
  para que los contenidos ya cargados dejen de estar activos.

## Versión 1.0.48

- Añade catalán, valenciano, gallego, euskera y asturiano al banner, a sus
  botones, al enlace de la política y a las categorías de consentimiento.
- Distingue el locale valenciano `ca_valencia` del catalán general.
- Agrupa sus etiquetas visibles en el administrador con el prefijo `ES-`.

## Versión 1.0.47

- Añade italiano a la interfaz, al banner, a sus botones y a las categorías de
  consentimiento.

## Versión 1.0.46

- Muestra la versión instalada en el encabezado del administrador.
- Permite colocar el enlace oficial a la política dentro del texto del banner sin
  duplicarlo al final.
- Identifica Google Fonts en la auditoría como servicio externo sin cookies.
- Incorpora a la biblioteca la cookie técnica de Wordfence para usuarios
  autenticados y las principales cookies de WooCommerce.
- Presenta aceptar, rechazar y configurar con la misma relevancia visual.

La declaración de cookies documenta su uso, pero no las bloquea. El bloqueo
requiere controlar los scripts y contenidos embebidos que las crean.
