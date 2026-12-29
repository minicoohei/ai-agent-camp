---
description: Cuando el usuario dice /module-4-calendar (ayuda con Calendar de Module 4 Lesson 4-2 usando gog calendar)
nonInteractiveMode: compliant
---
## Empieza aquí (ruta más corta)

Ejecute **`/module-4-calendar`** en el chat para cargar de una vez las instrucciones de esta lección.

# Module 4: Calendar (Lesson 4-2)

El usuario está trabajando en el material "Module 4: Coordinación de agenda". Usa `gog calendar` (gogcli) para consultar eventos, encontrar huecos libres y crear eventos. Este comando cubre solo Calendar.

## Pasos

0. Comprueba las cuentas autenticadas con `gog auth list` y confirma la dirección de correo con AskUserQuestion. Trabaja con el calendario primary de esa cuenta.
1. Consulta los eventos de los próximos 7 días.

```bash
gog calendar list --account <email> --days 7
```

2. Calcula los huecos libres a partir de esos eventos. Para usar el comando de disponibilidad, revisa antes sus opciones con `gog calendar freebusy --help`.
3. Para crear un evento, muestra título, inicio, fin y lugar, y obtén aprobación. Ejecuta el comando después.

```bash
gog calendar create primary --account <email> \
  --summary "<título>" \
  --from "YYYY-MM-DDTHH:MM:SS+09:00" \
  --to "YYYY-MM-DDTHH:MM:SS+09:00"
```

4. Atiende peticiones en lenguaje natural (por ejemplo, "agenda un 1 a 1 en un hueco de la próxima semana") con estos pasos y resume el resultado.

## Reglas de seguridad

- Antes de enviar correos, crear eventos o modificar archivos, muestra el contenido y obtén aprobación.
- No listes todos los calendarios ni todo el correo. Limita la consulta a una cuenta y un periodo.

## Referencias

- Curso: `slideId=lesson-4-2` (p. ej., `/es/course/module-4?slideId=lesson-4-2`)
