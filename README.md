<p align="center">
  <img src="./assets/pluggggstar.jpeg" width="120" alt="Logo del parche">
</p>

<h1 align="center">Ys Seven — Traducción al español</h1>

<p align="center">
  Traducción no oficial al español para PSP basada en el port de PC.
  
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
* **Interfaces y menús:** menú traducido, pendiente parte de la interfaz y menú in-game.
* **Diálogos:** en proceso de traducción (Solamente primera escena traducida).
* **Tildes y caracteres especiales:** corregidos con la fuente/codificación para que se vean en consola.
  
> [!NOTE]
> **Aviso:** Este repositorio no incluye archivos originales del juego ni imágenes ISO. Se requiere contar con una copia del juego para aplicar el parche.

## IMPORTANTE
La traducción al español de PC utilizada como base para este proyecto fue realizada por [Blibloteca de traducciones](https://bibliotecadetraducciones.com/catalogo/?q=ys+seven)
## Capturas

| | |
| :---: | :---: |
| <img src="./assets/MainMenu.png" width="420" alt="Captura de prueba 1"> | <img src="./assets/Dialogo.png" width="420" alt="Captura de prueba 2"> |
| Prueba en PPSSPP — menú | Prueba en PPSSPP — diálogos |

## Aplicar Parche
Todavía no está terminado, así que por ahora no hay un parche final listo para aplicar.

## ¿Cómo funciona el porteo?

El parche adapta los recursos de la traducción al español de PC (`*.dbin` y `*.itp`) a la estructura interna de la versión de **PSP**:

- **Scripts y diálogos:** descompilación y recompilación completa por AST (con Septluxian-Scope) manteniendo *round-trip* byte-idéntico y conservando el *markup* inicial de PSP sin arrastrar códigos de color de PC.
- **Fuente y codificación:** uso de códec propio (`ys7sjis`) y texturas `ascii2l.itp` / `ascii.itp` (convertidas vía Cradle), dibujando glifos acentuados en celdas libres/puntuación sin usar y sincronizando tanto archivos sueltos como `pack\global\first.dat`.
- **Tablas, UI e ISO:** porteo de tablas (`*.tbl` / `*.csv`) y texturas de interfaz (`m_main.itp`, `system01.itp`), reempaquetando `first.dat` y generando la ISO actualizando `data.lst`, entradas ISO9660 y PVD, con pruebas en PPSSPP v1.20.4 y consola física.

## Licencia

Las herramientas y scripts originales de este repositorio se distribuyen bajo la licencia [MIT](LICENSE).  
Este proyecto no incluye ni distribuye archivos, textos o recursos protegidos por derechos de autor del juego original (*Ys Seven*) ni de terceros.
