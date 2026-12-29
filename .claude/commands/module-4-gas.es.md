---
description: Cuando el usuario dice /module-4-gas (ayuda con la integración de GAS y clasp de Module 4 Lesson 4-6)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-gas`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: GAS / clasp (Lesson 4-6)

El usuario está trabajando en el material "Module 4: Automatización de tareas rutinarias". Usa la skill `gas-clasp-ops` y `clasp` para crear proyectos, hacer push y desplegar.

## Pasos

1. Comprueba que `clasp` esté disponible. Si no hay sesión, guía el inicio de sesión.

```bash
npx -y @google/clasp --help
npx -y @google/clasp login
```

2. Para crear un proyecto independiente nuevo, revisa el comando de creación con `npx -y @google/clasp --help`, muestra lo que se creará y obtén aprobación antes de ejecutarlo.
3. Para proyectos existentes, lístalos y confirma el destino con un dry run.

```bash
python skills/gas-clasp-ops/scripts/clasp_ops.py --list
python skills/gas-clasp-ops/scripts/clasp_ops.py push --project <carpeta> --dry-run
```

4. Muestra el destino y los cambios, obtén aprobación y haz push. Pide otra aprobación para desplegar.

```bash
python skills/gas-clasp-ops/scripts/clasp_ops.py push --project <carpeta>
python skills/gas-clasp-ops/scripts/clasp_ops.py deploy --project <carpeta>
```

5. Añade activadores y ejecuciones programadas paso a paso, siguiendo el ejercicio final del curso.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-6` (p. ej., `/es/course/module-4?slideId=lesson-4-6`)
- Skill: `.claude/skills/gas-clasp-ops/` SKILL.md
