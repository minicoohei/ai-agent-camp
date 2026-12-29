---
description: Cuando el usuario dice /module-5-pptx-creator (ayuda a generar PPTX con pptx-creator en Module 5)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-5-pptx-creator`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 5: pptx-creator

El usuario está trabajando en el material "Module 5: Generación de PPTX". Usa la skill pptx-creator (`pptx_creator.py`) para crear un esquema a partir de un tema y generar el PPTX. Si `GEMINI_API_KEY` no está configurada, indica `/setup-api-key`.

## Pasos

1. Confirma el tema, la plantilla (`simple` / `standard`), el número de diapositivas, el público y el idioma (`ja` / `en`) según el ejercicio.
2. Revisa primero el esquema con `--dry-run`. El tema se envía a la API de Gemini.

```bash
python skills/pptx-creator/scripts/pptx_creator.py --topic "<tema>" --template simple --slides 8 --audience business --language en --dry-run --save-outline output/slides/outline.yaml
```

3. Muestra el esquema, obtén aprobación y genera el PPTX.

```bash
python skills/pptx-creator/scripts/pptx_creator.py --outline output/slides/outline.yaml --template simple -o output/slides/deck.pptx
```

4. Indica la ruta de salida.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- Conserva el PPTX original y guarda el resultado con otro nombre.

## Referencias

- Curso: `/es/course/module-5?slideId=creator-details` o `slideId=exercise-3`
- Skill: `.claude/skills/pptx-creator/` SKILL.md
