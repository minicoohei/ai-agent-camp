---
description: Cuando el usuario dice /module-4-gcp-quick (ayuda con la autenticación de gog con su propio JSON de OAuth en Module 4 Lesson 4-1)
nonInteractiveMode: incompatible
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-gcp-quick`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Google Authentication with gog (Lesson 4-1)

El usuario está trabajando en el material "Autenticación de Google (gog)" (`slideId=lesson-4-1-gcp`). Ejecuta `gog` (gogcli) tú mismo e informa de los resultados. El usuario no necesita escribir en la terminal.

Requisitos: el directorio de trabajo es la raíz del espacio del curso. El JSON del cliente OAuth es el del cliente de app de escritorio que el usuario creó en Google Cloud (diapositiva anterior `lesson-4-1-gcp-appendix`). Ruta de ejemplo: `credentials/my-google-workspace-oauth.json`.

## Pasos

1. Comprueba por orden si existe `gog` y el estado de autenticación, y resume el resultado.

```bash
gog --version
gog auth list
```

Si falta `gog`, instálalo con `brew install gogcli`. Sin Homebrew, descárgalo de https://github.com/steipete/gogcli/releases (usa esta URL porque hay otro repositorio con el mismo nombre).

2. Pregunta la ruta del JSON del cliente OAuth descargado. Si aún no existe, créalo con los pasos de `lesson-4-1-gcp-appendix`. No muestres el contenido del JSON.
3. Revisa el uso con `gog auth credentials set --help` y registra la ruta del JSON.

```bash
gog auth credentials set --help
```

4. Confirma la cuenta de Google que se usará y ejecuta esto.

```bash
gog auth add <email>
```

En el navegador, en la pantalla de app no verificada abre "Configuración avanzada" y continúa con el nombre de tu app; revisa el consentimiento básico y los permisos (Calendar, Gmail, Drive, etc.) y autoriza.

5. Confirma la cuenta con `gog auth list`. No vuelvas a añadir una cuenta ya registrada.
6. Después, usa **`/module-4-google-auth`** para comprobar Gmail y Calendar.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-1-gcp` (p. ej., `/es/course/module-4?slideId=lesson-4-1-gcp`)
