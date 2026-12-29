---
description: Cuando el usuario dice /module-4-sheets (ayuda con Google Sheets de Module 4 Lesson 4-5 usando gog sheets)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-sheets`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Sheets (Lesson 4-5)

El usuario está trabajando en el material "Module 4: Integración de datos". Usa `gog sheets` para leer y previsualizar un rango y exportar CSV.

## Pasos

1. Confirma el ID de la hoja de cálculo y el rango. Pregunta al usuario lo que falte.
2. Lee el rango y previsualiza las primeras filas. Divide los datos grandes en rangos.

```bash
gog sheets get <spreadsheetId> "Sheet1!A1:D10" --account <email>
```

3. Para guardar como CSV, muestra el destino y obtén aprobación antes de ejecutarlo.

```bash
gog drive download <spreadsheetId> --account <email> --format csv --out ./downloads/sheet.csv
```

4. Para escribir datos, revisa el comando con `gog sheets --help`, muestra el rango y los valores que cambiarán y obtén aprobación antes de ejecutarlo.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-5` (p. ej., `/es/course/module-4?slideId=lesson-4-5`)
