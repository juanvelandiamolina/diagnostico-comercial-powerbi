# Diagnóstico comercial de una empresa de mensajería internacional en Power BI

Caso de análisis comercial. Una operación de mensajería internacional en Colombia factura más que el año anterior, pero la pregunta es de qué está hecho ese crecimiento. El informe separa volumen, mezcla y precio, encuentra los riesgos que esconde un ingreso que sube, y propone un plan a seis meses para volver a crecer en envíos sin ceder precio.

**Herramientas:** Power BI (DAX, Power Query, modelado), Excel y HTML/CSS dentro de Power BI.

![Resumen ejecutivo](capturas/02_resumen_ejecutivo.png)

## La conclusión: crecen los ingresos, no los envíos

Enero a abril de 2025 frente a enero a abril de 2024:

| Indicador | Cambio |
|---|---|
| Ingresos | +17,2 % (de 2,85 M € a 3,34 M €) |
| Envíos | +4,9 % (de 20.212 a 21.208) |
| Ingresos por día hábil | +18,7 % |
| Envíos por día hábil | +6,2 % |

**El precio explica más que todo el crecimiento.** De los 491 mil € que se ganaron:

| Efecto | Aporte | Qué significa |
|---|---|---|
| Volumen | +140 mil € | Se hicieron más envíos, cobrando lo de antes |
| Mezcla | −258 mil € | Los envíos fueron más livianos y se perdieron los pesados |
| Precio | +609 mil € | Se cobró más por el mismo tipo de envío |

Sin el precio, la empresa habría facturado menos que el año anterior. En los últimos 12 meses, el precio aporta el 96 % del crecimiento. En índice (2023 = 100, media móvil de 3 meses por día hábil), los ingresos llegan a ~133 y los envíos se quedan en ~98: la distancia entre las dos líneas es precio.

**Los riesgos que tapa ese crecimiento:**

- **Televentas pierde clientes.** Sus envíos caen 5,8 % en enero-abril y 16 % en los últimos 12 meses, mientras el ingreso por envío sube 30 % en esos 12 meses: la PyME es sensible al precio y se está yendo. En el canal se apagaron 243 rutas.
- **Los envíos pesados se van.** Los ingresos de los envíos de más de 300 kg caen 22 % (sus envíos, 30 %). Son el 11 % del ingreso: pocos envíos mueven el total.
- **La exportación de paquetes no crece.** En los últimos 12 meses sus envíos caen en las 7 subregiones.
- **Concentración.** Estados Unidos es el 28 % de los ingresos y cuatro países suman el 57 %.
- **La base de rutas se renueva sin crecer.** Se apagaron 495 rutas (territorio × país × producto) y se abrieron 487.

**El plan a seis meses (mayo a octubre de 2025).** Si se mantiene el ritmo de enero-abril, la línea base es de 5,91 M € y 36.210 envíos. La meta es un 2 % más de ingresos (6,03 M €) y un 3 % más de envíos (37.296), con cuatro palancas:

- frenar la fuga de PyMEs en Televentas: revisar la tarifa por tramo de peso y llamar a las 243 rutas apagadas;
- recuperar la exportación de paquetes con una campaña a exportadores PyME;
- proteger las cuentas clave y la importación (61 % del ingreso) con planes por cuenta antes de renovar tarifas;
- seguir cada semana las cotizaciones de más de 300 kg.

Las metas viven en una tabla editable (`Supuestos Plan`) y el informe las recalcula.

## El informe

Son 10 páginas: 7 que cuentan la historia y 3 de anexo. El menú lateral y el encabezado son una sola medida HTML cada uno, compartida por todas las páginas (cada página la filtra por su código); los gráficos son nativos de Power BI, con títulos dinámicos escritos por medidas DAX, y un segmentador de periodo cambia la comparación.

| | Página | Qué muestra |
|---|---|---|
| 1 | [Portada](capturas/01_portada.png) | La tesis y los cuatro números que la sostienen |
| 2 | [Resumen ejecutivo](capturas/02_resumen_ejecutivo.png) | Cinco indicadores, ingresos y envíos por día desde 2023 y los tres hallazgos |
| 3 | [Evolución y estacionalidad](capturas/03_evolucion_estacionalidad.png) | Estacionalidad de ingresos y envíos por día hábil, e ingreso por envío frente a kilos por envío |
| 4 | [Motores del crecimiento](capturas/04_motores_crecimiento.png) | Cascada de volumen, mezcla y precio; productos, canales y rangos de peso |
| 5 | [Riesgos y alertas](capturas/05_riesgos_alertas.png) | Concentración por país, envíos por canal desde 2023, rutas apagadas y nuevas, y seis alertas |
| 6 | [Plan a seis meses](capturas/06_plan_seis_meses.png) | Línea base mes a mes, metas de ingresos y envíos, y las palancas para lograrlas |
| 7 | [Cierre](capturas/07_cierre.png) | Tres decisiones, sus premisas y los datos que harían falta para afinar |
| A1 | [Detalle por canal y territorio](capturas/08_detalle_canal_territorio.png) | Matriz completa por canal y territorio |
| A2 | [Detalle por país socio](capturas/09_detalle_pais_socio.png) | Ranking de países con participación |
| A3 | [Notas de datos y método](capturas/10_notas_datos_metodo.png) | Fuente, grano, supuestos y cómo se calcula cada cosa |

