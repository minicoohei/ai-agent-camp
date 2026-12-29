---
description: Cuando el usuario dice /module-4-google-auth (ayuda con la autenticación de Google y las pruebas de Gmail y Calendar en Module 4 Lesson 4-1)
nonInteractiveMode: incompatible
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-google-auth`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Google Authentication Test (Lesson 4-1)

El usuario está trabajando en el material "Module 4: Prueba de autenticación". Ejecuta `gog` (gogcli) tú mismo e informa de los resultados. El usuario no necesita escribir en la terminal.

## Pasos

1. Comprueba la autenticación con `gog auth list`. Si no hay sesión, completa antes **`/module-4-gcp-quick`**.

```bash
gog auth list
```

2. Comprueba que se puede leer la bandeja de entrada.

```bash
gog gmail search "in:inbox newer_than:1d" --account <email>
```

3. Comprueba que se pueden leer los eventos.

```bash
gog calendar list --account <email> --days 1
```

4. Informa del éxito o fallo y de las cantidades. Si falla, compara con la configuración OAuth de `lesson-4-1-gcp-appendix`.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-1-auth` (p. ej., `/es/course/module-4?slideId=lesson-4-1-auth`)
