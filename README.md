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
