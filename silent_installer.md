# 📦 Script: silent_installer.py

Este script automatiza la instalación de software en Windows usando `winget`, permitiendo instalar varias aplicaciones desde una lista en `apps.txt`.  
Ideal para configurar rápidamente un equipo nuevo o instalar herramientas comunes.

---

## 🛠️ Funcionalidad

- Instalación silenciosa de apps con `winget`
- Soporte para modo `--dry-run` (simula instalación sin ejecutar)
- Verificación previa: omite apps ya instaladas
- Manejo de errores con mensajes claros (incluido cancelación manual)

---

## 📂 Requisitos

- Windows 10/11
- `winget` instalado y funcionando
- Python 3.x

---

## 📄 apps.txt

Lista de apps a instalar (una por línea). Ejemplo:

```txt
Google.Chrome
Mozilla.Firefox
Microsoft.VisualStudioCode
7zip.7zip
Git.Git
Notepad++.Notepad++
Puedes comentar líneas usando #.
```

---

## 💻 Uso del script
Simulación (dry run):
```bash
python scripts/silent_installer.py --dry-run
```
Instalación real:
```bash
python scripts/silent_installer.py
```

---

## 📎 Notas técnicas
Usa `winget install --id <ID> -e --silent`

Verifica instalación previa con `winget list --id`

Si el código de error es `2147943623`, se interpreta como instalación cancelada por el usuario

Codificación forzada a UTF-8 para compatibilidad con emojis y acentos

---

## 🧪 Resultado esperado
```yaml
[OMITIDA] Ya instalada: Microsoft.VisualStudioCode
[SIMULACION] Se instalaria: Git.Git
📦 Instalando Mozilla.Firefox...
✅ Mozilla.Firefox instalado correctamente
⚠️ Instalación cancelada por el usuario: Notepad++.Notepad++
```