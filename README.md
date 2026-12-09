# Linux System Administration & Bash Automation Lab

Colección formativa de scripts Bash creados durante la formación de Sistemas Microinformáticos y Redes y ampliados como práctica personal. El repositorio contiene ejercicios de gestión de usuarios, archivos, permisos, compresión, DNS y control de flujo.

## Validación actual

El workflow de GitHub Actions comprueba la sintaxis de los scripts con `bash -n`. Esta revisión no equivale a pruebas de comportamiento, análisis con ShellCheck ni validación de seguridad.

## Estado y uso

Este repositorio es un laboratorio educativo, no una colección de herramientas certificadas para producción. El script de borrado `eliminar_archivo_parametro.sh` todavía ejecuta `rm $1` sin el tratamiento seguro de argumentos. No lo ejecutes con datos importantes hasta corregir y probar esa rutina.

## Siguientes mejoras

- Citar correctamente argumentos y validar entradas en los scripts que modifican o borran archivos.
- Añadir ShellCheck y pruebas de comportamiento aisladas.
- Sustituir el usuario placeholder del enlace de clonación por `RCarribero`.
- Documentar requisitos y ejemplos seguros para cada script.

