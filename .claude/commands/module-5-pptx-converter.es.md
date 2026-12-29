---
description: Cuando el usuario dice /module-5-pptx-converter (ayuda a convertir plantillas con pptx-converter en Module 5)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-5-pptx-converter`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 5: pptx-converter

El usuario está trabajando en el material "Module 5: Conversión de PPTX". Usa la skill pptx-converter (`pptx_converter.py`) para sustituir contenido conservando temas, animaciones y SmartArt, o para exportar la lista de elementos a YAML. Si `GEMINI_API_KEY` no está configurada, indica `/setup-api-key`.

## Pasos

1. Confirma el PPTX de origen y el nuevo tema. Ejemplo: `courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx`.
2. Lo habitual es convertir de una vez con `convert`. Envía el contenido del archivo a la API de Gemini, así que obtén aprobación antes de ejecutarlo.

```bash
python skills/pptx-converter/scripts/pptx_converter.py convert courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx --topic "<nuevo tema>" -o output/slides/converted.pptx
```

3. Para ver qué elementos se pueden sustituir, expórtalos a YAML con `extract`. Con `--no-gemini` se ejecuta en local.

```bash
python skills/pptx-converter/scripts/pptx_converter.py extract courses/aiagent/lesson03-core/module05-pptx/practice/data/sample-presentation.pptx -o output/slides/mapping.yaml --no-gemini
```

4. Indica la ruta de salida.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- Conserva el PPTX original y guarda el resultado con otro nombre.

## Referencias

- Curso: `/es/course/module-5?slideId=converter-details` o `slideId=exercise-2`
- Skill: `.claude/skills/pptx-converter/` SKILL.md
