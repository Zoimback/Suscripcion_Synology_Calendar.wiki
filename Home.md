# Bienvenido a la Wiki de Synology Calendar ICS Sync

Esta wiki contiene documentación completa sobre el proyecto **ics-sync**, una herramienta para sincronizar calendarios externos (feeds ICS/iCal) con Synology Calendar vía CalDAV.

## 📚 Contenido

### Guías de Usuario

- **[[Instalación]]** - Cómo instalar y configurar el proyecto
- **[[Configuración]]** - Configuración detallada del archivo `config.json`
- **[[Uso y Comandos]]** - Comandos disponibles y ejemplos de uso
- **[[Troubleshooting]]** - Solución de problemas comunes

### Documentación Técnica

- **[[Arquitectura]]** - Estructura interna del proyecto y diseño
- **[[Calendarios Invisibles]]** - Problema específico de Synology y su solución
- **[[API y Desarrollo]]** - Guía para desarrolladores y API interna

### Deployment

- **[[Instalación en Synology NAS]]** - Guía paso a paso para desplegar en el NAS
- **[[Tareas Programadas]]** - Configuración de sincronización automática

---

## ✨ Características Principales

- ✅ **Sincronización automática** de múltiples feeds ICS
- ✅ **Creación inteligente de calendarios** usando DSM API (visibles en la interfaz web)
- ✅ **Soporte completo para eventos recurrentes** (RRULE + RECURRENCE-ID)
- ✅ **Manejo de quirks de Google Calendar** (UIDs modificados, masters duplicados)
- ✅ **Reintentos automáticos** con backoff exponencial
- ✅ **Modo dry-run** para pruebas seguras

---

## 🚀 Inicio Rápido

```bash
# 1. Clonar repositorio
git clone https://github.com/Zoimback/Suscripcion_Synology_Calendar.git
cd Suscripcion_Synology_Calendar

# 2. Crear entorno virtual
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Configurar
cp skills/synology-calendar-ics-sync/references/config-template.json config.json
# Editar config.json con tus credenciales

# 5. Ejecutar
python sync_ics_to_caldav.py --dry-run
```

Ver [[Instalación]] para una guía completa.

---

## ⚠️ Problemas Conocidos

### Calendarios Invisibles

Si tus calendarios aparecen en clientes CalDAV (Outlook, Thunderbird) pero **NO** en la interfaz web de Synology Calendar, consulta la página [[Calendarios Invisibles]] para entender y resolver este problema.

**Resumen:** Los calendarios creados con `caldav.make_calendar()` son invisibles en DSM. Este proyecto soluciona el problema creando calendarios vía DSM API primero.

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas!

1. Fork el proyecto
2. Crea una feature branch
3. Commit tus cambios
4. Push y abre un Pull Request

---

## 📞 Soporte

- 🐛 [Issues](https://github.com/Zoimback/Suscripcion_Synology_Calendar/issues)
- 💬 [Discussions](https://github.com/Zoimback/Suscripcion_Synology_Calendar/discussions)
- 📧 Email: rgalexmv@gmail.com

---

**Última actualización:** Marzo 2026
