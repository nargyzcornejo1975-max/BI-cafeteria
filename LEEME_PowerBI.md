# Tablero Power BI: CafeteriasBI (conectado al Excel)

Es un proyecto de Power BI (`.pbip`) que lee directamente el Excel `Base_de_datos_CafeteriasBI_homologada.xlsx`, así que no necesitas SQL Server. Tiene tema oscuro, 7 páginas, 66 medidas DAX y filtros interactivos.

## Cómo abrirlo

1. Descomprime el .zip **sin cambiar las carpetas**. El Excel viene incluido.
2. Copia el Excel a `C:\CafeteriasBI\`. Si prefieres dejarlo en otra carpeta, cambia el parámetro en el paso 4.
3. Abre `CafeteriasBI_Excel.pbip` con Power BI Desktop (versión reciente).
4. Si el Excel está en otra ruta: **Inicio → Transformar datos → Editar parámetros → RutaExcel** y pega la ruta completa del archivo.
5. Clic en **Inicio → Actualizar**. Los visuales aparecen vacíos hasta que actualizas, porque el proyecto no guarda datos.
6. Para compartirlo: **Archivo → Guardar como → .pbix**.

> Si Power BI dice que el formato no está habilitado, ve a **Archivo → Opciones → Características en versión preliminar**. Activa *Formato de proyecto de Power BI (.pbip)*, *Almacenar el modelo semántico en formato TMDL* y *Almacenar informes con formato de metadatos mejorado (PBIR)*. Luego reinicia Power BI.

Cada vez que captures datos en el Excel (por ejemplo, el seguimiento semanal), guárdalo y pulsa **Actualizar** en Power BI.

## Páginas

| Página | Qué muestra | Interacción |
|---|---|---|
| **Resumen 2026** | Venta, cumplimiento, costo %, margen bruto, merma % y utilidad; venta contra meta por mes; cumplimiento por sucursal; tabla de KPIs. | Filtros de sucursal, trimestre y mes. |
| **Ventas y costos** | Venta y costo % mes a mes por sucursal; matriz de cumplimiento mes a mes; costo pagado de más sobre el tope. | Filtro de sucursal; clic en una línea para filtrar las demás gráficas. |
| **Productos: ganancia y gasto** | A dónde se va cada peso vendido (insumos, merma y margen) por categoría; margen y merma por producto; ranking con diagnóstico ("Motor de ganancia", "Gasto: merma alta"…). | Filtros de sucursal, mes y categoría. |
| **Merma** | Merma % por sucursal y mes; merma por categoría y sucursal; matriz mensual; productos con más merma; meta de merma de Alameda (2%). | Filtros de sucursal y categoría. |
| **Merch y Halloween** | Margen del merch por mes (incluye el vaso de Halloween); margen ganado contra gasto de la campaña por sucursal; tabla del aumento estimado; CAC por segmento. | Filtro de sucursal. |
| **Pronóstico 2027** | Pronóstico, utilidad 2027, meta del primer trimestre, venta que falta para la meta, probabilidad de cumplirla, venta y visitas diarias necesarias, y ticket necesario si bajan las visitas. | Filtros de **crecimiento**, **ticket objetivo** y **caída de afluencia**: todo se recalcula al elegir otro valor. |
| **Seguimiento semanal** | Meta contra venta por semana y diagnóstico automático: en meta, faltan visitas, cayó el ticket, fuga de costo o pendiente de captura. | Se llena al capturar la hoja Seguimiento del Excel. |

## Comprobación rápida (después de actualizar, sin filtros)

| Página | Indicador | Debe mostrar |
|---|---|---|
| Resumen 2026 | Venta Real | $17,695,000 |
| Resumen 2026 | Cumplimiento | 101.7% |
| Resumen 2026 | Costo % | 32.84% |
| Resumen 2026 | Merma % | 3.44% |
| Productos | Margen | $11,883,706 (67.2%) |
| Merch y Halloween | Margen merch | $398,250 (54.9%) |
| Merch y Halloween | Venta incremental | $50,474 |
| Merch y Halloween | Contribución neta de la campaña | $25,738 (ROI 3.0x) |
| Pronóstico 2027 (crecimiento vacío = 4%) | Brecha a cerrar | $69,360 |
| Pronóstico 2027 (crecimiento vacío = 4%) | Probabilidad promedio | 29% |
| Seguimiento semanal | Meta semanal total | $4,168,000 (igual a la meta del primer trimestre de 2027) |

Estas son las mismas cifras de las hojas Inicio, Graficas y Analisis_Productos del Excel.

## Modelo de datos

- **Dimensiones:** `Sucursal`, `Calendario` (une por MesID) y `Producto`.
- **Hechos:** `VentaMensual`, `VentaProducto`, `MetaMensual`, `Seguimiento` y `Pronostico`.
  - Power Query calcula la meta en pesos, el pronóstico (2026 desplazado a 2027) y la meta semanal.
- **Catálogos:** `Accion` (metas de merma e indicadores) y `Campana`.
- **Parámetros what-if:** `P_Crecimiento`, `P_Ticket` y `P_Caida`.
- **66 medidas** en `_Medidas`, organizadas en carpetas: Ventas, Costo y margen, Productos, Merch y Halloween, Campaña, Pronóstico y Seguimiento.

## Si algo no abre

- `Medidas_DAX.dax` trae todas las medidas para armar el modelo a mano. Haz **Obtener datos → Excel**, carga las tablas `dim_*`, `fact_*` y `cat_Accion`, relaciona por `SucursalID`, `MesID` y `ProductoID`, y pega las medidas.
- Si el error menciona el tema base `CY24SU10`, borra el bloque `"baseTheme"` de `CafeteriasBI_Excel.Report/definition/report.json`.

Datos simulados. Los gastos fijos son un supuesto ilustrativo (hoja Sucursales del Excel).
