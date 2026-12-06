# Panel ejecutivo: ventas, cuota y rentabilidad

Tablero de Power BI que compara el **último mes de ventas contra el mes anterior**, mide el **cumplimiento de una cuota objetivo** por mercado y analiza la **rentabilidad** (margen, pérdidas y descuentos). Todo responde a los filtros de periodo, mercado, segmento de cliente y departamento.

![Vista previa del tablero](docs/tablero.png)

## Qué responde el tablero

| Pregunta | Dónde se ve |
|---|---|
| ¿Cuánto vendí el último mes y cómo va frente al anterior? | KPI *Venta Último Mes* y tarjeta de detalle |
| ¿Cuánto me falta para la cuota? | Tarjetas *Brecha vs cuota* y *Cumplimiento* |
| ¿Cómo evolucionan ventas y cuota? | Gráfico combinado *Ventas Neta vs Cuota Objetivo* |
| ¿Qué tan rentable es el negocio? | KPI de beneficio, margen %, tasa de descuento, % de líneas con pérdida |
| ¿Dónde se pierde dinero? | Matriz de calor de margen por departamento y gráfico de pérdidas |
| ¿De dónde vienen las ventas? | Mapa y tabla por país |

## Cómo abrirlo

1. Instala **Power BI Desktop** (gratis, solo Windows).
2. Descarga `reports/Tablero_Ventas_Rentabilidad.pbix`.
3. Ábrelo con doble clic. Los datos ya están dentro del archivo, no necesita conexión.
4. Usa los selectores de la izquierda (periodo, mercado, segmento y departamento) para filtrar.

Para aplicar el diseño oscuro, ve a *Diseño → Importar tema* y elige `docs/SSF_Dark_Neon_Completo.json`.

## Modelo de datos

| Tabla | Contenido |
|---|---|
| `Fact_Orders` | Una fila por línea de pedido (~180,000 filas, ene-2015 a ene-2018) |
| `Dim_Calendar` | Calendario diario con mes, año, trimestre y semana |
| `Dim_Market` | Los 5 mercados: Africa, Europe, LATAM, Pacific Asia y USCA |
| `Table_Mesures` | Todas las medidas DAX |

Relaciones: `Dim_Market` filtra `Fact_Orders` por mercado y `Dim_Calendar` filtra por fecha de pedido.

## Medidas clave

Las medidas completas están en [`dax/medidas.dax`](dax/medidas.dax). Las principales:

| Medida | Descripción |
|---|---|
| `Ventas Netas` | Suma de `Order Item Total` |
| `Beneficio Total` | Suma de `Benefit per order` |
| `Margen %` | Beneficio Total / Ventas Netas |
| `Mes Ultimo con Ventas` | Último mes que tiene ventas en el contexto de filtros actual |
| `Mes Anterior Ref` | Mes con ventas inmediatamente anterior, ignorando el filtro de calendario |
| `Venta Ultimo Mes Filtro ($)` | Ventas del último mes en el contexto actual |
| `Venta Periodo Anterior ($)` | Ventas del mes anterior en el contexto actual |
| `Cuota Objetivo` | Venta del mes anterior por mercado × factor de crecimiento |
| `% Cumplimiento Cuota` | Último mes / Cuota Objetivo |
| `Brecha Cuota Gap` | Último mes − Cuota Objetivo |

### Cómo se calcula la cuota

La cuota de cada mercado es la venta del mes anterior multiplicada por un factor de crecimiento. La cuota total es la suma de los mercados. El mes anterior se calcula **una sola vez** y se aplica a todos los mercados, para no mezclar meses distintos.

| Mercado | Factor |
|---|---|
| USCA | 1.25 |
| Pacific Asia | 1.22 |
| Europe | 1.18 |
| LATAM | 1.10 |
| Africa | 1.05 |
| Otros | 1.10 |

Los factores están escritos dentro de la medida `Cuota Objetivo`. Para cambiarlos, edita el `SWITCH`.

### Orden de dependencia

`Ventas Netas` → `Mes Ultimo con Ventas` → `Mes Anterior Ref` → `Venta Periodo Anterior ($)` y `Cuota Objetivo` → `Brecha Cuota Gap` y `% Cumplimiento Cuota`.

Si creas las medidas desde cero, créalas en este orden para evitar dependencias circulares.

## Cosas a tener en cuenta sobre los datos

- **Cada mercado vende en un periodo distinto.** En 26 de los 37 meses vende un solo mercado. Las tendencias mensuales mezclan efecto de mercado y efecto de tiempo, así que conviene comparar mercados por separado.
- **Las ventas incluyen pedidos cancelados y sospechosos de fraude** (alrededor de 4 % de las ventas netas). Si necesitas rentabilidad "limpia", excluye esos estados del modelo.
- **Aproximadamente el 19 % de las líneas tiene beneficio negativo.** Esas pérdidas están repartidas en casi todos los departamentos y no se explican solo por el descuento.
- **Los últimos meses (nov-2017 a ene-2018) tienen mucho menos volumen.** El cumplimiento de cuota del último mes se ve bajo por eso.

## Estructura del repositorio

```
├─ README.md
├─ reports/
│  └─ Tablero_Ventas_Rentabilidad.pbix
├─ docs/
│  ├─ tablero.png
│  └─ SSF_Dark_Neon_Completo.json     (tema de color)
└─ dax/
   └─ medidas.dax
```

## Datos

> Completa esta sección con el origen y la licencia de tus datos. El archivo `.pbix` contiene todos los datos del modelo. Antes de publicarlo verifica que los datos sean públicos o sintéticos, y elimina columnas con información personal (por ejemplo nombres, calles o códigos postales de clientes) si no lo son.

## Licencia

Indica aquí la licencia del repositorio (por ejemplo MIT para el código y las medidas).
