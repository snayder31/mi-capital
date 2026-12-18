# MI CAPITAL — Finanzas personales

MI CAPITAL es una página web estática para organizar ingresos, gastos, pagos y ahorro. Se puede publicar gratis con GitHub Pages. No necesita Firebase, base de datos ni servidor propio.

## Publicar en GitHub Pages

1. Sube `index.html` y `README.md` directamente a la raíz del repositorio (no dentro de una carpeta).
2. En GitHub, abre **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. Espera a que GitHub Pages publique el sitio. La dirección aparecerá en esa misma sección.

## Funciones

- Resumen mensual de ingresos, gastos y saldo disponible.
- Pestaña **Ingresos** para registrar salario, quincena, pagos recibidos, trabajos extra, comisiones, ventas u otros ingresos.
- Historial de ingresos del mes.
- Registro de gastos y movimientos.
- Pagos mensuales y estado de pago.
- Meta de ahorro, presupuesto diario, alertas, gráficos y consejos.

## Cómo se guardan tus datos

- Los movimientos se guardan en el almacenamiento local (`localStorage`) del navegador que utilizas.
- No se sincronizan automáticamente entre dispositivos ni se guardan en GitHub.
- Si borras los datos del sitio o cambias de navegador/dispositivo, puedes perder los registros.
- Las notificaciones del navegador requieren permiso y que la página permanezca abierta.
- El repositorio público permite que otras personas vean el código. No subas datos financieros personales al repositorio.
