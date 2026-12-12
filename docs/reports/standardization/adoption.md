# Registro de adopción

Proyecto: `translate-dnd5e-tomb-annihilation-es`. Rama: `chore/homogeneizacion-documentacion`.

Plantilla inicial: PHB `caf298ee2c8b78c27634c2e2f23baf87e44243fe`; base anterior a esta aplicación en el destino: `aebcfe4d5cebdb9efe5a06abf2fb12bcdb11c57a`. Base común ampliada: `4ab392ea3fbe0e3d7eb44f803a07fe631d15916e` (plantilla versión 2; perfiles y SHA-256). La suite común y el constructor proceden de esa revisión; el perfil de cada destino se conserva por separado.

## Archivos y adaptaciones

Documentación bilingüe, DEVELOPER, CHANGELOG, `.editorconfig`, `.gitattributes`, base de `.gitignore`, constructor y suite de 24 pruebas compartida. El perfil versionado conserva alias `translate-dnd5e-tomb-annihilation-es.zip`, canal `latest` y variante `text-only`. El 28 de septiembre de 2026 el titular eligió MIT para sus aportaciones propias, con copyright de foundryvtt-sinregistrar. LICENSE.md delimita el alcance y conserva los derechos de terceros.

El perfil `text-only` ejecuta `dev-tools/buildScripts/text_only.py`. Lee las dos tablas de sustitución del commit seleccionado, exige cobertura exacta de las 47 rutas reales y rechaza referencias españolas sin resolver. Distribuye ambos README y licencia, genera manifiesto con título «Solo texto» y hashes; nunca incorpora imágenes. `dev-tools/build_light.py` delega en la misma interfaz. Las fuentes traducidas del checkout permanecen intactas. No se necesita una instalación de Foundry para construir. La variante completa no se puede reconstruir sin sus recursos externos.

## Sincronización

Validación posterior (2026-11-27), en `compat/dnd5e-6.1.1`: importación completa
en copia QA, restauración de etiquetas de fichas frente a la sincronización
asíncrona de Babele y marca verificada 6.1.1. Se conserva el perfil `text-only`.
Evidencia y límites en [la validación](../dnd5e-6.1.1-validation.md).

Antes de actualizar herramientas comunes, compara la base registrada con la nueva revisión de PHB y revisa las diferencias de cada archivo. Conserva este perfil, las suites propias y los adaptadores. No sobrescribas traducciones ni adaptes una licencia mediante una copia ciega. Los SHA-256 del inventario identifican los bytes de Git sin conversiones LF/CRLF.

## Validación y commits

El informe global registra los resultados definitivos, omisiones, inventario del ZIP y commits. Consulta `git log --oneline -- docs/reports/standardization/adoption.md` para localizar la adopción. CI remota, pruebas funcionales en Foundry y publicación se verifican por separado; no se presentan como ejecutadas por una validación local.
