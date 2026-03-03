# Uso y Comandos

Guía completa de todos los comandos y opciones disponibles en **ics-sync**.

## 🚀 Comando Principal: sync_ics_to_caldav.py

### Sintaxis

```bash
python sync_ics_to_caldav.py [opciones]
```

### Opciones Disponibles

| Opción | Descripción | Default |
|--------|-------------|---------|
| `--config PATH` | Ruta al archivo de configuración | `config.json` |
| `--dry-run` | Simular sin escribir cambios | `false` |
| `--verbose` | Logging detallado (DEBUG) | `false` (INFO) |
| `--help` | Mostrar ayuda | - |

---

## 📖 Ejemplos de Uso

### Sincronización Básica

```bash
# Sincronizar todos los calendarios del config.json
python sync_ics_to_caldav.py
```

**Salida típica:**
```
2026-03-03 10:30:00 [INFO] Connecting to CalDAV at https://nas:5001/caldav/usuario/
2026-03-03 10:30:01 [INFO] CalDAV connection OK
2026-03-03 10:30:01 [INFO] Created calendar via DSM API: 'Fórmula 1'
2026-03-03 10:30:02 [INFO] [Fórmula 1] Fetching ICS from https://example.com/f1.ics
2026-03-03 10:30:03 [INFO] [Fórmula 1] Found 23 event(s) to sync
2026-03-03 10:30:15 [INFO] [Fórmula 1] Done — created=23, updated=0, skipped=0, deleted=0, errors=0
2026-03-03 10:30:15 [INFO] Sync complete — total: created=23, updated=0, skipped=0, deleted=0, errors=0
```

### Dry-Run (Simulación)

```bash
# Ver qué cambios se harían SIN aplicarlos
python sync_ics_to_caldav.py --dry-run
```

**Útil para:**
- Verificar que el config es correcto
- Ver cuántos eventos se sincronizarían
- Probar antes de ejecutar en producción

**Salida:**
```
[INFO] [Fórmula 1] Found 23 event(s) to sync
[INFO] [Fórmula 1] DRY RUN — no changes will be made
```

### Verbose Logging

```bash
# Ver logs detallados (DEBUG level)
python sync_ics_to_caldav.py --verbose
```

**Salida incluye:**
```
[DEBUG] Found calendar: 'Fórmula 1'
[DEBUG] [Fórmula 1] Created UID=abc123 (1 component(s))
[DEBUG] [Fórmula 1] Updated UID=def456 (3 component(s))
[DEBUG] [Fórmula 1] Skipped UID=ghi789
```

### Config Personalizado

```bash
# Usar un archivo de configuración diferente
python sync_ics_to_caldav.py --config /path/to/my-config.json
```

### Combinación de Opciones

```bash
# Dry-run verbose con config personalizado
python sync_ics_to_caldav.py --config production.json --dry-run --verbose
```

---

## 🗑️ Gestión de Calendarios: delete_calendars.py

Script auxiliar para listar y eliminar calendarios via DSM API.

### Listar Todos los Calendarios

```bash
python delete_calendars.py --list
```

**Salida:**
```
Connecting to https://nas:5001 ...
Login OK

Calendars on your Synology (12 total):
--------------------------------------------------
  * Anti Procrastinación
  * Colegas
  * Fórmula 1
  * Fórmula 2
  * Fútbol Barsa
  * Gym
  * Inbox
  * Trabajo Accenture
  * Trabajo BBVA
  * Universidad Carlemany
  * Vacaciones
  * rgalexmv@gmail.com
--------------------------------------------------
```

### Eliminar Calendarios

```bash
# Eliminar calendarios específicos por nombre exacto
python delete_calendars.py --delete "Fórmula 1" "Fórmula 2"
```

**Proceso:**
1. Busca los calendarios por nombre exacto
2. Muestra los encontrados
3. Pide confirmación (debes escribir "si")
4. Elimina permanentemente

**Salida:**
```
Calendars to delete:
  * 'Fórmula 1'
  * 'Fórmula 2'

Confirm PERMANENT deletion? Type 'si' to proceed: si
  [OK] 'Fórmula 1'
  [OK] 'Fórmula 2'

Done.
```

### Dry-Run para Eliminación

```bash
# Ver qué se eliminaría SIN ejecutar
python delete_calendars.py --delete "Test Calendar" --dry-run
```

**Salida:**
```
Calendars to delete:
  * 'Test Calendar'

[DRY RUN] Nothing deleted. Remove --dry-run to execute.
```

