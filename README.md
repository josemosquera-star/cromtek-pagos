# cromtek-pagos

App web de Pagos de Cromtek (pestañas Pendientes, Cartola y Propuestas), publicada con GitHub Pages.

- Toda la información vive en la base (Supabase, esquema `pagos`) y solo se lee o cambia llamando funciones `pagos.pag_*`,
  que primero revisan que el usuario esté autorizado en `pagos.usuarios`.
- Este repositorio es público: aquí no van claves de servidor, tokens, correos de clientes ni datos.
  La clave que aparece en `index.html` es la clave publicable de Supabase, pública por diseño.
- En Laudus no se escribe desde la app: se escribe con los scripts de Pagos, solo lo aprobado, después del «PASA».
