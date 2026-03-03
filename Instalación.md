# Instalación

Guía completa para instalar **ics-sync** en tu máquina local o servidor.

## 📋 Requisitos

### Software Necesario

- **Python 3.10+** ([Descargar](https://www.python.org/downloads/))
- **Git** ([Descargar](https://git-scm.com/downloads))
- **Synology DSM 7.0+** con Calendar package instalado
- Acceso a red del Synology NAS (puerto 5001 por defecto)

### Permisos en Synology

1. CalDAV habilitado: **Control Panel** → **Application Privileges** → **WebDAV CalDAV Server**
2. Usuario con permisos en Calendar
3. Si tienes 2FA activado: crear **App Password** en **Account** → **Security**

---

## 🚀 Instalación Local (Windows/Linux/Mac)

### Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/Zoimback/Suscripcion_Synology_Calendar.git
cd Suscripcion_Synology_Calendar
```

### Paso 2: Crear Entorno Virtual

**Linux/Mac:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

### Paso 3: Instalar Dependencias

```bash
pip install -r requirements.txt
```

Si prefieres instalar en modo editable (desarrollo):

```bash
pip install -e .
```

### Paso 4: Verificar Instalación

```bash
python sync_ics_to_caldav.py --help
```

Deberías ver el menú de ayuda con todas las opciones disponibles.

---

## 🔧 Configuración Inicial

### Crear archivo de configuración

```bash
# Copiar template
cp skills/synology-calendar-ics-sync/references/config-template.json config.json
```

### Editar config.json

```json
{
  "caldav": {
    "url": "https://tu-nas.ejemplo.com:5001/caldav/Usuario/",
    "username": "tu_usuario",
    "password": "tu_contraseña_o_app_password",
    "verify_ssl": false
  },
  "sources": [
    {
      "calendar_name": "Mi Calendario",
      "url": "https://ejemplo.com/mi-calendario.ics",
      "delete_removed_events": true
    }
  ],
  "log_file": "/ruta/al/sync.log"
}
```

Ver [[Configuración]] para detalles completos de cada opción.

---

## ✅ Prueba de Conexión

### Test básico (dry-run)

```bash
python sync_ics_to_caldav.py --dry-run --verbose
```

**Salida esperada:**

```
2026-03-03 10:30:00 [INFO] Connecting to CalDAV at https://nas.ejemplo.com:5001/caldav/Usuario/ as 'usuario'
2026-03-03 10:30:01 [INFO] CalDAV connection OK
2026-03-03 10:30:01 [INFO] [Mi Calendario] Fetching ICS from https://ejemplo.com/mi-calendario.ics
2026-03-03 10:30:02 [INFO] [Mi Calendario] Found 15 event(s) to sync
2026-03-03 10:30:02 [INFO] [Mi Calendario] DRY RUN — no changes will be made
2026-03-03 10:30:02 [INFO] Sync complete — total: created=0, updated=0, skipped=0, deleted=0, errors=0
```

### Sincronización real

```bash
python sync_ics_to_caldav.py
```

---

## 🐛 Troubleshooting de Instalación

### Error: `ModuleNotFoundError: No module named 'caldav'`

**Causa:** Dependencias no instaladas.

**Solución:**
```bash
pip install -r requirements.txt
```

### Error: `SSL: CERTIFICATE_VERIFY_FAILED`

**Causa:** Certificado autofirmado en el NAS.

**Solución:** En `config.json`:
```json
"verify_ssl": false
```

### Error: `DSM login failed (code 403)`

**Causa:** 2FA activado sin app password.

**Solución:** 
1. DSM → **Account** → **Security** → **App Passwords**
2. Crear nuevo app password
3. Usar ese password en `config.json`

### Error: `CalDAV connection failed`

**Causas posibles:**
- NAS no accesible en la red
- Puerto incorrecto (verificar 5001 o 5000)
- CalDAV no habilitado en DSM
- Usuario/contraseña incorrectos

**Verificación:**
```bash
curl -k https://tu-nas.ejemplo.com:5001/caldav/
```

---

## 🔄 Actualización

```bash
cd Suscripcion_Synology_Calendar
git pull origin main
pip install --upgrade -r requirements.txt
```

---

## 🗑️ Desinstalación

```bash
# Desactivar entorno virtual
deactivate

# Eliminar proyecto
cd ..
rm -rf Suscripcion_Synology_Calendar

# Opcional: eliminar calendarios del NAS
python delete_calendars.py --delete "Calendario1" "Calendario2"
```

---

## 📚 Próximos Pasos

- [[Configuración]] - Personalizar calendarios y opciones
- [[Uso y Comandos]] - Comandos disponibles
- [[Instalación en Synology NAS]] - Desplegar en el NAS directamente
- [[Troubleshooting]] - Solución de problemas comunes

---

**¿Problemas?** Abre un [Issue](https://github.com/Zoimback/Suscripcion_Synology_Calendar/issues) o consulta [[Troubleshooting]].
