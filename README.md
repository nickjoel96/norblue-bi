# NorBlue | Commercial Intelligence · v1.0

Aplicación BI comercial estática y modular para Industrias Mischen. HTML, CSS y JavaScript sin dependencias externas, CDN, compilación ni servidor de aplicación. El repositorio contiene código y una demostración sintética, **no contiene el histórico real**.

## Publicar en GitHub Pages

1. Descomprime el ZIP. Crea un repositorio (por ejemplo `norblue-bi`).
2. Copia **el contenido** de la carpeta `NorBlue-BI` en la raíz del repositorio (debe quedar `index.html` en la raíz). Incluye `.nojekyll` si usas Git.
3. En GitHub entra a Settings → Pages. En Build and deployment selecciona Deploy from a branch, rama `main`, carpeta `/ (root)`, y guarda.
4. Abre la URL que GitHub muestre, normalmente `https://TU-USUARIO.github.io/norblue-bi/`.
5. Desde tu celular, pulsa **Importar ventas** y selecciona el Excel original desde tus archivos. Alternativamente, prueba **Cargar datos ficticios** en Administración.
6. Para offline, abre una vez la web con internet y espera a que el pie indique que la aplicación está disponible offline. Luego prueba recargando sin conexión. Si el navegador ofrece Añadir a pantalla de inicio, puedes usarlo. El navegador puede desalojar la caché: conserva el ZIP y tus respaldos.

No se necesita Node, Python ni instalación para usar GitHub Pages. La prueba automatizada sí usa Node. No se ha publicado el sitio ni verificado en un dispositivo móvil físico.

## Uso local sin internet

En escritorio descomprime y abre `index.html` (no abras dentro del ZIP). Los scripts clásicos y gráficos SVG no hacen solicitudes a CDN. La persistencia bajo `file://` depende del navegador. Para una dirección local estable, desde la carpeta ejecuta `python -m http.server 8080` si tienes Python y abre `http://localhost:8080/`. No requiere conexión externa. En móvil, se recomienda GitHub Pages y la caché offline del service worker.

## Importación

- XLSX sin contraseña (hoja Ventas históricas o primera hoja), CSV UTF-8 delimitado por coma o punto y coma. Encabezados originales: Cliente, RUC / DNI, Fecha de factura, Factura, Asesor de la venta, Producto o presentación, Cantidad, Condición de pago, Moneda, Total factura S/ (una vez), Total factura US$ (una vez).
- El lector XLSX usa ZIP/OOXML y `DecompressionStream('deflate-raw')` nativo. Si tu navegador no lo soporta, guarda la hoja como CSV UTF-8 y vuelve a importar. No soporta XLS antiguo, libros protegidos, fechas 1904 o fórmulas sin resultado guardado. Conserva identificadores como texto (ceros a la izquierda).
- Importar ventas reemplaza el histórico; Administración → Agregar / actualizar facturas permite cargar archivos incrementales. Una factura coincidente se reemplaza por sus líneas completas del archivo nuevo tras confirmación; no uses fragmentos de factura. Se agrupa por número de factura normalizado, suponiendo que es único para la empresa y serie.
- Importe de factura se cuenta una vez. Si hay importe contradictorio, repetido o ausente, la factura queda sin valorización y aparece una observación. Si metadatos de factura chocan, se excluye del modelo. No se atribuyen importes de factura multiproducto a líneas. Las posibles líneas repetidas se conservan para revisión. Una sola factura por número; si en el futuro hay varias empresas emisoras, ampliar la clave.
- Monedas PEN y USD separadas. En filtro Todas se muestran las dos en el componente Facturación por moneda, mientras los KPIs monetarios generales usan PEN. Las ventas no se interpretan como netas de IGV ni como cobranza. No hay conversión cambiaria automática.
- Volumen DEF únicamente según catálogo; formatos NORBLUE con litros explícitos se proponen automáticamente. Valida el maestro. Granel queda pendiente hasta marcar la confirmación en Administración o editar su factor en Productos. Envases vacíos no son litros DEF. No se calculan márgenes ni ingresos por producto sin costo/precio por línea.

## Operación

Pestañas: Resumen ejecutivo, Histórico de ventas, Asesores, Cuotas, Cartera, Recuperación, Productos, Inteligencia, Calidad de datos, Administración. Cada una es configurable desde **Editar panel**. Se pueden agregar componentes, quitar, ocultar, reordenar por flechas o arrastrar en escritorio, cambiar título y ancho, y cambiar barra/línea/tabla en gráficos compatibles. Crear paneles personalizados desde navegación. No hay editor libre de fórmulas: los cálculos son módulos JS revisables. Para exportar, usa CSV de tablas, Imprimir/PDF del navegador y respaldo JSON.

### Filtros y cálculos

