GESTIÓN DE GASTOS E INGRESOS — VERSIÓN INICIAL

Contenido:
- index.html: estructura de pantallas
- styles.css: diseño adaptable a teléfono y computadora
- app.js: IndexedDB, movimientos, cuentas, conversión y respaldos
- manifest.json: configuración PWA
- sw.js: caché para uso offline

BASE DE DATOS
IndexedDB local con tres almacenes:
1. accounts: id, name, type, currency, opening, createdAt
2. movements: id, type, description, amount, currency, accountId, accountName, category, date, notes, createdAt
3. settings: key, value (incluye usdToNio)

DECISIONES IMPORTANTES
- La aplicación inicia sin movimientos ni saldos importados.
- Se crean cuatro cuentas vacías con los nombres de las cuatro cuentas identificadas en el Excel original.
- El tipo de cambio inicial es C$36.45 por USD como valor provisional editable; no es una cotización en tiempo real.
- La conversión a córdobas se utiliza para mostrar totales comparables. Cada cuenta conserva su moneda y saldo original.
- Los movimientos se registran en la moneda de la cuenta seleccionada. Selecciona una cuenta de la misma moneda del movimiento.
- La información se guarda en el dispositivo. No hay sincronización entre dispositivos.

PARA PROBAR
La PWA y el Service Worker requieren localhost o HTTPS. En VS Code de escritorio, abre la carpeta y utiliza una extensión de servidor local (por ejemplo Live Server). En Android, publica la carpeta en un hosting HTTPS para instalarla desde Chrome.

ANTES DE USAR CON DINERO REAL
Verifica los saldos, configura el tipo de cambio que deseas utilizar y exporta respaldos con regularidad. Esta versión inicial no implementa transferencias entre cuentas, bloqueo con contraseña ni importación directa de Excel.
