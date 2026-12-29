---
description: Cuando el usuario dice /module-4-gcp-appendix (ayuda con los pasos de la consola de GCP de Module 4 mediante una lista)
nonInteractiveMode: incompatible
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-gcp-appendix`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Running GCP Yourself (Appendix)

El usuario está trabajando en el material "Module 4: Para quienes quieren gestionar GCP por su cuenta" (`slideId=lesson-4-1-gcp-appendix`). El usuario maneja Google Cloud Console en el navegador. Ayúdale con una lista para cada paso, resolución de problemas y explicaciones breves de los términos.

## Pasos

1. **Proyecto y API**: Confirma que el proyecto existe y que las API de Gmail, Calendar, Drive, Sheets y Google Docs están habilitadas.
2. **Facturación**: Confirma que hay una cuenta de facturación vinculada al proyecto.
3. **Cliente OAuth**: Confirma que eligió "Crear credenciales" y después ID de cliente de OAuth, lo creó como **Externo** / **App de escritorio** y descargó el JSON.
4. **Pantalla de consentimiento OAuth**: Confirma que completó los campos obligatorios de Branding y añadió su cuenta de Google en **Usuarios de prueba**.

**Problemas frecuentes**

- Si el asistente pide primero la pantalla de consentimiento, completa Branding (paso 4) y vuelve al paso 3.
- Deja el JSON descargado fuera de Git. Refiérelo mediante `.env` o Credential Manager.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.

## Referencias

- Curso: `slideId=lesson-4-1-gcp-appendix` (p. ej., `/es/course/module-4?slideId=lesson-4-1-gcp-appendix`)
