# CafeteriasBI: tablero de ventas y rentabilidad

Tablero de Power BI para una cadena de 3 cafeterías. Compara ventas contra metas, detecta costos y merma fuera de rango, mide una campaña de temporada y proyecta 2027.

> **Los datos son simulados.** Los gastos fijos son un supuesto ilustrativo.

## Qué preguntas responde

| Página | Pregunta |
|---|---|
| Inicio · Resumen 2026 | ¿Cómo va el negocio en venta, costo, margen y utilidad? |
| Ventas y costos | ¿Qué sucursal cumple su meta y cuál rebasa el tope de costo? |
| Productos: ganancia y gasto | ¿Qué productos generan el margen y cuáles lo pierden? |
| Merma | ¿Dónde y en qué productos se concentra la merma? |
| Merch y Halloween | ¿La campaña generó más de lo que costó? |
| Pronóstico 2027 | ¿Qué tan probable es llegar a la meta y cuánto falta vender? |
| Seguimiento semanal | ¿Qué falló esta semana: visitas, ticket o costo? |

## Resultados del ejercicio

- Venta de 2026: **$17,695,000 MXN**, 101.7% de la meta.
- Margen de productos: **67.2%**. Merma: **3.44%** de la venta.
- Campaña de Halloween: contribución neta estimada de **$25,738 MXN** (ROI 3.0x).
- Primer trimestre de 2027, con 4% de crecimiento: faltan **$69,360 MXN** para la meta, con una probabilidad promedio de cumplirla de **29%**.

## Cómo está hecho

- **Fuente:** libro de Excel con tablas de dimensiones y de hechos, diccionario de datos y hoja de calidad.
- **Transformación:** Power Query, con la ruta del archivo como parámetro.
- **Modelo:** dimensiones `Sucursal`, `Calendario` y `Producto`, relacionadas con tablas de ventas, metas, pronóstico y seguimiento.
- **Cálculo:** más de 60 medidas DAX organizadas por tema.
- **Escenarios:** filtros de crecimiento, ticket objetivo y caída de afluencia que recalculan el pronóstico.

## Cómo abrirlo

1. Descarga el repositorio en una ruta corta, por ejemplo `C:\CafeteriasBI\`.
2. Abre `CafeteriasBI_Excel.pbip` con Power BI Desktop.
3. En **Transformar datos → Editar parámetros**, pon en `RutaExcel` la ruta completa del Excel.
4. Pulsa **Actualizar**. Los visuales aparecen vacíos hasta ese momento.

La guía completa está en [LEEME_PowerBI.md](LEEME_PowerBI.md).

## También en este repositorio

- [Plan de Ventas 2026](plan-de-ventas-2026/): presentación interactiva en HTML con metas y estrategias de septiembre a diciembre. También usa datos simulados.
