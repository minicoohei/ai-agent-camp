---
description: "Lesson command"
chapter: "courses/aiagent/lesson03-core/module08-data-analysis"
duration: "~20 min"
prerequisites: ["start-0-3"]
level: "beginner"
tags: ["data", "marimo", "excel", "spreadsheet"]
nonInteractiveMode: deferred
---
# 🎓 Lesson 8-1: Importar datos de Excel y hojas de cálculo a Marimo

## 📍 Lo que hará en esta sesión

Bienvenido a **Lesson 8-1: Importar datos de Excel y hojas de cálculo a Marimo**.

| Elemento | Contenido |
|------|------|
| Objetivo | Cargar datos de una hoja de cálculo en un notebook de Marimo y revisar su contenido |
| Duración | ~20 min |
| Herramientas | pandas, openpyxl, marimo |
| Requisitos previos | Un entorno virtual de Python que funcione (no se necesita Google Cloud) |
| Página del curso | [Module 8: Análisis de datos](https://ai-agent.camp/es/course/module-8) como referencia paralela |

**Flujo de la sesión:**
1. Preparar el entorno
2. Crear datos ficticios de clientes
3. Cargarlos con pandas y revisarlos
4. Llevarlos a un notebook de Marimo

Al final de esta sesión podrá trabajar con los datos de su hoja de cálculo en Marimo.

> **⚠️ Manejo de datos**: Esta lección usa datos ficticios. Deje fuera los datos que identifiquen a personas reales.

> **💡 Consejo**: Si la respuesta de la IA se detiene, escriba "por favor continúe" para reanudarla.

---

## 🎯 Verificación de preparación

Primero verifiquemos que todo esté listo.

**Configuración de AskQuestion:**
```json
{
  "title": "🎯 Verificación previa a la sesión",
  "questions": [{
    "id": "readiness",
    "prompt": "¿Está listo/a?",
    "options": [
      {"id": "ready", "label": "¡Listo! Comencemos"},
      {"id": "check_prereq", "label": "Verificar requisitos previos"},
      {"id": "different_lesson", "label": "Ir a otra lección"}
    ]
  }]
}
```

(ready → Ir al Step 1)
(check_prereq → Ejecutar `python --version` y explicar el resultado)
(different_lesson → Mostrar lista de módulos)

---

## 🚀 Step 1: Preparar el entorno

Use AskQuestion para elegir "Continuar / Solo ver el ejemplo / Omitir".

**Configuración de AskQuestion:**
```json
{
  "title": "🚀 Step 1: Preparar el entorno",
  "questions": [{
    "id": "step_action",
    "prompt": "¿Qué desea hacer con este paso?",
    "options": [
      {"id": "practice", "label": "Continuar"},
      {"id": "review", "label": "Solo ver el ejemplo"},
      {"id": "skip", "label": "Omitir"}
    ]
  }]
}
```

**Indicaciones tras la selección:**

Active su entorno virtual y ejecute estos comandos.

```bash
python -m pip install marimo pandas openpyxl
marimo --version
python -c "import pandas, openpyxl; print(pandas.__version__, openpyxl.__version__)"
mkdir -p output/module8
```

**Resultado esperado:** Se instalan las tres bibliotecas y se muestran sus versiones.

---

## 🚀 Step 2: Crear datos ficticios de clientes

Use AskQuestion para elegir "Continuar / Solo ver el ejemplo / Omitir".

**Configuración de AskQuestion:**
```json
{
  "title": "🚀 Step 2: Crear datos ficticios de clientes",
  "questions": [{
    "id": "step_action",
    "prompt": "¿Qué desea hacer con este paso?",
    "options": [
      {"id": "practice", "label": "Continuar"},
      {"id": "review", "label": "Solo ver el ejemplo"},
      {"id": "skip", "label": "Omitir"}
    ]
  }]
}
```

**Indicaciones tras la selección:**

Cree `output/module8/customers.csv` con el siguiente contenido. Incluye a propósito un valor vacío y un duplicado.

```csv
customer_id,region,signup_date,orders,total_amount
C001,Norte,2026-01-15,3,12800
C002,Sur,2026-01-22,1,4500
C003,Norte,2026-02-03,5,31200
C004,Este,2026-02-18,2,
C005,Sur,2026-03-05,4,22400
C006,Este,2026-03-21,1,3900
C007,Norte,2026-04-02,6,45600
C008,Sur,2026-04-19,2,9800
C008,Sur,2026-04-19,2,9800
```

Después conviértalo también a formato Excel.

```bash
python -c "import pandas as pd; pd.read_csv('output/module8/customers.csv').to_excel('output/module8/customers.xlsx', sheet_name='customers', index=False)"
```

> **📝 Para hojas de cálculo**: En Google Sheets, guarde el archivo como `.xlsx` o `.csv` desde "Archivo > Descargar" y siga los mismos pasos. Si usa su propio archivo, elija datos ficticios o públicos.

**Resultado esperado:** `customers.csv` y `customers.xlsx` aparecen en `output/module8/`.

---

## 🚀 Step 3: Cargar con pandas y revisar

Use AskQuestion para elegir "Continuar / Solo ver el ejemplo / Omitir".

**Configuración de AskQuestion:**
```json
{
  "title": "🚀 Step 3: Cargar con pandas y revisar",
  "questions": [{
    "id": "step_action",
    "prompt": "¿Qué desea hacer con este paso?",
    "options": [
      {"id": "practice", "label": "Continuar"},
      {"id": "review", "label": "Solo ver el ejemplo"},
      {"id": "skip", "label": "Omitir"}
    ]
  }]
}
```

**Indicaciones tras la selección:**

Escriba este prompt.

```text
Carga output/module8/customers.xlsx con pandas.
Muestra lo siguiente en orden.
1. Las primeras 5 filas
2. info() (tipos de columna y valores vacíos)
3. describe()
4. La cantidad de valores duplicados en customer_id
```

**Resultado esperado:** Se cargan 9 filas. Encuentra 1 valor vacío en `total_amount` y 1 `customer_id` duplicado.

---

## 🚀 Step 4: Llevar los datos a un notebook de Marimo

Use AskQuestion para elegir "Continuar / Solo ver el ejemplo / Omitir".

**Configuración de AskQuestion:**
```json
{
  "title": "🚀 Step 4: Llevar los datos a un notebook de Marimo",
  "questions": [{
    "id": "step_action",
    "prompt": "¿Qué desea hacer con este paso?",
    "options": [
      {"id": "practice", "label": "Continuar"},
      {"id": "review", "label": "Solo ver el ejemplo"},
      {"id": "skip", "label": "Omitir"}
    ]
  }]
}
```

**Indicaciones tras la selección:**

Cree `output/module8/import_notebook.py` con el siguiente contenido.

```python
import marimo

app = marimo.App()


@app.cell
def _():
    import marimo as mo
    import pandas as pd
    return mo, pd


@app.cell
def _(mo, pd):
    raw = pd.read_excel(mo.notebook_dir() / "customers.xlsx", sheet_name="customers")
    raw
    return (raw,)


@app.cell
def _(mo, raw):
    mo.md(f"Filas: {len(raw)} / IDs duplicados: {raw['customer_id'].duplicated().sum()} / Importes vacíos: {raw['total_amount'].isna().sum()}")
    return


@app.cell
def _(raw):
    cleaned = raw.drop_duplicates(subset="customer_id")
    cleaned
    return (cleaned,)


@app.cell
def _(cleaned):
    by_region = cleaned.groupby("region", as_index=False)["total_amount"].sum()
    by_region
    return


if __name__ == "__main__":
    app.run()
```

Después ábralo en el navegador.

```bash
marimo edit output/module8/import_notebook.py
```

```text
Salida: output/module8/import_notebook.py
```

**Resultado esperado:** Verá la tabla cargada, la tabla sin duplicados y los totales por región.

---

## ⚠️ Problemas frecuentes y soluciones

### Problema 1: Aparece ModuleNotFoundError
**Causa:** El comando se ejecuta fuera del entorno virtual
**Prompt de solución:**
```text
Activa el entorno virtual y ejecuta python -m pip install marimo pandas openpyxl.
```

### Problema 2: No se encuentra el archivo
**Causa:** El notebook y los datos están en carpetas distintas
**Prompt de solución:**
```text
Lista el contenido de output/module8/ y comprueba que import_notebook.py y customers.xlsx estén en la misma carpeta.
```

### Problema 3: Aparece un error de variable redefinida
**Causa:** Marimo define cada variable en una sola celda
**Prompt de solución:**
```text
Revisa el nombre de la variable del error y cámbialo en una de las celdas.
```

---

## ✅ Punto de control
- [ ] Instaló las bibliotecas
- [ ] Creó los archivos CSV y Excel
- [ ] Encontró el valor vacío y el duplicado
- [ ] Abrió el notebook de Marimo y mostró las tablas

---

## ➡️ Siguientes pasos

En la Lesson 8-2 se conectará a BigQuery. La Lesson 8-2 usa un proyecto de Google Cloud.

**Configuración de AskQuestion:**
```json
{
  "title": "Elija el siguiente paso",
  "questions": [{
    "id": "next_step",
    "prompt": "Elija qué hacer a continuación",
    "options": [
      {"id": "next_auto", "label": "Iniciar siguiente sección (/next_lesson)"},
      {"id": "next_window", "label": "Iniciar en nueva ventana (/start-8-2)"},
      {"id": "finish", "label": "Terminar aquí"}
    ]
  }]
}
```

**Indicaciones tras la selección:**
- next_auto → /next_lesson
- next_window → Abrir nueva ventana con /start-8-2
- finish → Finalizar
