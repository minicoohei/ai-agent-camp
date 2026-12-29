---
description: Cuando el usuario dice /module-5-pptx-analyzer (ayuda a analizar la estructura de PPTX con pptx-analyzer en Module 5)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-5-pptx-analyzer`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 5: pptx-analyzer

El usuario está trabajando en el material "Module 5: Análisis de PPTX". Usa la skill pptx-analyzer (`analyze_pptx.py`) para analizar diapositivas, formas, marcadores de posición y estructura de texto de un PPTX.

## Pasos

1. Confirma el PPTX de destino. Ejemplos: `courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx` o la plantilla `.claude/skills/pptx-creator/templates/standard/template.pptx`.
2. Ejecuta el análisis indicando la carpeta de salida.

```bash
python skills/pptx-analyzer/scripts/analyze_pptx.py courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx --output-dir output/slides/analysis
```

3. Añade `--with-images` (convierte diapositivas en imágenes; requiere LibreOffice o similar) o `--with-gemini` (análisis semántico) si hace falta. `--with-gemini` envía el contenido del archivo a la API de Gemini, así que obtén antes la aprobación del usuario.
4. Indica dónde están `*_structure.json` y `*_structure.txt` y sus puntos clave.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- Conserva el PPTX original y guarda el resultado con otro nombre.

## Referencias

- Curso: `/es/course/module-5?slideId=analyzer-details` o `slideId=exercise-1`
- Skill: `.claude/skills/pptx-analyzer/` SKILL.md
