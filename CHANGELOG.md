# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según la política uniforme `<año-release.minor>` (`AAAA-L.M`).

## [2027-A.0] - 2026-12-02

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **wav**: incorporar implementacion de biblioteca de audio WAV PCM, tests y ejercicio didactico (`882ffee`)

### Corregido

- **make**: ubicar -lm en LDLIBS para resolver simbolos con --as-needed (`2999852`)

### Documentación

- **readme**: actualizar información de contacto (`9441dfa`)
- **readme**: manual de la librería, objetivos del Makefile y limitaciones (N-SONIDO-01) (`910c5a2`)

### Mantenimiento

- make test en Linux y en Windows con MSYS2 UCRT64 (N-LIBRERIAS-03) (`2871379`)

### Otros

- Initial commit (`ae48c32`)
