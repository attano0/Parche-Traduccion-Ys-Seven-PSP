<p align="center">
  <img src="./assets/pluggggstar.jpeg" width="120" alt="Logo del parche">
</p>

<h1 align="center">Ys Seven — Traducción al español</h1>

<p align="center">
  Traducción no oficial al español para PSP basada en el port de PC, hecha por attano0.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VERSI%C3%93N-v0.1%20WIP-b91c1c?style=for-the-badge" alt="Versión">
  <img src="https://img.shields.io/badge/CONSOLA-PSP-1e293b?style=for-the-badge" alt="Consola">
  <img src="https://img.shields.io/badge/EMULADOR-PPSSPP-1e293b?style=for-the-badge" alt="Emulador">
  <img src="https://img.shields.io/badge/INTERFAZ-EN%20PROGRESO-eab308?style=for-the-badge" alt="Interfaz">
  <img src="https://img.shields.io/badge/DI%C3%81LOGOS-EN%20PROGRESO-0284c7?style=for-the-badge" alt="Diálogos">
</p>

<p align="center">
  <img src="./assets/ys-seven.jpg" width="800" alt="Portada de Ys Seven">
</p>

## Estado del proyecto
* **Interfaces y menús:** mayormente traducidos, con algunos detalles menores pendientes.
* **Diálogos:** en proceso de traducción.
* **Tildes y caracteres especiales:** pendiente de ajuste en la fuente y codificación para que se vean en consola.
  
> [!NOTE]
> **Aviso:** Este repositorio no incluye archivos originales del juego ni imágenes ISO. Se requiere contar con una copia del juego para aplicar el parche.

## Capturas

| | |
| :---: | :---: |
| <img src="./assets/MainMenu.png" width="420" alt="Captura de prueba 1"> | <img src="./assets/Dialogo.png" width="420" alt="Captura de prueba 2"> |
| Prueba en PPSSPP — menú | Prueba en PPSSPP — diálogos |

## Aplicar Parche
Todavía no está terminado, así que por ahora no hay un parche final listo para aplicar.

## ¿Cómo funciona el porteo?

El parche adapta los recursos de la traducción al español de PC (`*.dbin` y `*.itp`) a la estructura interna de la versión de **PSP**:

1. **Scripts y diálogos (`.bin` / `.7l`):** Se descompilan y recompilan por AST con **Septluxian-Scope** manteniendo *round-trip* byte-idéntico (omitiendo `mp_1247`), portando todos los opcodes de texto y conservando el formato/color original de PSP sin arrastrar códigos de PC[cite: 6].
2. **Codificación y glifos:** Se utiliza el códec personalizado `ys7sjis` junto con las texturas `ascii2l.itp` (diálogos, 512×128) y `ascii.itp` (menús/UI, 128×128) convertidas mediante **Cradle**, mapeando los caracteres acentuados (`á, é, í, ó, ú, ü, ñ, ¿, ¡`) en posiciones libres o de puntuación sin usar para que se rendericen correctamente en consola[cite: 6].
3. **Tablas e interfaz:** Se traducen las tablas del juego (`item.tbl`, `skill.tbl`, `equip.tbl`, `*.csv`, etc.) y se reescalan/adaptan las texturas de menú (`m_main.itp`, `system01.itp`), reempaquetando todo dentro de `pack\global\first.dat` respetando su cabecera y tabla de directorios[cite: 6].
4. **Reconstrucción de la ISO:** `build_iso.py` reinyecta los archivos modificados conservando los originales intactos, actualiza `data.lst`, los registros ISO9660 y el tamaño del PVD, y genera una imagen lista para probar en **PPSSPP** y en consola real[cite: 6].
