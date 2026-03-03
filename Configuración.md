# Configuración

Guía completa de todas las opciones del archivo `config.json`.

## 📄 Estructura del Config

El archivo `config.json` tiene esta estructura:

```json
{
  "caldav": {
    "url": "https://nas.ejemplo.com:5001/caldav/Usuario/",
    "username": "usuario",
    "password": "contraseña",
    "verify_ssl": false
  },
  "sources": [
    {
      "calendar_name": "Mi Calendario",
      "url": "https://ejemplo.com/calendario.ics",
      "delete_removed_events": true
    }
  ],
  "log_file": "/ruta/al/sync.log"
}
```

---

## 🔐 Sección `caldav`

Configuración de conexión al servidor CalDAV de Synology.

### `url` (obligatorio)

**Tipo:** String  
**Formato:** `https://[host]:[puerto]/caldav/[usuario]/`

**Ejemplo:**
```json
"url": "https://midrive.myds.me:5001/caldav/Alex/"
```

**Notas:**
- El puerto por defecto es **5001** (HTTPS) o **5000** (HTTP)
- La barra final `/` es importante
- Usa tu **hostname de Synology** (`.local`, `.myds.me`, IP directa)

### `username` (obligatorio)

**Tipo:** String

Usuario de DSM con permisos en Calendar.

```json
"username": "alex"
```

### `password` (obligatorio)

**Tipo:** String

Contraseña del usuario o **App Password** si tienes 2FA activado.

**Con 2FA activado:**
1. DSM → **Account** → **Security** → **App Passwords**
2. Crear nuevo app password
3. Usar ese password aquí

```json
"password": "tu-app-password-generado"
```

### `verify_ssl` (opcional)

**Tipo:** Boolean  
**Default:** `true`

Verificar certificado SSL del servidor.

```json
"verify_ssl": false  // Para certificados autofirmados
```

**⚠️ Advertencia:** Solo desactivar para certificados autofirmados de confianza. Nunca en producción externa.

---

## 📅 Sección `sources`

Array de calendarios ICS a sincronizar.

### Ejemplo completo:

```json
"sources": [
  {
    "calendar_name": "Fórmula 1",
    "url": "https://example.com/f1-calendar.ics",
    "delete_removed_events": true
  },
  {
    "calendar_name": "Universidad",
    "url": "https://moodle.universidad.edu/calendar/export.php?auth=token123",
    "delete_removed_events": false
  },
  {
    "calendar_name": "Trabajo",
    "url": "https://outlook.office365.com/owa/calendar/shared.ics",
    "delete_removed_events": true
  }
]
```

### `calendar_name` (obligatorio)

**Tipo:** String

Nombre del calendario en Synology. Se creará automáticamente si no existe.

```json
"calendar_name": "Mi Calendario"
```

**Notas:**
- Debe ser único (no duplicar nombres)
- Visible en DSM Calendar y iOS Calendar
- Se respetan tildes, ñ y caracteres especiales

### `url` (obligatorio)

**Tipo:** String

URL pública del feed ICS/iCal.

**Ejemplos válidos:**

```json
// Calendario público
"url": "https://example.com/public-calendar.ics"

// Google Calendar (exportación pública)
"url": "https://calendar.google.com/calendar/ical/[ID]/public/basic.ics"

// Outlook/Office 365
"url": "https://outlook.office365.com/owa/calendar/[ID]/calendar.ics"

// Moodle
"url": "https://moodle.universidad.edu/calendar/export.php?userid=123&authtoken=abc"
```

### `delete_removed_events` (opcional)

**Tipo:** Boolean  
**Default:** `false`

Eliminar eventos que ya no están en el feed ICS.

```json
"delete_removed_events": true  // Sincronización bidireccional
"delete_removed_events": false // Solo agregar/actualizar
```

**Casos de uso:**

| Valor | Comportamiento | Usar cuando |
|-------|----------------|-------------|
| `true` | Sincroniza añadir, actualizar **y eliminar** | El feed es la fuente de verdad única |
| `false` | Solo añade y actualiza, nunca elimina | Quieres preservar eventos antiguos |

**⚠️ Advertencia con `true`:** Si el feed ICS se cae temporalmente, se eliminarán todos los eventos. Recomendado solo para feeds muy confiables.

---

## 📝 Sección `log_file` (opcional)

**Tipo:** String  
**Default:** Solo consola (stdout)

Ruta al archivo de log.

```json
"log_file": "/volume1/scripts/ics-sync/sync.log"
```

**Ejemplos por sistema:**

