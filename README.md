# Generador de Resumen Semanal de Almacén

Página web que lee los informes diarios de almacén en PDF y arma un PowerPoint editable con el resumen de la semana, de domingo a sábado.

Los PDF se leen dentro del navegador. No se suben a ningún servidor y no se usa inteligencia artificial.

## Cómo usarlo

1. Abre la página en Chrome o Edge.
2. Pulsa **Elegir carpeta** y selecciona la carpeta con los PDF. También puedes arrastrarlos.
3. Elige la semana y revisa los avisos y el control de sumas.
4. Elige el stock de cierre: como dice el informe o corregido.
5. Corrige los textos de alertas y del plan de acción si hace falta.
6. Pulsa **Generar PowerPoint**. El archivo queda en Descargas.

También funciona sin internet: descarga `index.html` y ábrelo con doble clic.

## Qué necesita

- Informes con el título "INFORME DIARIO DE ALMACÉN" y el mismo formato de tablas.
- La fecha en el nombre del archivo, por ejemplo `Informe_Gerencial_Almacen_5-12-2026.pdf`.
- Para la lámina de comparación, los informes de la semana anterior en la misma carpeta.

## Publicarlo con GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio. `index.html` debe quedar en la raíz.
2. Entra a **Settings > Pages**.
3. En **Source** elige **Deploy from a branch**, luego la rama `main` y la carpeta `/ (root)`, y guarda.
4. En unos minutos aparece ahí el enlace de la página.

## Importante

No subas los PDF ni los PowerPoint generados: contienen datos de la empresa. El archivo `.gitignore` los excluye cuando se usa Git, pero no protege las subidas hechas desde la web de GitHub.

## Licencias de terceros

Incluye [PDF.js](https://github.com/mozilla/pdf.js) (Apache 2.0), [PptxGenJS](https://github.com/gitbrent/PptxGenJS) (MIT) y [JSZip](https://github.com/Stuk/jszip) (MIT o GPLv3). Los textos están en `licencias/`.