Todas las páginas en un solo archivo: [`capturas/diagnostico_comercial.pdf`](capturas/diagnostico_comercial.pdf).

## Cómo está hecho

**Modelo.** Una tabla de hechos `Ventas` que une las tres hojas del Excel (ingresos, kilos y envíos) con la misma clave: territorio × país socio × producto × rango de peso × mes. Alrededor, dimensiones de calendario (con los días hábiles de Colombia), países, productos, rangos de peso, territorios y canales, más tablas de configuración: periodos de comparación, supuestos del plan y navegación.

**DAX** (124 medidas, explicadas una por una en [`docs/formulas_dax.txt`](docs/formulas_dax.txt)):

- **Comparación de periodos sin inteligencia de tiempo.** Una tabla `Periodos` guarda el inicio y el fin del periodo actual y del base como índice de mes; las medidas *Act* y *Base* quitan el filtro de fecha con `REMOVEFILTERS` y ponen el del periodo elegido.
- **Por día hábil.** Un mes tiene 18 días hábiles y otro 23: comparar totales mezcla calendario con negocio.
- **Puente volumen, mezcla y precio.** La mezcla se calcula sobre 18 segmentos (3 productos × 6 rangos de peso) con `ADDCOLUMNS` y `CROSSJOIN`; el precio es lo que queda.
- **Base de rutas.** Rutas activas, perdidas y nuevas con `ADDCOLUMNS` sobre `VALUES`, `FILTER` y `COUNTROWS`: lo más cercano a clientes que trae el archivo.
- **Proyección.** Ingreso por día hábil del mismo mes del año anterior × ritmo de crecimiento del año × días hábiles del mes: respeta estacionalidad, tendencia y calendario.
- **Textos que se escriben solos.** Títulos y hallazgos armados con `FORMAT` que cambian con los filtros.

**Power Query.** Lee las tres hojas, despivota los 28 meses, une las métricas y toma la fecha de corte de la cabecera del archivo, así que un Excel con más meses se carga sin cambiar las consultas.

### Volumen, mezcla y precio

Con el ingreso por envío del periodo base como «precio» de referencia (2,85 M € / 20.212 envíos = 141 € por envío):

1. **Volumen** = envíos de más × precio base. Lo que se gana solo por hacer más envíos.
2. **Mezcla** = lo que cambia el ingreso por enviar otro tipo de envío (más livianos, otro producto) aunque nadie toque la tarifa. Se mide segmento a segmento con el precio base de cada uno.
3. **Precio** = el crecimiento total menos volumen y mezcla. Lo que se gana por cobrar más por el mismo tipo de envío.

El «precio» no es solo tarifa: también recoge tipo de cambio y recargos, como el de combustible. Para separarlos haría falta el tipo de cambio aplicado y el detalle de recargos.

## Estructura

| Carpeta | Contenido |
|---|---|
| `powerbi/` | Proyecto de Power BI en formato PBIP: modelo semántico en TMDL e informe en PBIR |
| `datos/ventas_mensajeria.xlsx` | Los datos del caso: hojas Revenue, Kilos y Shipments, y los días hábiles por mes |
| `capturas/` | Una imagen por página y el PDF con todas |
| `docs/formulas_dax.txt` | Las medidas DAX, en corto, con para qué sirve cada una |

## Cómo abrirlo

1. Clonar el repositorio.
2. Abrir `powerbi/Diagnostico Comercial.pbip` con Power BI Desktop.
3. En *Transformar datos > Editar parámetros*, apuntar `RutaExcel` al archivo `datos\ventas_mensajeria.xlsx` del repositorio clonado (por defecto `C:\GitHub\diagnostico-comercial-powerbi\datos\ventas_mensajeria.xlsx`).
4. Pulsar *Actualizar*.

El menú, los encabezados y las tarjetas usan el visual **HTML Content**, que Desktop descarga de AppSource la primera vez.

## Sobre los datos

Ventas mensuales de enero de 2023 a abril de 2025, en euros, por territorio, país socio, producto (importación, exportación de paquetes y exportación de documentos) y rango de peso. Los valores vienen escalados: todos los envíos y los kilos son múltiplos de 0,42, así que sirven para leer tendencias y proporciones, no montos absolutos.

---

## English summary

**Commercial diagnosis of an international courier business in Power BI.** Revenue grew 17.2 % year over year while shipments grew only 4.9 %. A price-volume-mix bridge shows that price explains more than all of the growth (+609k € of +491k €), while lighter shipments and lost heavy ones cost 258k € in mix. Behind the growth: over the last 12 months the telesales channel loses 16 % of its shipments as price per shipment rises 30 % and parcel exports fall in all 7 subregions; shipments over 300 kg lose 22 % of their revenue, the US alone is 28 % of revenue, and 495 routes were switched off while 487 new ones opened.

The report has 10 pages, 124 DAX measures and a six-month plan with editable targets: period comparison without time intelligence, per-business-day metrics, a segment-level mix effect built with `ADDCOLUMNS` and `CROSSJOIN`, route churn, a seasonality-aware forecast, and dynamic titles written by DAX.

## Licencia

[MIT](LICENSE) © 2026 Juan Velandia
