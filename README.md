# Norden — simulación financiera
1. Instala Node.js 22 o superior y VS Code. Abre esta carpeta.
2. Crea un cluster MongoDB Atlas, un usuario de base de datos y autoriza tu IP en Network Access. Copia la URI de Drivers / Node.js, incluyendo la base norden y la contraseña codificada para URL.
3. Copia .env.example a .env. Completa la URI, correo y contraseña de administrador (mínimo 12 caracteres). Genera JWT_SECRET con `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
4. Ejecuta npm install y npm start. Abre http://localhost:3000.
5. Registra una cuenta ficticia, apruébala desde el administrador y prueba saldos, solicitudes y mensajes. Las transferencias son débitos simulados sin destinatario real. El soporte consulta mensajes cada cinco segundos, no usa Socket.IO.
6. Para Render: sube los archivos a GitHub privado, nunca .env. Crea un Blueprint desde render.yaml y configura las variables. Autoriza las IP de salida de Render en Atlas. Usa HTTPS. Revisa costes antes de confirmar.

Prototipo educativo: no usar datos personales reales ni dinero real. No se ha probado contra Atlas ni desplegado. Falta revisión de seguridad, recuperación de contraseñas, auditoría completa y pruebas de integración. El administrador se crea al primer arranque; cambiar la variable de contraseña no cambia una cuenta existente. Los tokens permanecen en memoria del navegador y caducan en dos horas.

## Versión 5.0 preliminar
Incluye manifiesto PWA e iconos, tema oscuro, ocultación del saldo, búsqueda y filtros de movimientos y detalles. La PWA requiere HTTPS o localhost; no ofrece operaciones sin conexión. Se conserva la identificación de simulación. Pendientes: Socket.IO, perfil, cambio de contraseña, auditoría, notificaciones y gráficos. No se han ejecutado pruebas con Atlas ni dispositivos reales.

## 5.1
Cuenta de prueba numérica (se almacena con prefijo TEST-), sesión por pestaña hasta expiración, recarga táctil, perfil, cambio de contraseña, auditoría de nuevas operaciones y gráficos. Los créditos anteriores no se reconstruyen. Chat sigue por sondeo. Probar con Atlas antes de desplegar.

## 5.2
Socket.IO autenticado para avisos de actualización; mensajes persistidos por HTTP. Notificaciones internas de saldo virtual, resolución de transferencias y respuestas de soporte, guardadas en MongoDB. Sin Web Push. Una instancia de Render; para múltiples instancias se necesita un adaptador compartido. PWA existente; instalación no verificada. Pruebas de sintaxis únicamente; probar integración con Atlas antes de publicar.

## 5.3
Identificador numérico de práctica editable por administrador, mostrado con prefijo TEST-. Ventana de datos de cuenta con copia identificada como simulación. Filtros de auditoría por ID, acción y fechas UTC (máximo 200). Se conservan modelos y configuración. Pruebas de sintaxis únicamente; verificar MongoDB, Socket.IO y PWA antes de desplegar.

## 5.4
PIN opcional como segundo paso junto con contraseña; configurar desde Perfil. Presencia y escritura por Socket.IO. Diseño renovado. Pruebas de integración pendientes.

## 5.5
PIN separado con desafío de cinco minutos, límite de intentos por IP, bloqueo administrativo, confirmación de práctica, iconos de ojo y perfil, cierre local por inactividad de 15 minutos. Sin pruebas de integración.

## 5.6 preliminar
Dashboard, búsqueda, ajuste virtual con motivo, límite por operación, mantenimiento HTTP, revocación global por cliente y exportación CSV de clientes, operaciones y auditoría reciente. Ajustes visuales de tarjeta y accesos rápidos. Pendientes: roles separados, sesiones individuales, límites diarios/mensuales, backups gestionados en Atlas, mantenimiento completo de sockets, rediseño integral y pruebas de integración. No desplegar sobre datos importantes sin respaldo y pruebas. Los importes se almacenan en céntimos virtuales. No incluye credenciales.