- Año, mes, día (requiere año/mes), fechas personalizadas, asesor, moneda, cliente, marca, producto, condición de pago, sector, ubicación y canal (estos últimos dependen de fichas enriquecidas).
- El corte se limita al último día disponible. Comparación YoY usa los mismos días del año anterior; no hay datos anteriores fuera de la cobertura. Si el histórico inicia dentro del periodo comparable, la cobertura puede ser parcial. La selección de producto/marca restringe los importes a facturas que contienen el producto, no su ingreso específico.
- Cuotas mensuales por asesor y unidad PEN/USD/L. Los filtros de año, mes, asesor y moneda seleccionan cuotas; el avance se mide desde inicio del mes hasta el corte. Calendario lunes-viernes, sin feriados. Proyección lineal, no pronóstico garantizado.
- Cartera: filtros identifican clientes históricos; el ciclo usa todas las compras del cliente hasta corte. Mediana de intervalos entre fechas distintas de compra; nuevo/compra única si solo una fecha, retraso relativo si tiene recurrencia. Umbrales iniciales 1.25/1.75/2.5, editables. Clientes con mayor valor histórico primero en recuperación. Ficha de cliente editable, registro de contacto, fecha siguiente, acción abierta/cerrada.
- Inteligencia: ABC/Pareto, RFM, cohortes, acumulado móvil 12 meses, coocurrencia, movimientos de cartera y variaciones mensuales. Las cohortes usan primera compra observada; no se infiere causa de abandono. Los primeros periodos móviles pueden tener cobertura incompleta.

## Arquitectura y mantenimiento

```
index.html               estructura y carga de módulos
css/theme.css            paleta, componentes, gráficos y tablas
css/layout.css           navegación, grid, responsive e impresión
config/defaults.js       módulos, widgets iniciales y umbrales
js/core/store.js         persistencia y exportaciones
js/core/import.js        lectura XLSX/CSV y normalización
js/core/model.js         factura, detalle, catálogo, filtros y volumen
js/core/analytics.js     KPIs, series, RFM, clientes, cuotas
js/core/ui.js            componentes gráficos, tablas y formato
js/modules/sales.js      ventas y productos
js/modules/advisors.js   asesores y metas
js/modules/customers.js  cartera, recuperación y ficha CRM
js/modules/insights.js   análisis de inteligencia
js/modules/admin.js      calidad, parámetros, respaldo y demo
js/app.js                estado de navegación, eventos y diseñador
sw.js                    caché offline de archivos estáticos
manifest.webmanifest     metadatos de aplicación instalable
icon.svg                 icono tipográfico de prueba
tests/model.test.cjs     pruebas automatizadas de lógica
```

Para agregar un widget, registra `NB.register(id, titulo, ancho, render, tiposOpcionales)` en un módulo, luego incluye el ID en `NB.layouts` si debe venir por defecto. `render(ctx, widget)` recibe `m` (modelo), `s` (selección), `f` (filtros), `cs` (cartera), `c` (moneda). Usa `NB.ui.esc()` para texto no confiable. Si agregas archivos, cárgalos en index.html y añádelos a la lista FILES de sw.js. Incrementa la versión de caché cuando despliegues cambios significativos. Diseños guardados mantienen su configuración; usa Restaurar diseño para aplicar nuevos defaults.

Prueba de lógica: `node tests/model.test.cjs`. Se usan datos sintéticos. Verificación adicional realizada durante desarrollo con los valores del Excel original extraídos a una matriz: reconciliación de importes por moneda, conteos y render lógico de los componentes. El entorno de desarrollo bloqueó navegación Chromium; queda pendiente el ensayo de interacción real (incluida la importación XLSX en navegador y service worker) en GitHub Pages. Prueba primero con demo.

## Privacidad y respaldos

No publiques Excel, CSV reales, respaldos ni capturas con clientes en un repositorio. `.gitignore` ayuda, pero no garantiza privacidad si se suben archivos manualmente. El código no envía datos a un servidor; `localStorage` guarda información en el navegador y puede perderse al borrar datos, usar incógnito o cambiar de dominio/dispositivo. GitHub Pages es hosting estático, no proporciona autenticación de la aplicación ni almacenamiento compartido. No es un entorno de producción seguro para información sensible: valida con TI antes del uso empresarial. Exporta respaldo JSON regularmente, guárdalo fuera del repositorio y restaura manualmente en el dispositivo de destino. No hay sincronización multiusuario.

## Siguientes iteraciones

Validar factores y granel, días laborables y cuotas reales; enriquecer maestro de clientes; incluir costos por SKU, importes por línea, descuentos, IGV, notas de crédito, tipo de cambio y cobranzas; incorporar métricas de rentabilidad, stock y logística; migrar a un backend autenticado con base de datos y roles si se requiere multiusuario; diseñar pronósticos estadísticos cuando exista volumen y calidad suficiente. La v1 no implementa machine learning ni un editor de fórmulas personalizado.
