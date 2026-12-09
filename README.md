# Análisis Exploratorio de Datos (EDA): Campañas de Marketing Bancario

## 1. Descripción del proyecto
Este repositorio contiene un **Análisis Exploratorio de Datos (EDA)** desarrollado en Python sobre las campañas de marketing directo (llamadas telefónicas) de una entidad bancaria para comercializar depósitos a plazo fijo, integrando los registros de contactos con la información sociodemográfica de los clientes.

* El desarrollo técnico completo, tablas estadísticas y visualizaciones se encuentran en `NOTEBOOKS/PROYECTO_BANCARIO.ipynb`.
* El **informe explicativo completo del proyecto** (metodología, hallazgos, interpretación de resultados y recomendaciones) se encuentra ubicado dentro de la carpeta `CSV/`.

---

## 2. Estructura del repositorio
```text
PROYECTO PYTHON/
├── CSV/
│   ├── bank-additional.csv          # Dataset original con registros de llamadas y variables económicas
│   ├── customer-details.xlsx        # Archivo Excel original con datos demográficos (hojas: 2012, 2013, 2014)
│   ├── bank_customers_clean.csv     # Dataset final limpio y unificado generado tras el preprocesamiento
│   └── Informe Explicativo EDA.pdf     # Informe explicativo detallado del proyecto y sus conclusiones
├── NOTEBOOKS/
│   └── PROYECTO_BANCARIO.ipynb      # Jupyter Notebook con el código documentado, análisis y gráficos
└── README.md                        # Documentación técnica del repositorio
