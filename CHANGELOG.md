# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/).

---

## [0.2.0] - 2026-12-09

> **Hito 2:** Traducción del menú principal (*main menu*), parte de la interfaz y corrección de caracteres acentuados.

### Añadido
- **Documentación del entorno (`AGENTS.md`):** Se documentó la configuración de rutas relativas de trabajo dentro de la sección *Rutas*.
- **Diagnóstico de interfaz y tipografía (PPSSPP):** Se registraron los problemas visuales detectados en las pruebas de compilación para la siguiente iteración:
  - *Menús e interfaz:* Opciones principales (*New Game*, *Load*, *Config*) y selectores de dificultad pendientes de extracción/edición en las texturas de UI (`m_main.itp`, `system01.itp` y gráficos del título).
  - *Glifos acentuados y puntuación:* Las vocales con tilde y el inicio de los renglones de diálogo se renderizan como puntos (`·`).
  - *Códigos de color residuales:* Cambios de color no deseados entre líneas debido a etiquetas de formato del parche de PC que el motor de PSP interpreta de forma distinta.

### Cambiado
- **Portabilidad de scripts de herramientas:** Se adaptaron 85 rutas estáticas a lo largo de 57 scripts (`.py` y `.ps1`) para operar de forma relativa dentro del repositorio sin alterar binarios ni ISOs originales.
- **Compilación de ISO base (`out/Ys7_es.iso`):** Se reconstruyó y validó (`verify_iso.py`) la imagen base con 173 scripts parcheados (`148` *in-place* y `25` reubicados), alcanzando un tamaño exacto de `765.286.400 bytes` (`373.675 sectores`).

### Corregido
- **Validación round-trip de scripts:** Se verificó la recompilación byte-idéntica desde `out/7l_fixed` (`mp_0001`, `mp_1200`) y se ejecutaron pruebas en seco (`--dry`) sin errores en `port_all.py` y `build_iso.py`.

### Omitido / Temporal
- Se excluyó temporalmente la carpeta experimental de fuentes `out/override` en la generación de la ISO base.
- Se omitió `mp_1247` en las pruebas de round-trip por tratarse de un script dañado conocido.

---

## [0.1.0] - Fecha pendiente

> **Hito 1:** Configuración inicial del repositorio y extracción/portabilidad base *(pendiente de documentar)*.

### Añadido
- *Detalles del primer hito pendientes de incorporación.*