### Opciones de delete_calendars.py

| Opción | Descripción |
|--------|-------------|
| `--config PATH` | Archivo de configuración (default: `config.json`) |
| `--list` | Listar todos los calendarios |
| `--delete NOMBRE [NOMBRE...]` | Eliminar calendarios por nombre exacto |
| `--dry-run` | Simular eliminación sin ejecutar |

---

## 🔄 Ejecución Automática

### Linux/Mac (Cron)

```bash
# Editar crontab
crontab -e

# Sincronizar cada 6 horas
0 */6 * * * cd /path/to/ics-sync && .venv/bin/python sync_ics_to_caldav.py >> /var/log/ics-sync.log 2>&1
```

### Windows (Task Scheduler)

Ver [[Tareas Programadas]] para guía detallada.

### Synology NAS (Task Scheduler)

Ver [[Instalación en Synology NAS]] para configuración completa.

---

## 📊 Interpretación de Logs

###Estadísticas de Sync

```
[INFO] Sync complete — total: created=5, updated=3, skipped=10, deleted=2, errors=0
```

| Métrica | Significado |
|---------|-------------|
| `created` | Eventos nuevos agregados |
| `updated` | Eventos modificados |
| `skipped` | Eventos sin cambios |
| `deleted` | Eventos eliminados (si `delete_removed_events: true`) |
| `errors` | Errores durante el proceso |

### Niveles de Log

| Nivel | Cuándo aparece | Ejemplo |
|-------|----------------|---------|
| `[INFO]` | Operaciones normales | `[INFO] CalDAV connection OK` |
| `[DEBUG]` | Detalles internos (solo con `--verbose`) | `[DEBUG] Updated UID=abc123` |
| `[WARNING]` | Problemas no fatales | `[WARNING] DSM pre-flight skipped` |
| `[ERROR]` | Errores que impiden operación | `[ERROR] Failed to fetch ICS` |

---

## 🐛 Troubleshooting de Comandos

### Error: `ModuleNotFoundError`

```bash
# Activar entorno virtual primero
source .venv/bin/activate  # Linux/Mac
.\.venv\Scripts\Activate.ps1  # Windows
```

### Error: `FileNotFoundError: config.json`

```bash
# Verificar que estás en el directorio correcto
cd /path/to/ics-sync

# O especificar ruta completa
python sync_ics_to_caldav.py --config /full/path/to/config.json
```

### Error: `Exit code 1`

Revisa el último log para ver el error específico:

```bash
# Ver últimas líneas del log
tail -50 sync.log

# Ejecutar con verbose para más detalles
python sync_ics_to_caldav.py --verbose
```

### Calendarios no se crean

**Causas comunes:**
1. Usuario sin permisos en Calendar
2. CalDAV no habilitado en DSM
3. 2FA sin app password
4. Nombre de calendario duplicado

**Solución:**
```bash
# Verificar con dry-run verbose
python sync_ics_to_caldav.py --dry-run --verbose
```

---

## 🎯 Casos de Uso Comunes

### 1. Primera Ejecución

```bash
# Verificar configuración
python -m json.tool config.json

# Dry-run para validar
python sync_ics_to_caldav.py --dry-run --verbose

# Ejecución real
python sync_ics_to_caldav.py
```

### 2. Actualización Diaria

```bash
# Sin verbose (logging mínimo)
python sync_ics_to_caldav.py >> /var/log/ics-sync.log 2>&1
```

### 3. Debug de Problemas

```bash
# Máximo detalle
python sync_ics_to_caldav.py --verbose 2>&1 | tee debug.log
```

### 4. Limpieza de Calendarios Antiguos

```bash
# Listar todos
python delete_calendars.py --list

# Eliminar obsoletos
python delete_calendars.py --delete "Old Calendar 1" "Old Calendar 2"
```

### 5. Migración a Nuevo Config

```bash
# Backup del config actual
cp config.json config.json.bak

# Editar nuevo config
nano config.json

# Test con dry-run
python sync_ics_to_caldav.py --config config.json --dry-run

# Aplicar
python sync_ics_to_caldav.py
```

---

## 📚 Ver También

- [[Configuración]] - Opciones del config.json
- [[Instalación en Synology NAS]] - Desplegar en el NAS
- [[Tareas Programadas]] - Automatizar ejecución
- [[Troubleshooting]] - Solución de problemas

---

**¿Dudas?** Consulta [[Troubleshooting]] o abre un [Issue](https://github.com/Zoimback/Suscripcion_Synology_Calendar/issues).
