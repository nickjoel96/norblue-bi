# NorBlue | Commercial Intelligence · V2.0 / Fase 1

Primera etapa del escalamiento: consolidación de maestros, importación controlada y migración de V1. Conserva los módulos de análisis originales, añade Datos maestros y auditoría de cargas. HTML/CSS/JS sin CDN ni backend. El ZIP contiene solamente código y pruebas ficticias.

## Instalación y actualización recomendada

1. Si ya utilizas V1, exporta **Administración → Descargar respaldo JSON**. Guarda ese respaldo fuera de GitHub.
2. Descomprime el ZIP de V2 y reemplaza los archivos del repositorio existente manteniendo las rutas. `index.html` debe quedar en la raíz. Conserva `.nojekyll` y `.gitignore`.
3. GitHub: Settings → Pages → Deploy from a branch → `main` → `/ (root)`. Si ya está publicado, basta con actualizar los archivos. Abre la URL existente y recarga; verifica el pie `v2.0 · Fase 1`.
4. V2 intenta migrar el almacenamiento V1 en el mismo navegador y origen sin borrar la clave anterior. Si cambias de dispositivo u origen, restaura el respaldo V1 desde Administración. V2 guarda en una clave diferente. No ejecutes dos versiones simultáneamente.
5. En **Datos maestros → Importar maestros**, selecciona el JSON privado `NorBlue-maestros-privado-v2.json` entregado por separado. También existe importación directa del XLSX `SISTEMA DE VENTAS - COBRANZAS 1.0.xlsx`; para pruebas móviles se recomienda el JSON (más pequeño y sin hojas innecesarias). Si venías usando la demo, primero reemplázala por el histórico real o elimina los datos ficticios tras respaldar.
6. En **Importar ventas**, selecciona `Ventas historicas por cliente.xlsx`. Revisa la vista previa (nuevas, modificadas, iguales, ausentes, reducción de líneas, importes y nuevos maestros provisionales) y confirma. Después utiliza solamente ese formato para actualizaciones periódicas.
7. Verifica Calidad de datos, Datos maestros y las pestañas de ventas. Exporta un respaldo completo V2. Guarda los datos y los respaldos de forma privada, no en el repositorio.
8. Para probar offline, abre la web con internet, espera a que se registre el service worker, recarga y prueba sin conexión. La caché y los datos pueden ser desalojados por el navegador. El JSON privado no está en la caché del sitio.

## Fuentes y reglas de maestros

- `CARTERA`: perfiles por RUC/DNI como texto; `CLIENTES 2.0` sirve para contrastar campos presentes en ambas fuentes, no sustituye valores. Los conflictos de un mismo identificador dentro de CARTERA se conservan en auditoría y se omite el campo discrepante. No se inventa el identificador de una fila sin documento válido. Se mantienen los clientes sin compras.
- `PARAMETROS 2.0`: catálogo de productos N:R, equivalencias y costos vigentes T:W; listas superiores de asesores, vendedores, ciudades, clasificación, condición de pago y comprobante; tabla inferior de tipo de cambio. Las familias y marcas que se infieren del nombre se señalan como propuestas. El factor DEF se utiliza solo cuando la familia es DEF y la unidad resultante LT. Los envases vacíos no aportan litros de DEF.
- `HISTORIAL COSTOS`: costos por producto, periodo, fecha, moneda y equivalencia PEN. No se sustituye un costo histórico por el vigente. No se calculan márgenes en esta fase.
- `METAS MENSUALES APP`: metas de empresa por periodo, indicador y unidad, independientes de las cuotas por asesor. Se conservan estados y observaciones. No se inventan metas individuales a partir de escalas de comisión.
- `HISTORIAL ASIGNACIONES`: trazabilidad de cambios; no reescribe las ventas históricas.
- No se importan saldos de cobranza, credenciales, usuarios de actualización, documentos, ni ventas de la hoja VENTAS. El único origen de facturación en BI continúa siendo el archivo histórico de 11 columnas.
- Importación maestra: conserva campos existentes (incluidos vacíos editados), incorpora campos ausentes y reemplaza valores de registros provisionales no editados por los del maestro. Las listas históricas se combinan por claves; tasas y metas ya existentes no se sobrescriben. Corrige o completa desde Datos maestros. Costos históricos con valores distintos pueden coexistir para revisión. Auditoría de conflictos conserva la evidencia de origen aunque el usuario corrija el perfil posteriormente.
- El JSON de maestros es un intercambio independiente, no un respaldo completo. Contiene información personal y comercial; mantenlo privado. No incluye ventas ni contactos CRM.

