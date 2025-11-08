# Alura Store Latam – Análisis de Ventas

## 🧭 Propósito
Este proyecto analiza datos de ventas de **Alura Store** (Latam) para responder preguntas clave del negocio:
- ¿Cuánto facturamos por **tienda**, **categoría**, **producto** y **mes**?
- ¿Cuál es el **ticket promedio** y el **número de transacciones**?
- ¿Qué productos son los **más y menos vendidos** (por facturación y por unidades)?
- ¿Cuál es el **costo de envío promedio** por tienda?
- ¿Cómo se comporta la **calificación promedio** de las tiendas?

El objetivo es ofrecer una base clara de **KPIs**, **gráficos** e **insights** para priorizar acciones comerciales y operativas.

---

## 🗂️ Estructura del proyecto
```
AluraStoreLatam/
├─ data/                      # (opcional) CSV locales si decides descargarlos
├─ outputs/                   # (opcional) Tablas e imágenes exportadas
├─ AluraStoreLatam_resuelto.ipynb
└─ README.md
```
**Nota:** El notebook está preparado para cargar datos desde **GitHub** (fuentes oficiales).
Si prefieres trabajar offline, puedes colocar los CSV en `data/` y ajustar las rutas.

---

## 📒 Notebook principal
- **`AluraStoreLatam_resuelto.ipynb`**  
  Incluye:
  - Loader **robusto** que intenta varias URLs públicas (con fallback).
  - Normalización de encabezados (maneja acentos y espacios).
  - Cálculo de KPIs: facturación global/por tienda/por categoría, ticket promedio, n° de ventas.
  - Rankings de **Top/Bottom** por producto o categoría.
  - Calificación promedio por tienda (si existe la columna).
  - Costo de envío promedio por tienda (si existe la columna).
  - **Gráficos** rápidos con `matplotlib`.

---

## 📦 Requisitos
- Python 3.9+
- Librerías:
  - `pandas`
  - `requests`
  - `matplotlib`
  - `unicodedata` (estándar de Python)
  
Instalación (opcional, si corres localmente):
```bash
pip install pandas requests matplotlib
```

---

## ▶️ Instrucciones de ejecución

### Opción A: Google Colab (recomendada)
1. Abre **Google Colab** y sube `AluraStoreLatam_resuelto.ipynb`.
2. Ejecuta las celdas en orden. El loader intentará varias URLs por cada archivo (`tienda_1` a `tienda_4`).
3. Revisa las **tablas** y **gráficos** generados.  
4. (Opcional) Exporta resultados a `outputs/` (CSV/Excel/PNG), activando las líneas comentadas al final del notebook.

### Opción B: Local (Jupyter)
1. Clona/descarga el proyecto.
2. Crea un entorno virtual y activa:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS / Linux
   source .venv/bin/activate
   ```
3. Instala requisitos:
   ```bash
   pip install -r requirements.txt    # si lo usas
   # o
   pip install pandas requests matplotlib
   ```
4. Abre el notebook:
   ```bash
   jupyter lab  # o jupyter notebook
   ```
5. Ejecuta todas las celdas.

---

## 📊 Ejemplos de gráficos
El notebook genera (entre otros):
- **Barras**: Facturación por tienda (total)
- **Barras**: Top 10 categorías por facturación
- **Línea**: Facturación mensual
- (Opcional) Barras: Calificación promedio por tienda

> Si deseas guardar las imágenes, habilita las líneas comentadas en el notebook, por ejemplo:
```python
plt.savefig("outputs/facturacion_por_tienda.png", bbox_inches="tight", dpi=160)
```

---

## 🔍 Principales consultas incluidas
- **Análisis de facturación** (global, por tienda, por categoría, mensual).
- **Ventas por categoría** (con y sin costo de envío), participación % y ticket promedio.
- **Calificación promedio de la tienda** (global y por tienda).
- **Producto más/menos vendido** (por facturación y por unidades).
- **Costo de envío promedio por tienda**.

---

## 💡 Insights típicos (ejemplos)
> *Estos variarán según tus datos.*
- 2–3 categorías concentran >60% de la facturación → **foco comercial** en surtido y promociones.
- Diferencias de calificación entre tiendas sugieren **oportunidades operativas** (tiempos de entrega, atención).
- Envío promedio alto en una tienda específica → revisar **acuerdos logísticos**.
- Estacionalidad clara en meses concretos → planificar **stock y marketing**.

---

## 🧰 Consejos de uso
- Si cambian los nombres de columnas (acentos/espacios), el notebook usa una **normalización automática** para evitar errores.
- Si alguna URL pública falla, el loader prueba **alternativas**.
- Puedes **filtrar por fechas** (añadir `df.query` por rango) antes de calcular KPIs.
- Exporta tablas a CSV/Excel para compartir con otras áreas.

---

## 📄 Licencia
Uso educativo. Ajusta la licencia según tus necesidades.

## ✉️ Contacto
Si necesitas adaptar el análisis (nuevos KPIs, dashboards, filtros por país/ciudad), puedes describir los requerimientos y te comparto una versión extendida.
