# Studio Nueve · CRM de peluquería

CRM académico de demostración para una pequeña peluquería. Es una aplicación estática de un único archivo HTML, sin dependencias ni servidor propio.

## Funciones
- 20 clientes ficticios precargados, con búsqueda y filtro por estado.
- Ficha individual e historial de servicios.
- Registro de servicios, importes y forma de pago.
- Seguimientos y recordatorios pendientes/completados.
- Indicadores de clientes, ingresos del mes, tareas pendientes y clientes inactivos.
- Exportación de clientes y ventas a CSV.
- Persistencia local en el navegador mediante `localStorage`.

## Probar en local
Abre `index.html` con Chrome, Edge o Firefox. No se necesita instalar nada.

## Publicar en Vercel mediante GitHub
1. Crea un repositorio nuevo en GitHub, por ejemplo `crm-studio-nueve`.
2. Sube `index.html` a la raíz del repositorio (puedes añadir también este README).
3. Entra en Vercel e inicia sesión con GitHub.
4. Pulsa **Add New → Project**, importa `crm-studio-nueve` y pulsa **Deploy**.
5. Vercel publicará la web y te dará una URL del tipo `https://crm-studio-nueve.vercel.app`.
6. Cada `git push` posterior vuelve a desplegar la web automáticamente.

No se necesita comando de build: es una web estática. Deja los ajustes de Framework Preset en **Other** y Build Command vacío.

## Importante para la demostración
- Los 20 clientes están escritos en el código y se cargan automáticamente en un navegador limpio.
- Los cambios manuales se guardan en el navegador utilizado; no se sincronizan entre dispositivos ni usuarios.
- Las conexiones con agenda, formulario web, WhatsApp, correo y TPV se representan en el mapa de sistemas como propuesta de integración. Esta versión no incorpora conexiones reales ni envía mensajes automáticamente.
- Todos los registros son inventados y no deben sustituirse por datos reales de clientes.
- Para volver al estado inicial, ejecuta `resetDemoData()` desde la consola del navegador y confirma la operación.
