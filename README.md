<p align="center"><img src="assets/banner.webp" alt="Educational web scraper for an online building-supplies shop" width="100%"></p>

<p align="center"><img src="https://img.shields.io/badge/-Learning%20project%202025-0b1120?style=flat-square" alt="Learning project 2025"> <img src="https://img.shields.io/badge/license-MIT-22d3ee?style=flat-square&labelColor=0b1120" alt="License"></p>
<p align="center"><a href="#english">English</a> · <a href="#español">Español</a></p>

## English

# Educational web scraper for an online building-supplies shop

> **Learning project (2025).** Kept as a record of how I learned. It is not maintained; see my [current work](https://arielgiamportone.github.io/en/).

An educational scraping project for the Luluka Baraka online shop (lulukabaraka.com). It extracts product categories, product lists and product details (price, description, variants), with and without logging in through the site's ASP.NET form. It offers two command-line scripts and a Streamlit interface that exports the results to Excel.

### What it does

- Category, product list and product detail extraction with requests + BeautifulSoup, with fallback selectors
- Login handling with hidden form fields (ViewState/CSRF) and a session
- Pauses between requests
- Streamlit UI with progress bars, product limit and Excel download (openpyxl)

### Data

lulukabaraka.com product pages (scraped live)

### Stack

`requests` · `beautifulsoup4` · `pandas` · `streamlit` · `openpyxl`

### Run it

```bash
pip install -r requirements.txt
python luluka_scraper.py
python luluka_scraper_login.py
streamlit run luluka_streamlit_app.py
```

### Notes and limitations

Scrapes a real commercial site, including content behind a login; check the shop's terms of service. The authenticated version needs a valid customer account.

## Español

# Scraper educativo para una tienda online de materiales de construcción

> **Proyecto de aprendizaje (2025).** Lo conservo como registro de cómo aprendí. No se mantiene; mi [trabajo actual](https://arielgiamportone.github.io/) está en el portfolio.

Proyecto educativo de scraping sobre la tienda online Luluka Baraka (lulukabaraka.com). Extrae categorías, listados y detalles de producto (precio, descripción, variantes), con y sin inicio de sesión mediante el formulario ASP.NET de la web. Incluye dos scripts de línea de comandos y una interfaz en Streamlit que exporta los resultados a Excel.

### Qué hace

- Extracción de categorías, listados y detalles con requests + BeautifulSoup, con selectores de respaldo
- Inicio de sesión con campos ocultos del formulario (ViewState/CSRF) y sesión HTTP
- Pausas entre peticiones
- Interfaz Streamlit con barras de progreso, límite de productos y descarga en Excel (openpyxl)

### Datos

Páginas de producto de lulukabaraka.com (extracción en vivo)

### Tecnologías

`requests` · `beautifulsoup4` · `pandas` · `streamlit` · `openpyxl`

### Cómo ejecutarlo

```bash
pip install -r requirements.txt
python luluka_scraper.py
python luluka_scraper_login.py
streamlit run luluka_streamlit_app.py
```

### Notas y limitaciones

Hace scraping de una web comercial real, incluido contenido tras inicio de sesión; conviene revisar las condiciones de uso de la tienda. La versión autenticada necesita una cuenta de cliente válida.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · MIT</sub></p>