## Motor de importación V2

- `Importar ventas`: histórico completo. Las facturas ausentes se eliminan del histórico **solo tras confirmar**. `Administración → Agregar / actualizar facturas`: incremental, conserva facturas no incluidas.
- Vista previa no modifica la base; cancelar o cerrar conserva el estado. Compara cada factura por sus líneas y metadatos (sin depender del orden ni número de fila). Las facturas coincidentes se sustituyen como conjunto completo, nunca se anexan líneas duplicando importes. Alerta si se reduce el número de líneas. No utilizar archivos con fragmentos de factura.
- Bloquea cargas con filas que carecen de campos esenciales o facturas con metadatos contradictorios. Los importes ausentes, repetidos o contradictorios quedan no valorizados, previa advertencia. Los posibles duplicados dentro de una factura se conservan para revisión.
- Los maestros, perfiles, cuotas, contactos, diseños y parámetros no se reinician al importar ventas reales. Nuevos clientes y productos se registran provisionalmente; nuevos factores de conversión quedan pendientes. El histórico de importaciones registra hasta 100 eventos, con totales PEN y USD separados.
- Guarda el nuevo estado antes de aplicarlo en memoria; si el almacenamiento falla, la carga no sustituye el estado anterior. No es una base de datos transaccional multiusuario. Los cambios desde dos pestañas simultáneas no se coordinan.
- Se conserva la clave original por número de factura normalizado, suponiendo un emisor y serie identificables. Para varios emisores será necesario ampliar la clave.

## Arquitectura modular

```text
config/defaults.js          páginas, widgets, valores predeterminados
js/services/master-data.js extracción, validación, normalización y combinación de maestros
js/core/store.js           esquema V2, migración V1, persistencia y respaldos
js/core/import.js          lector XLSX/CSV; lectura selectiva de hojas
js/core/import-plan.js     planificación de cargas, conciliación, confirmación y auditoría
js/core/model.js           modelo de facturas, catálogo y filtros
js/core/analytics.js       métricas de ventas, clientes y cuotas
js/core/ui.js              componentes visuales y tablas
js/modules/masters.js      administración y edición de maestros
js/modules/                módulos BI originales (ventas, asesores, clientes, inteligencia, administración)
js/app.js                  navegación, eventos, diseñador y coordinación
css/                       tema y diseño adaptable
sw.js                      caché offline de código
manifest.webmanifest       PWA
tests/                     pruebas automatizadas sin datos reales
```

Para añadir un componente, registra `NB.register(id, titulo, ancho, render, tiposOpcionales)` y añádelo a `NB.layouts`. No mezclar lógica de importación con cálculos o widgets. Si se agregan scripts, declarar en index.html y sw.js. Versionar caché en cada despliegue. Los diseños personalizados anteriores se conservan; para agregar el historial de importaciones a Calidad de datos, usa Editar panel o Restaurar diseño.

## Validaciones y límites

Ejecutar `node tests/model.test.cjs` y `node tests/master-import.test.cjs`. Pruebas de lógica: migración V1, protección de ediciones, filtros, equivalencias, repetición de facturas, reemplazo vs incremental, faltantes, reducción de líneas, rollback ante error de persistencia, y render lógico de los componentes. Se comprobó también el modelo con matrices extraídas de los dos libros reales. No se incluyen esas matrices en el código. La interacción de navegador, importación XLSX directa y caché PWA no quedaron validadas de extremo a extremo; probar en GitHub Pages primero.

