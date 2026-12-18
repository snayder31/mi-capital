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

## Notificaciones y recordatorios

MI CAPITAL incluye alertas dentro de la página y notificaciones del navegador para:
- Pagos próximos a vencer, vencidos o que vencen hoy.
- Confirmación cuando registras un ingreso.
- Aviso cuando los gastos superan el 90 % de los ingresos del mes.
- Aviso cuando los gastos hormiga alcanzan el 10 % de los gastos.
- Hitos del 25 %, 50 %, 75 % y 100 % de la meta de ahorro.
- Recordatorio diario para registrar gastos, con hora configurable (por defecto 20:00).

Para activar las notificaciones, abre MI CAPITAL, pulsa **Activar notificaciones** y permite los avisos del navegador. El recordatorio diario se activa marcando su casilla y eligiendo una hora.

**Limitación:** al estar alojada como una página estática en GitHub Pages y no utilizar un servidor ni un servicio de notificaciones push, los avisos automáticos solo pueden salir mientras la página esté abierta en el navegador. Si la cierras, el navegador o el equipo se apagan, no se ejecutarán recordatorios en segundo plano.
