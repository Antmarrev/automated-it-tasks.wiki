# 🧠 report_generator.py
Este script genera un informe técnico completo del sistema, incluyendo información de hardware, uso de CPU, memoria, disco y los procesos que más memoria consumen.

---

## 📦 Requisitos
Python 3.8 o superior

Módulo externo: psutil
Se instala automáticamente con setup.bat o con:

```bash
pip install psutil
```

---

## ⚙️ Uso
Desde el directorio raíz del proyecto:

```bash
python scripts/report_generator.py
```
---

## 📁 Salida
Genera un archivo en la carpeta /reports/ con el nombre:

```
report_YYYY-MM-DD_HH-MM-SS.txt
```
Ejemplo:

```bash
reports/report_2025-08-04_09-12-23.txt
```

---

🧠 Contenido del informe
Nombre del equipo

Fecha y hora de ejecución

Sistema operativo, versión, arquitectura, procesador

Número de núcleos físicos y lógicos

Porcentaje de uso de CPU

Memoria total, usada, libre y porcentaje ocupado

Uso de disco en `/` (se adapta a `C:\` en Windows)

Top 5 procesos que más RAM consumen

---

## 💡 Notas
El informe se guarda automáticamente sin sobrescribir versiones anteriores

El script está diseñado solo para Windows, aunque puede adaptarse fácilmente a Linux si se requiere