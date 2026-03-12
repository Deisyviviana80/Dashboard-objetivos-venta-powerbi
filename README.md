# 📊 Dashboard de Objetivos de Venta — Power BI

Proyecto desarrollado en el taller **Dashboardeando** de [datdata.com](https://www.datdata.com), donde se construyó un reporte completo de seguimiento de ventas vs. objetivos en Power BI Desktop.

---

## 🖼️ Vista del reporte final

![Dashboard](https://i.imgur.com/placeholder.png)
<!-- Reemplazar con una captura de pantalla real del reporte -->

El reporte incluye:
- KPIs de Ventas, Objetivo, Variación y %Var
- Gráfico de barras de ventas por mes con línea de objetivo
- Tabla mensual con formato condicional
- Gráficos de barras por Región y por Ciudad
- Segmentadores por Año, Región, País y Ciudad

---

## 📁 Estructura del repositorio

```
📦 dashboard-objetivos-venta
 ┣ 📂 datos
 ┃ ┗ 📄 Objetivos_ventas_20260219.xlsx   # Fuente de datos principal
 ┣ 📂 dax
 ┃ ┗ 📄 Tabla_calendario_DAX.txt         # Código DAX de la tabla calendario
 ┣ 📄 Dashboard_Objetivos_Venta.pbix     # Archivo Power BI
 ┗ 📄 README.md
```

---

## 🗃️ Modelo de datos

El archivo Excel contiene tres hojas que forman el modelo estrella del reporte:

| Tabla | Descripción | Columnas clave |
|---|---|---|
| **Ventas** | Tabla de hechos — 115.773 registros | ID_Venta, Fecha, ID_Tienda, Monto |
| **Tiendas** | Dimensión de tiendas — 13 sucursales | ID_Tienda, Ciudad, País, Región |
| **Presupuesto** | Objetivo mensual por tienda | ID_Tienda, Ciudad, Ene–Dic 2025 |

**Cobertura geográfica:** 13 ciudades en América — Argentina, Brasil, Canada, Chile, Colombia, Estados Unidos, México, Perú, Uruguay y Venezuela, organizadas en 3 regiones (Norte, Central, Sur).

**Período:** enero a diciembre 2025.

---

## 📅 Tabla Calendario (DAX)

Se incluyen dos versiones de la tabla calendario calculada en DAX:

- **`Calendario_v1`** — versión completa con columnas de semana, día de la semana y cierre de semana. Ideal para análisis detallados.
- **`Calendario_v2`** — versión simplificada con columnas esenciales de año, trimestre y mes. Recomendada para modelos más livianos.

Ambas se generan dinámicamente a partir del rango de fechas de la tabla de hechos.

---

## 🚀 Cómo usar este proyecto

### Requisitos
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito)

### Pasos
1. Clonar o descargar este repositorio
2. Abrir el archivo `Dashboard_Objetivos_Venta.pbix` en Power BI Desktop
3. En la cinta **Inicio → Transformar datos**, actualizar la ruta del archivo Excel:
   - Ir a **Configuración de origen de datos**
   - Apuntar al archivo `datos/Objetivos_ventas_20260219.xlsx` en tu equipo
4. Hacer clic en **Actualizar** para cargar los datos
5. ¡Listo para explorar el reporte!

---

## 🧠 Conceptos aplicados

- Conexión y transformación de datos con **Power Query**
- Modelo de datos relacional (esquema estrella)
- Medidas DAX: `SUM`, `CALCULATE`, `DIVIDE`, formato condicional
- Tabla calendario calculada con `ADDCOLUMNS` + `CALENDAR`
- Visualizaciones: tarjetas, gráfico de barras agrupadas, tabla, segmentadores
- Formato condicional por comparación ventas vs. objetivo

---

## 🎯 Objetivo del proyecto

Construir un reporte interactivo en Power BI que permita a equipos comerciales hacer seguimiento mensual del desempeño de ventas frente a los objetivos establecidos, con capacidad de análisis por ciudad, país y región.

El reporte busca responder preguntas como:
- ¿Estamos cumpliendo el objetivo de ventas a nivel global y por tienda?
- ¿Qué meses o ciudades presentan mayor desvío respecto al presupuesto?
- ¿Qué regiones concentran el mayor volumen de ventas?

---

## 📈 Conclusiones del análisis

A partir de los datos de las 13 tiendas durante el año 2025:

**Resultado global**
Las ventas totales alcanzaron **$16.348.979**, superando el objetivo de $15.360.000 en un **+6,44%** (+$988.979). Todos los meses cerraron por encima del presupuesto, salvo febrero que fue el único mes con leve desvío negativo (-$1.603, -0,13%).

**Estacionalidad**
El mejor mes fue **octubre** con $1.433.852 y el más bajo fue **febrero** con $1.278.397. La variación entre ambos extremos es de apenas ~12%, lo que indica una demanda relativamente estable a lo largo del año sin picos estacionales pronunciados.

**Desempeño por región**
| Región | Ventas | Participación |
|---|---|---|
| Sur | $7.851.775 | 48,0% |
| Central | $4.693.735 | 28,7% |
| Norte | $3.803.469 | 23,3% |

La región Sur concentra casi la mitad de las ventas, impulsada principalmente por Lima, Montevideo y Buenos Aires.

**Desempeño por ciudad**
Las dos ciudades de México lideran el ranking: **Guadalajara** ($2.522.446) y **Ciudad de México** ($2.171.289) representan juntas el 28,8% de las ventas globales. En el extremo opuesto, Río de Janeiro, Sao Paulo y Caracas son las tiendas con menor volumen, todas por debajo de $145.000 en el año.

---

## 📚 Recursos

- Taller original: [datdata.com](https://www.datdata.com)
- Canal de YouTube: [datdata en YouTube](https://www.youtube.com/@datdata)

---

## 📝 Licencia

Este proyecto fue realizado con fines educativos en el marco del taller Dashboardeando de datdata.