Se conserva `localStorage` de V1 en esta etapa (aprox. 0,9 MB para los datos reales iniciales, sin contar la copia de V1 ni futuras gestiones); IndexedDB y autenticación quedan para la siguiente fase de infraestructura. Las cuotas de almacenamiento dependen del navegador. No hay sincronización entre dispositivos. Los tipos de cambio y costos se almacenan y editan, pero no se aplican automáticamente al cálculo de ingresos, márgenes o utilidad. Las metas corporativas se muestran como registros, no como nuevos indicadores de cumplimiento en esta fase. No se incluye conciliación de precios unitarios de VENTAS ni módulos de cobranza, rentabilidad o pronóstico avanzados.

El lector XLSX utiliza `DecompressionStream('deflate-raw')`, ZIP/OOXML y resultados de fórmulas guardados. En navegadores sin soporte, usar CSV UTF-8 para ventas y el JSON privado para maestros. No admite XLS antiguo o cifrado, ni fechas de Excel 1904. Bajo `file://` la persistencia depende del navegador; en escritorio puede usarse `python -m http.server 8080` y `http://localhost:8080/` sin internet. Para móvil usar GitHub Pages.

## Privacidad

GitHub Pages es público para el código y no aporta autenticación empresarial. No subir Excel, CSV, JSON privados ni copias de seguridad. `.gitignore` ayuda pero no evita cargas manuales. Los datos se procesan en el navegador y quedan en almacenamiento local sin cifrado adicional de la aplicación. Utilizar un repositorio y origen confiables; no ejecutar código de terceros no revisado. Eliminar datos de navegador puede perder la información; hacer respaldos regulares. Para producción multiusuario se requiere infraestructura autenticada y controles de acceso.

## Funciones BI que se conservan

### Filtros y cálculos

- Año, mes, día (requiere año/mes), fechas personalizadas, asesor de la venta, asesor asignado, clasificación comercial, familia, moneda, cliente, marca, producto, condición de pago, sector, ubicación y canal (estos últimos dependen de fichas enriquecidas).
- El corte se limita al último día disponible. Comparación YoY usa los mismos días del año anterior; no hay datos anteriores fuera de la cobertura. Si el histórico inicia dentro del periodo comparable, la cobertura puede ser parcial. La selección de producto/marca restringe los importes a facturas que contienen el producto, no su ingreso específico.
- Cuotas mensuales por asesor y unidad PEN/USD/L. Los filtros de año, mes, asesor y moneda seleccionan cuotas; el avance se mide desde inicio del mes hasta el corte. Calendario lunes-viernes, sin feriados. Proyección lineal, no pronóstico garantizado.
- Cartera: filtros identifican clientes históricos; el ciclo usa todas las compras del cliente hasta corte. Mediana de intervalos entre fechas distintas de compra; nuevo/compra única si solo una fecha, retraso relativo si tiene recurrencia. Umbrales iniciales 1.25/1.75/2.5, editables. Clientes con mayor valor histórico primero en recuperación. Ficha de cliente editable, registro de contacto, fecha siguiente, acción abierta/cerrada.
- Inteligencia: ABC/Pareto, RFM, cohortes, acumulado móvil 12 meses, coocurrencia, movimientos de cartera y variaciones mensuales. Las cohortes usan primera compra observada; no se infiere causa de abandono. Los primeros periodos móviles pueden tener cobertura incompleta.

Los filtros de maestro reflejan la clasificación y asignación actual, no una reconstrucción histórica de la cartera. Los cálculos monetarios permanecen separados por moneda; los filtros por producto/familia muestran facturas que contienen los productos, no ingresos por línea. Los nueve clientes maestros sin compra registrada se consultan en Datos maestros, no se cuentan como compradores.

