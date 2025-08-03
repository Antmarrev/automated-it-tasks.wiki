# 💾 Script: backup_scheduler.py

Este script automatiza la creación de backups de carpetas locales en intervalos definidos o mediante ejecución manual.  
Crea una copia completa con timestamp y guarda un registro de cada ejecución en un archivo de log.

---

## ⚙️ Funcionalidad

- Copia el contenido de una carpeta origen a una carpeta destino
- Crea una subcarpeta con fecha y hora (`backup_YYYY-MM-DD_HH-MM-SS`)
- Soporte para `--dry-run` (simula sin copiar)
- Guarda un log con cada intento (éxito o error)

---

## 📁 Archivos

- `scripts/backup_scheduler.py` → script principal
- `backup_config.json` → configuración (origen y destino)
- `backup_log.txt` → log de ejecuciones (se genera automáticamente)

---

## 📂 backup_config.json

```json
{
  "origen": "C:/ruta/a/origen",
  "destino": "C:/ruta/a/destino"
}
```

---

## 💻 Uso del script
Simulación:
```bash
python scripts/backup_scheduler.py --dry-run
```
Ejecución real:
```bash
python scripts/backup_scheduler.py
```

---

## 📎 Notas técnicas
Usa `shutil.copytree` para copiar la estructura completa

El timestamp en el nombre permite backups múltiples sin sobreescritura

Los errores y confirmaciones se registran en `backup_log.txt`

Usa UTF-8 para evitar problemas con acentos

---

## 📌 Ejemplo de log
```yaml
[2025-08-02 10:30:17] Backup creado: C:/Backups/backup_2025-08-02_10-30-17
[2025-08-02 10:33:40] ERROR al crear backup: No such file or directory
```