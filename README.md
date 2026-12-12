# La tumba de la aniquilación — Solo texto — Traducción al español

**Español** | [English](README.en.md)

[![Última versión](https://img.shields.io/github/v/release/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es?label=versi%C3%B3n)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases/latest)
[![Descargas totales](https://img.shields.io/github/downloads/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/total?label=descargas%20totales)](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases)

Traducción para Foundry VTT mediante Babele. Identificador: `translate-dnd5e-tomb-annihilation-es`.

## Compatibilidad

Versiones declaradas en el manifiesto de **1.14.3**. «—» indica que el manifiesto carece de un valor para esa celda.

| Componente | Versión mínima | Versión verificada |
| --- | --- | --- |
| Foundry VTT | 14.368 | 14.370 |
| dnd5e | 6.0.3 | 6.1.1 |
| Babele | 2.9.1 | — |
| `dnd-tomb-annihilation` | 2.0.0 | — |

Instala **La tumba de la aniquilación** por separado y cumple las dependencias de Babele.

En Foundry 14.370 y dnd5e 6.1.1 se comprobó una importación completa y su persistencia tras recargar. [Validación de la importación](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/blob/v1.14.3/dev-tools/VALIDACION-DND5E-6.1.1.md)

Comprobación del 28 de septiembre de 2026 en Foundry 14.368, dnd5e 6.0.3 y Babele 2.9.1: lectura de 698 documentos en 5 compendios, comprobación de nombres y campos de texto explícitos e importación y revisión visual de una muestra. No es una revisión lingüística ni funcional exhaustiva; permanecen algunas etiquetas inglesas del contenido original.

## Instalación

1. En el navegador de complementos de Foundry, elige **Instalar módulo**.
2. Pega esta URL en el campo del manifiesto e instala la traducción.

   ```text
   https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases/latest/download/module.json
   ```

Para instalar desde ZIP, descarga `translate-dnd5e-tomb-annihilation-es.zip` de las [publicaciones](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/releases). Con Foundry detenido, extrae la carpeta en `Data/modules/` y verifica que el manifiesto quede en `Data/modules/translate-dnd5e-tomb-annihilation-es/module.json`. Después inicia Foundry.

## Activación y uso

1. Abre un mundo de dnd5e.
2. Activa Babele, sus dependencias, La tumba de la aniquilación y esta traducción.
3. Selecciona **Español** como idioma de Foundry y recarga el mundo.
4. Abre uno de los compendios descritos en el alcance de la traducción y comprueba los nombres y descripciones.

Babele registra automáticamente el español (`es`) y sus variantes regionales, como `es-ES`.

### Antes de importar la aventura

Desactiva **Sync imported Adventure token names** en Babele y prueba una importación nueva en un mundo de prueba.

## Alcance de la traducción

Variante de prueba solo texto. Incluye cinco compendios y 126 claves de interfaz. La revisión textual consta como cerrada en los informes del proyecto; la validación funcional integral sigue pendiente. El paquete sustituye 47 rutas de imágenes españolas por las del módulo oficial y no incluye imágenes. Los rótulos de esas imágenes permanecen en su idioma original.

- `dnd-tomb-annihilation.actors.json`.
- `dnd-tomb-annihilation.adventures.json`.
- `dnd-tomb-annihilation.items.json`.
- `dnd-tomb-annihilation.macros.json`.
- `dnd-tomb-annihilation.tables.json`.

## Actualización

Actualiza desde Foundry o sustituye la carpeta con el ZIP publicado y Foundry detenido. Recarga el mundo. Las copias ya importadas no se sincronizan automáticamente: revisa las diferencias antes de sustituir documentos con cambios propios.

[Historial de cambios](CHANGELOG.md)

## Limitaciones

Las variantes completa y solo texto comparten identificador. Usa una variante por instalación. Para reconstruir la variante completa se necesitan los recursos españoles privados del proyecto.

Los resultados de cobertura y de QA se limitan a los casos descritos en Compatibilidad. El ZIP de traducción contiene los archivos necesarios para Babele y excluye las fuentes privadas, PDF, OCR y exportaciones oficiales completas.

## Soporte

Comunica errores en las [incidencias](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/issues), indicando versiones, compendio/documento afectado, pasos, resultado esperado y observado, y si se trata de una copia importada.

## Desarrollo

La [guía de desarrollo](https://github.com/foundryvtt-sinregistrar/translate-dnd5e-tomb-annihilation-es/blob/main/DEVELOPER.md) está disponible en el repositorio y se excluye del ZIP instalable.

## Licencia y créditos

Las aportaciones propias de `foundryvtt-sinregistrar` se ofrecen bajo la licencia [MIT](LICENSE.md), con el alcance allí indicado. El contenido original traducido y los demás materiales de terceros conservan sus derechos y condiciones; MIT no concede permisos adicionales sobre ellos.

Traducción no oficial, sin afiliación con Wizards of the Coast ni Foundry VTT. Los materiales del producto oficial pertenecen a sus respectivos titulares. Autor del módulo: [foundryvtt-sinregistrar](https://github.com/foundryvtt-sinregistrar).
