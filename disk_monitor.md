# 💽 Script: disk_monitor.py

Este script monitoriza el uso de disco y clasifica el estado actual según umbrales definidos.  
Es útil para prever problemas de espacio en servidores o equipos locales.

---

## ⚙️ Funcionalidad

- Detecta el uso de disco del sistema (por defecto `C:\` en Windows o `/` en Linux/macOS)
- Evalúa el uso con semáforo:
  - 🟢 OK (< 85%)
  - 🟠 Advertencia (85–95%)
  - 🔴 Crítico (> 95%)
- Permite usar `--dry-run` para simular sin acción
- Compatible con Windows y Linux/macOS

---

## 💻 Uso del script

### Uso básico:

```bash
python scripts/disk_monitor.py
```
### Simulación:
```bash
python scripts/disk_monitor.py --dry-run
```
### Especificar ruta manualmente:
```bash
python scripts/disk_monitor.py --path D:\
```

---

## 📝 Ejemplo de salida
```yaml
💽 Uso de disco:
   Total: 476.94 GB
   Usado: 411.38 GB (86.27%)
   Estado: 🟠 ADVERTENCIA
```
---

## 📎 Notas técnicas
Usa `shutil.disk_usage(path)`

Convierte bytes a GB para mayor claridad

Ajusta automáticamente la ruta por defecto en Windows

Fuerza salida UTF-8 para compatibilidad con emojis
