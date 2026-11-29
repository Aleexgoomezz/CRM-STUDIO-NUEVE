# Studio Nueve · CRM de peluquería

Aplicación académica de demostración para la práctica individual de CRM con IA.

## Estado de publicación

- URL pública de producción: https://crm-studio-nueve.vercel.app
- Proyecto Vercel: `crm-studio-nueve`
- Equipo Vercel: `CRM` (plan Hobby)
- Repositorio GitHub vinculado: `Aleexgoomezz/CRM-STUDIO-NUEVE`
- Despliegue de producción: `READY`; la URL pública devuelve HTTP 200.

**Importante sobre GitHub:** el proyecto Vercel está vinculado al repositorio, pero el despliegue que corrige el error 404 inicial se publicó directamente en Vercel. Para dejar también el código fuente del repositorio alineado con esta versión y cumplir completamente el flujo GitHub → Vercel, copia `index.html` y este `README.md` en la raíz del repositorio y haz `Commit changes` en `main`. Este es el único paso que requiere una acción en tu cuenta de GitHub.

## Funciones

- 20 clientes ficticios precargados en el código (15 activos y 5 inactivos).
- Búsqueda por nombre, email o teléfono y filtros de clientes activos/inactivos.
- Ficha individual e historial de servicios.
- Registro de ventas, importes y forma de pago (10 servicios de ejemplo por 707 €).
- 7 seguimientos de ejemplo: 6 pendientes y 1 completado.
- Indicadores y exportación de clientes y ventas a CSV.
- Persistencia local en el navegador mediante `localStorage`.

## Pruebas realizadas

La aplicación se probó en Chromium usando la misma fuente HTML incluida en el despliegue. Pasaron las comprobaciones de carga de los 20 clientes, KPIs iniciales, búsqueda, filtro de inactivos, apertura de ficha, alta de cliente, registro de una venta, creación y finalización de un seguimiento y exportación CSV. No se detectaron errores JavaScript. El conjunto inicial es 20 clientes, 10 servicios por 707 €, 6 tareas pendientes y 1 completada. Las pruebas que crean registros se ejecutan en un contexto de navegador aislado, por lo que no alteran los datos de demostración de otro usuario.

## Publicación y sincronización GitHub → Vercel

1. Descarga y descomprime el ZIP del proyecto web.
2. Abre `https://github.com/Aleexgoomezz/CRM-STUDIO-NUEVE`.
3. En el repositorio, pulsa **Add file → Upload files**.
4. Sube `index.html` y `README.md` directamente a la raíz del repositorio (no dentro de otra carpeta), reemplazando el archivo si GitHub lo solicita.
5. Pulsa **Commit changes** en la rama `main`.
6. Abre el proyecto `crm-studio-nueve` en Vercel y comprueba que el nuevo despliegue asociado al commit termine en `READY`.
7. Abre `https://crm-studio-nueve.vercel.app` en una ventana de incógnito.

Una vez hecho ese commit, cada actualización de `main` podrá generar un nuevo despliegue automático en Vercel. No compartas contraseñas ni tokens.

## Alcance y límites

- Agenda online, formulario web, WhatsApp/email, TPV y recordatorios externos aparecen en el mapa de sistemas como integraciones futuras; no están conectados en esta demo.
- Las ventas y las tareas se introducen manualmente dentro del CRM.
- Los cambios se guardan en el navegador donde se realizan; no se sincronizan entre dispositivos ni usuarios.
- Un navegador limpio carga los 20 perfiles ficticios desde el código.
- No introduzcas datos reales de clientes. Es un prototipo académico, sin autenticación ni base de datos central.