# V3.0 — Intelligence | actualización de interfaz y gestión comercial

Esta versión conserva el esquema de respaldo V2 y la clave de localStorage de V2 para evitar migraciones destructivas. Se identifica como V3.0 en el pie de la aplicación. **No se incluyen archivos de clientes, ventas ni maestros privados en el ZIP.** Realiza respaldo JSON antes de actualizar. Sustituye todos los archivos del repositorio, incluidos `sw.js`, `css/modern.css` y los nuevos módulos. No borres los datos del sitio para forzar una actualización sin respaldo.

## Navegación

Cinco áreas principales: Inicio; Ventas y desempeño (ventas, asesores, cuotas, productos); Clientes (cartera, recuperación, inteligencia); Datos maestros (clientes y catálogo, costos/metas/TC, auditoría); Control y ajustes (calidad y administración). Mis paneles aparece si existen paneles personalizados. Se mantienen las claves anteriores de cada panel. Al abrir V3 por primera vez, los nuevos gráficos se agregan a diseños guardados no vacíos de las pestañas correspondientes; las posiciones, títulos y componentes previos se conservan. Se pueden mover, ocultar o quitar desde Editar panel. Los diseños no personalizados usan la configuración V3 directamente.

## Edición masiva de maestros

En Datos maestros, selecciona la tabla. Busca por cualquier campo, filtra por dimensiones (asesor, segmento, ubicación, marca, familia, periodo, etc.), ordena y pagina (25/50/100). Clientes y productos ofrecen filtro de fichas incompletas. Exportar filtrados incluye todas las filas coincidentes, no solo la página visible. Exportar todo incluye toda la tabla. Exportar maestros XLSX genera un libro con seis hojas editables: Clientes, Productos, Tipos de cambio, Metas corporativas, Costos históricos y Costos vigentes. Los catálogos de listas y la auditoría se gestionan como antes; el respaldo JSON conserva además listas, asignaciones y conflictos.

1. Exporta la tabla o libro, conserva el nombre de la hoja y todos los encabezados. Para importar un libro de varias hojas, selecciona Importar edición XLSX en cada tabla correspondiente; cada confirmación constituye una transacción independiente.
2. Edita los valores de las columnas. Las claves deben conservarse. Las claves son RUC/DNI, descripción normalizada, periodo para TC, periodo+indicador+unidad para metas, producto+periodo+vigencia+moneda para costos históricos, producto+vigencia+moneda para costos vigentes. Una clave nueva se interpreta como alta; no renombra ni borra la anterior. Para datos sin vigencia de costo vigente ya existentes se conserva la vigencia vacía.
3. Las celdas vacías no eliminan valores existentes. Escribe `[BORRAR]` para limpiar un campo no clave. Los identificadores se exportan como texto, incluso si contienen ceros iniciales. No uses fórmulas para edición masiva; el lector interpreta valores almacenados, no calcula fórmulas.
4. Importa desde la tabla y revisa altas, cambios, registros sin cambios y errores. Un error bloquea todo el lote. No se eliminan ventas ni contactos. No se publican los archivos exportados.
5. Los costos históricos de productos que ya no están en catálogo se conservan como referencias de origen. No se permiten altas de costos para productos desconocidos.

## Recuperación y riesgo comercial

El motor `js/services/recovery.js` agrupa las facturas por cliente y por fecha de compra. Usa las últimas seis diferencias entre fechas distintas. El ciclo ajustado es el mayor entre la mediana y el P75, de modo que una compra irregular no se penalice automáticamente. Para una sola compra o ninguna se aplica una clase específica. Alta confianza = tres o más intervalos; baja = uno o dos; no constituye calibración estadística.

