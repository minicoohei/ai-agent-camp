---
description: Cuando el usuario dice /module-4-gmail (ayuda con Gmail de Module 4 Lesson 4-3 usando gog gmail)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-gmail`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Gmail (Lesson 4-3)

El usuario está trabajando en el material "Module 4: Resumen de la mañana". Usa `gog gmail` para detectar correos sin respuesta, priorizarlos y redactar respuestas.

## Pasos

1. Confirma la cuenta y el número de días, y busca en la bandeja de entrada dentro de ese periodo. Para limitar los resultados, consulta cómo con `gog gmail search --help`.

```bash
gog gmail search "in:inbox newer_than:7d" --account <email>
```

2. Abre los hilos candidatos y marca como sin respuesta aquellos cuyo último mensaje es de la otra persona.

```bash
gog gmail thread get <threadId> --account <email>
```

3. Prioriza y muestra los borradores de respuesta en el chat. Para guardarlo como borrador en Gmail, revisa el uso con `gog gmail drafts create --help` y obtén aprobación antes de ejecutarlo.
4. Envía solo tras la aprobación del usuario. Muestra destinatarios, asunto y cuerpo, y revisa el uso con `gog gmail send --help`.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-3` (p. ej., `/es/course/module-4?slideId=lesson-4-3`)