```json
// Linux/Mac
"log_file": "/var/log/ics-sync/sync.log"

// Windows
"log_file": "C:\\logs\\ics-sync\\sync.log"

// Synology NAS
"log_file": "/volume1/scripts/ics-sync/sync.log"
```

**Notas:**
- El directorio debe existir o tener permisos de creación
- Si falla, logging se hace solo a consola (no es error fatal)
- Recomendado para ejecuciones automáticas (cron / Task Scheduler)

---

## 📋 Ejemplos Completos

### Configuración Minimalista

```json
{
  "caldav": {
    "url": "https://nas.local:5001/caldav/usuario/",
    "username": "usuario",
    "password": "password123",
    "verify_ssl": false
  },
  "sources": [
    {
      "calendar_name": "F1",
      "url": "https://example.com/f1.ics"
    }
  ]
}
```

### Configuración Completa

```json
{
  "caldav": {
    "url": "https://midrive.myds.me:5001/caldav/Alex/",
    "username": "Alex",
    "password": "app-password-2fa-xyz",
    "verify_ssl": true
  },
  "sources": [
    {
      "calendar_name": "Fórmula 1",
      "url": "https://f1calendar.com/export/f1-calendar_spanish.ics",
      "delete_removed_events": true
    },
    {
      "calendar_name": "Universidad Carlemany",
      "url": "https://moodle.carlemany.edu/calendar/export.php?userid=123&authtoken=abc",
      "delete_removed_events": false
    },
    {
      "calendar_name": "Trabajo BBVA",
      "url": "https://outlook.office365.com/owa/calendar/shared/bbva123.ics",
      "delete_removed_events": true
    },
    {
      "calendar_name": "Fútbol Barça",
      "url": "https://fixtures.fcbarcelona.com/calendar.ics",
      "delete_removed_events": false
    }
  ],
  "log_file": "/volume1/scripts/ics-sync/sync.log"
}
```

---

## 🔒 Seguridad del Config

### ⚠️ Nunca Subir Credenciales

El archivo `config.json` contiene **credenciales en texto plano**. 

**Protección:**

```bash
# Agregar a .gitignore
echo "config.json" >> .gitignore

# Verificar que no está en Git
git status
```

### Template para Compartir

Crear `config.example.json` sin credenciales:

```json
{
  "caldav": {
    "url": "https://TU-NAS:5001/caldav/USUARIO/",
    "username": "TU_USUARIO",
    "password": "TU_PASSWORD_O_APP_PASSWORD",
    "verify_ssl": false
  },
  "sources": [
    {
      "calendar_name": "NOMBRE_CALENDARIO",
      "url": "https://ejemplo.com/calendario.ics",
      "delete_removed_events": false
    }
  ],
  "log_file": "/ruta/al/sync.log"
}
```

---

## ✅ Validación del Config

### Verificar sintaxis JSON

```bash
# Linux/Mac (con jq)
jq . config.json

# Python (cualquier sistema)
python -m json.tool config.json
```

### Test de conexión

```bash
python sync_ics_to_caldav.py --dry-run --verbose
```

**Salida esperada sin errores:**
```
[INFO] Connecting to CalDAV at https://nas:5001/caldav/usuario/ as 'usuario'
[INFO] CalDAV connection OK
[INFO] Created calendar via DSM API: 'Mi Calendario'
```

---

## 🐛 Troubleshooting

### Error: `json.decoder.JSONDecodeError`

**Causa:** Sintaxis JSON incorrecta (coma extra, comillas faltantes, etc.)

**Solución:**
```bash
python -m json.tool config.json
# Te mostrará la línea exacta del error
```

### Error: `CalDAV connection failed`

**Verificar:**
1. URL correcta (puerto, usuario, barra final)
2. Usuario/password correctos 3. CalDAV habilitado en DSM
4. Firewall permite puerto 5001
5. `verify_ssl: false` si usas certificado autofirmado

### Error: `DSM login failed (code 403)`

**Causa:** 2FA activado sin app password

**Solución:** Crear app password (ver [[Instalación]])

---

## 📚 Próximos Pasos

- [[Uso y Comandos]] - Ejecutar el sync
- [[Instalación en Synology NAS]] - Desplegar en el NAS
- [[Tareas Programadas]] - Automatizar la sincronización
- [[Troubleshooting]] - Solución de problemas

---

**¿Problemas?** Consulta [[Troubleshooting]] o abre un [Issue](https://github.com/Zoimback/Suscripcion_Synology_Calendar/issues).
