---
description: Cuando el usuario dice /module-4-drive (ayuda con Google Drive de Module 4 Lesson 4-4 usando gog drive)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-drive`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Drive (Lesson 4-4)

El usuario está trabajando en el material "Module 4: Gestión de archivos". Usa `gog drive` para listar, subir, descargar y exportar archivos.

## Pasos

1. Confirma la cuenta y lista un número limitado de archivos.

```bash
gog drive ls --account <email> --max 10
gog drive ls --account <email> --query "name contains 'acta'"
```

2. Antes de descargar o exportar, muestra el destino y obtén aprobación.

```bash
gog drive download <fileId> --account <email> --format xlsx --out ./downloads/sheet.xlsx
```

3. Antes de subir, muestra el archivo y la carpeta de destino y obtén aprobación.

```bash
gog drive upload <localPath> --account <email> --parent <folderId>
```

4. Para compartir o borrar, revisa el comando con `gog drive --help` y obtén aprobación antes de ejecutarlo.
5. Resume la ruta guardada, los permisos y el alcance del uso compartido.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-4` (p. ej., `/es/course/module-4?slideId=lesson-4-4`)
