# Manual de buenas prácticas para trabajos universitarios en grupo

Manual colaborativo elaborado en el Diplomado de Competencias

de la Universidad Valle del Momboy (UVM). Recopila buenas prácticas para

realizar trabajos universitarios en grupo: organización, gestión del tiempo,

formato (Norma UVM 7494-2025), citación APA 7, herramientas colaborativas,

presentación y ética académica.

## Integrantes

- Ana Sofía Hernández - Coordinación, mantenimiento del repositorio, citación y referencias

- Octavio Lujano - Formato, revisión y entrega

## Cómo leer o descargar el manual

- Versión en PDF: sección Releases -> v1.0 -> manual.pdf

- Versión editable: carpeta /entrega (manual.docx)

- Texto fuente: carpeta /documentos (un archivo .md por sección)

## Estructura del repositorio

/documentos    Secciones del manual en Markdown

/imagenes      Figuras y capturas

/referencias   Lista de referencias APA 7 (referencias.md)

/plantillas    Plantilla Word con formato UVM

/entrega       Manual exportado en Word y PDF

CHANGELOG.md   Registro de cambios por versión

CONTRIBUTING.md Guía de contribución

## Cómo contribuir (resumen)

1. Revise el tablero del proyecto y elija o cree un issue.

2. Actualice main: git switch main && git pull

3. Cree una rama: git switch -c seccion/nombre-seccion

4. Edite el archivo .md correspondiente en /documentos.

5. Registre cambios: git add . && git commit -m "Describe el cambio (#N)"

6. Publique la rama: git push -u origin seccion/nombre-seccion

7. Abra un pull request hacia main, escriba "Closes #N"

   y solicite la revisión de un compañero.

8. Atienda los comentarios; el coordinador fusiona al ser aprobado.

Consulte CONTRIBUTING.md para las normas completas.

## Cómo generar el PDF

pandoc documentos/*.md -o entrega/manual.docx \

  --reference-doc=plantillas/plantilla-uvm.docx --toc

Luego abra manual.docx, actualice los índices y exporte a PDF.

## Versiones

Las versiones se identifican con tags (v0.1, v0.5, v1.0...).

Vea CHANGELOG.md para el detalle de cambios.
Version revisada.
