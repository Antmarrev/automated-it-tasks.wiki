# 🧹 Script: clean_temp.py

Este script elimina archivos y carpetas temporales del sistema.

## 🛠️ Funcionalidad

- Detecta automáticamente la carpeta temporal del sistema operativo
- Elimina archivos y subcarpetas
- Muestra el número total de archivos eliminados y espacio liberado
- Incluye modo `--dry-run` para simulación sin borrar nada

## 💻 Uso

```bash
# Simulación (recomendado primero)
python scripts/clean_temp.py --dry-run

# Ejecución real
python scripts/clean_temp.py
```
---

## 🌍 Compatibilidad
✅ Windows
✅ Linux
✅ macOS

---

## 📎 Notas

Usa pathlib y argparse

Gestiona errores (archivos en uso, sin permisos)

Usa `sys.stdout.reconfigure()` para soportar emojis y UTF-8