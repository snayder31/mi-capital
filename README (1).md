# MI CAPITAL — Página web personal

Versión estática para publicar gratis con GitHub Pages. No requiere Firebase, base de datos ni servidor propio.

## Publicar en GitHub Pages

1. Inicia sesión en https://github.com/ y crea un repositorio nuevo.
2. Ponle un nombre, por ejemplo `mi-capital`.
3. Selecciona **Public** para que GitHub Pages gratuito pueda publicar el sitio. No subas información financiera real al repositorio: este proyecto contiene únicamente el código, pero el repositorio público será visible.
4. Dentro del repositorio, pulsa **Add file → Upload files**.
5. Descomprime el ZIP y sube el archivo `index.html` que está dentro de la carpeta `mi-capital-web`.
6. Pulsa **Commit changes**.
7. Entra a **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`, y guarda.
8. Espera a que GitHub publique el sitio. La dirección aparecerá en esa misma sección de Pages.

## Funciones incluidas

- Resumen mensual de ingresos, gastos y saldo.
- Sección independiente para registrar ingresos recibidos, como salario, quincena, pagos, trabajos extra, comisiones, ventas u otros.
- Consulta de los ingresos registrados durante el mes.
- Registro de movimientos y categorías.
- Recordatorios de pagos mensuales y estado pagado/vencido.
- Meta mensual de ahorro y presupuesto diario estimado.
- Alertas dentro de la página, consejos y gráficos.
- Notificaciones del navegador mientras la página esté abierta y tenga permiso.

## Importante sobre tus datos y notificaciones

- Los datos se guardan en `localStorage` del navegador. No se sincronizan entre celular y computador.
- Si borras los datos del sitio o cambias de navegador/dispositivo, puedes perder tus registros. Haz copias de seguridad por separado antes de limpiar el navegador.
- Las notificaciones del navegador funcionan mientras la página permanezca abierta. Esta versión no envía notificaciones con la página cerrada.
- GitHub Pages publica el código de la página; no guarda tus movimientos financieros en una cuenta privada. Aunque solo tú uses la página, si el repositorio es público otras personas pueden ver el código. No guardes datos personales en el repositorio.
