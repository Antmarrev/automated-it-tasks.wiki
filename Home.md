# 🧠 automated-it-tasks – Wiki

Repositorio de scripts reales para automatizar tareas comunes de IT.  
Este espacio documenta cada script, su uso, ejemplos y decisiones técnicas.

## 📄 Scripts documentados

- [🧹 Limpieza de temporales (`clean_temp.py`)](clean_temp)
- [📦 Instalador silencioso (`silent_installer.py`)](silent_installer)
- [💾 Backup automático (`backup_scheduler.py`)](backup_scheduler)
- [💽 Monitor de disco (`disk_monitor.py`)](disk_monitor)
- [🧠 Informe del sistema (`report_generator.py`)](report_generator)

---

## 🚀 Ejecución automática
El proyecto incluye dos utilidades para ejecutar todo de forma sencilla:

### ✅ `run_all.py`
Ejecuta todos los scripts del proyecto en orden:

```bash
python run_all.py
```
Para simular sin realizar cambios:
```bash
python run_all.py --dry-run
```

### ⚙️ `setup.bat`
Instalador automático para Windows:

Crea un entorno virtual (`venv`)

Instala las dependencias desde `requirements.txt`

Ejecuta automáticamente `run_all.py`

Se ejecuta con doble clic desde el explorador.
📌 Requiere tener Python 3.8 o superior instalado.

---

## 💡 Compatibilidad
⚠️ Proyecto exclusivo para sistemas Windows 10/11.
No es compatible con Linux ni macOS.