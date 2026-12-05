# Guía de contribución

## Antes de empezar

- Toda tarea debe tener un issue asignado y una tarjeta en el tablero.

- Nadie escribe directamente en main (rama protegida).

## Ramas

- Nombre: seccion/nombre, docs/nombre o entrega/nombre

- En minúsculas, sin acentos y con guiones. Ej.: seccion/citacion-apa

## Commits

- Pequeños y frecuentes, en tiempo presente, máximo 72 caracteres.

- Referencie el issue: "Agrega ejemplos de citas narrativas (#5)"

## Redacción (Norma UVM 7494-2025)

- Tercera persona; siglas explicadas la primera vez.

- Cifras en letras y números: doce (12), veinte por ciento (20%).

- Toda cita con su referencia en /referencias/referencias.md (APA 7).

## Pull requests

- Título claro y descripción de lo agregado; incluir "Closes #N".

- Asignar al menos un revisor distinto del autor.

- No fusionar sin aprobación; el coordinador realiza la fusión.

## Revisión

- Comentarios respetuosos, específicos y con propuesta de mejora.

- Use "Suggestion" para proponer texto alternativo.

- Revise contenido, formato UVM y citación APA.

## Conflictos

1. git pull origin main en su rama.

2. Ubique los marcadores <<<<<<< ======= >>>>>>>.

3. Acuerde el texto con el compañero y borre los marcadores.

4. git add, git commit y git push.

## Versiones

- Anote sus cambios en CHANGELOG.md, apartado [Sin publicar].

- Solo el coordinador crea tags: git tag -a vX.Y -m "..."