Semáforo: retraso = recencia / ciclo ajustado. Se mantienen los umbrales editables del panel Parámetros: activo hasta 1,25; alerta hasta 1,75; riesgo hasta 2,5; crítico por encima, según configuración local. Los clientes con una única compra se separan como nuevos o compra única, conforme a los días configurados. Una caída de al menos 50% puede elevar de Activo a Alerta si existen tres o más intervalos y dos periodos de 90 días comparables, con compra previa en al menos dos fechas. La tendencia utiliza DEF en litros si existe volumen previo y factores completos; en otro caso se usa facturación de una sola moneda homogénea; si no hay cobertura suficiente no se calcula. La ventana de facturación anual usa 365 días hasta el corte y la moneda elegida. No se mezclan PEN y USD.

Score conductual = 80% nivel base de estado (Activo 0, Nuevo 10, Alerta 40, Riesgo 70, Inactivo crítico 100, Compra única 35, Sin compras 15) + 20% magnitud de la caída negativa acotada a 100; sin tendencia suficiente, este segundo componente aporta cero. Prioridad = 65% score conductual + 25% rango percentil de facturación positiva 365d en la población filtrada + 10% urgencia de agenda (vencida/hoy 100, sin fecha 50, programada 0). No es probabilidad de churn; su uso es operativo y debe calibrarse mediante contactos reales. Las etiquetas de estado no afirman abandono confirmado. La fecha de corte de ventas es la del histórico filtrado; la agenda se evalúa a fecha actual. Los maestros reflejan asignación actual, no necesariamente la vigente en cortes históricos. La cola incluye estados no activos y activos con tareas vencidas. Para una mejor estimación de riesgo, validar estacionalidad, devoluciones/notas de crédito, cambios de demanda y causas comerciales con los asesores. No usar como score crediticio.

## Visualización y modularidad

- `css/modern.css`: capa de diseño responsivo, agrupación y tablas; no modifica fórmulas.
- `js/core/xlsx-export.js`: escritor OOXML XLSX sin dependencias remotas; encabezado con estilo, filtro automático y fila congelada. Los datos textuales no se escriben como fórmulas.
- `js/services/master-bulk.js`: planeación y validación de cambios de maestros, independiente del DOM.
- `js/services/recovery.js`: reglas de cartera y score, independiente del DOM.
- `js/core/stat-charts.js`: histogramas (Sturges, máximo 15 clases) y dispersión SVG con tooltip, ficha por punto y alternativa de tabla.
- `js/modules/recovery-v3.js`: visualización de cartera, cola con filtros, exportación XLSX y nuevos widgets de análisis.
- `js/app.js`: cinco áreas de navegación y subtabs; configuración de tipo histograma/dispersión/tabla.

## Verificación V3

`node tests/model.test.cjs`, `node tests/master-import.test.cjs`, `node tests/v3.test.cjs` validan modelo, migración, importación, persistencia transaccional, cartera, tipos de gráficos, validación masiva y generación XLSX. Se realizó una prueba adicional en Chromium con HTML/CSS/JS cargados en memoria y almacenamiento simulado (viewport 390 px), utilizando el maestro privado y el Excel real: 327 clientes, filtro FLOTA 139, exportación/reimportación 139 sin cambios, 2.557 líneas y 2.336 facturas, importes PEN 3.996.772,98 y USD 186.126,55, tres gráficos de recuperación y sin errores JavaScript observados en el recorrido. Navegación HTTP y file:// bloqueadas por la política del entorno; PWA instalada, persistencia real y comportamiento en dispositivos físicos quedan pendientes de prueba en GitHub Pages.

## Siguientes etapas

Priorizar IndexedDB y respaldos versionados, trazabilidad de cambios por campo, validación longitudinal del score con resultados CRM y una capa de acceso autenticada cuando se requiera sincronización multiusuario. `localStorage` sigue siendo una limitación de capacidad y no ofrece cifrado propio. Los archivos privados deben almacenarse fuera del repositorio. Los márgenes exactos por producto siguen sujetos a información de precio/importe de línea y costo histórico. No se mezclan estimaciones con datos confirmados.
