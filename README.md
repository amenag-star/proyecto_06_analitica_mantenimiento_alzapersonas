# Proyecto 06: Analítica de Mantenimiento y Repuestos en Equipos Alzapersonas

## Descripción del proyecto

Este proyecto analiza información histórica relacionada con órdenes de trabajo, mantenciones, presupuestos y consumo de repuestos asociados a equipos alzapersonas y sistemas limpiafachadas.

El objetivo fue transformar registros operacionales en indicadores útiles para mantenimiento, planificación, abastecimiento y control de gestión, aplicando herramientas de Data Science con Python.

Por tratarse de información proveniente de una base real de trabajo, los datos sensibles fueron excluidos o anonimizados antes de generar los resultados publicables.

---

## Contexto

En empresas de servicios técnicos e industriales, las órdenes de trabajo y los registros de mantenimiento contienen información valiosa para responder preguntas como:

* ¿Qué equipos concentran mayor cantidad de servicios?
* ¿Qué clientes requieren mantenciones más frecuentes?
* ¿Qué repuestos se consumen con mayor recurrencia?
* ¿Qué componentes tienen mayor impacto relativo en costos?
* ¿Cómo evoluciona la carga de trabajo en el tiempo?
* ¿Qué información puede apoyar la planificación de mantenciones?

Este proyecto aborda esas preguntas desde una mirada analítica, conectando mantenimiento industrial, abastecimiento y gestión operacional.

---

## Objetivo general

Analizar órdenes de trabajo, mantenciones y consumo de repuestos en equipos alzapersonas, utilizando Python para generar indicadores, reportes y visualizaciones que apoyen la toma de decisiones en mantenimiento y planificación operacional.

---

## Objetivos específicos

* Revisar y perfilar bases históricas de órdenes de trabajo y presupuestos.
* Identificar columnas sensibles y aplicar criterios de anonimización.
* Construir una base pública procesada y segura.
* Analizar la evolución mensual de órdenes de trabajo.
* Identificar clientes anonimizados con mayor cantidad de servicios.
* Analizar tipos de mantención más frecuentes.
* Identificar repuestos más utilizados.
* Construir análisis tipo Pareto para consumo de repuestos.
* Analizar equipos anonimizados con mayor recurrencia de OT.
* Explorar recurrencia de mantenciones por cliente.
* Generar reportes y gráficos para portafolio profesional.

---

## Consideraciones de privacidad

Las bases originales contienen información sensible de clientes, contactos, direcciones, teléfonos, RUT, observaciones internas y datos operacionales.

Por este motivo:

* Los archivos originales no se publican en GitHub.
* La carpeta `data/raw/` está excluida mediante `.gitignore`.
* Los clientes fueron anonimizados como `Cliente_001`, `Cliente_002`, etc.
* Los equipos/modelos fueron anonimizados como `Equipo_001`, `Equipo_002`, etc.
* Los repuestos fueron anonimizados como `Repuesto_001`, `Repuesto_002`, etc.
* Se evitó publicar textos libres, notas internas o descripciones sensibles.
* Los costos se trabajaron como índices o valores relativos para fines analíticos.

---

## Estructura del proyecto

```text
proyecto_06_analitica_mantenimiento_alzapersonas/
│
├── data/
│   ├── raw/
│   │   └── README.md
│   └── processed/
│       └── base_operacional_mantenimiento_publica_anonimizada.csv
│
├── docs/
│
├── notebooks/
│   └── 01_analisis_mantenimiento_alzapersonas.ipynb
│
├── outputs/
│   ├── graficos/
│   └── reportes/
│
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Herramientas utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook
* OpenPyXL
* Git / GitHub

---

## Metodología

El proyecto se desarrolló en las siguientes etapas:

1. Carga de bases históricas desde archivos Excel.
2. Revisión estructural de columnas, dimensiones y tipos de datos.
3. Identificación de columnas sensibles.
4. Anonimización de clientes, equipos/modelos y repuestos.
5. Construcción de una base pública procesada.
6. Análisis de órdenes de trabajo por periodo.
7. Análisis de clientes anonimizados con mayor frecuencia de OT.
8. Análisis de tipos de mantención.
9. Análisis de consumo de repuestos.
10. Construcción de Pareto de repuestos por consumo y costo relativo.
11. Análisis de equipos anonimizados con mayor cantidad de OT.
12. Análisis de recurrencia de mantenciones.
13. Exportación de gráficos y reportes.

---

## Indicadores analizados

El análisis considera indicadores como:

* Cantidad de registros operacionales.
* Cantidad de órdenes de trabajo únicas.
* Cantidad de clientes anonimizados.
* Cantidad de equipos/modelos anonimizados.
* Cantidad de repuestos anonimizados.
* Evolución mensual de órdenes de trabajo.
* Top de clientes anonimizados por cantidad de OT.
* Tipos de mantención más frecuentes.
* Repuestos más utilizados.
* Pareto de repuestos por consumo.
* Pareto de repuestos por costo relativo.
* Equipos anonimizados con mayor cantidad de OT.
* Recurrencia promedio de mantenciones por cliente.

---

## Resultados generados

El proyecto genera reportes en formato CSV en:

```text
outputs/reportes/
```

Y gráficos en formato PNG en:

```text
outputs/graficos/
```

Entre las visualizaciones generadas se incluyen:

* Evolución mensual de órdenes de trabajo.
* Top clientes anonimizados por cantidad de OT.
* Tipos de mantención más frecuentes.
* Top equipos anonimizados por cantidad de OT.
* Pareto de repuestos por consumo.
* Pareto de repuestos por costo relativo.
* Repuestos anonimizados más utilizados.

---

## Hallazgos principales

A partir del análisis se identificaron patrones relevantes para la gestión de mantenimiento:

* Existen clientes anonimizados que concentran una mayor cantidad de órdenes de trabajo.
* Algunos equipos anonimizados presentan mayor recurrencia de servicios.
* Ciertos repuestos concentran una proporción importante del consumo total.
* El análisis tipo Pareto permite identificar repuestos críticos para planificación de stock.
* La evolución mensual de OT permite observar cambios en la carga operacional.
* La calidad del dato es un punto relevante, especialmente en campos como modelo/equipo, donde existen registros sin información completa.
* La base permite generar una primera aproximación para planificación de mantenciones y gestión de repuestos.

---

## Aplicación práctica

Este tipo de análisis puede ser útil para:

* Planificación de mantenimiento preventivo.
* Priorización de clientes o equipos con mayor recurrencia.
* Identificación de repuestos críticos.
* Apoyo a compras y abastecimiento.
* Control de gestión de servicios técnicos.
* Detección de patrones de trabajo correctivo.
* Construcción futura de alertas o dashboards operacionales.

---

## Limitaciones del análisis

Este proyecto presenta algunas limitaciones:

* Los datos provienen de registros históricos operacionales y pueden contener errores o campos incompletos.
* Algunos campos de modelo/equipo presentan valores no estandarizados.
* Las bases originales contienen información sensible, por lo que fueron anonimizadas.
* El análisis es descriptivo y no constituye un modelo predictivo definitivo.
* Para predicción de fallas se requerirían variables adicionales, como horas de uso, historial técnico detallado, criticidad de equipos y condiciones operacionales.
* Para planificación avanzada de mantenciones se requiere validar periodicidades con criterios técnicos y contractuales.

---

## Próximos pasos

Como continuidad del proyecto, se propone:

* Construir un dashboard interactivo en Streamlit, Power BI o Tableau.
* Incorporar reglas de alerta para clientes con mantenciones próximas.
* Mejorar clasificación de tipos de mantención.
* Analizar patrones de repuestos por equipo.
* Incorporar costos normalizados o categorías de costo.
* Desarrollar un modelo simple de predicción de consumo de repuestos.
* Crear una app de consulta de repuestos y programación de mantenciones.
* Integrar indicadores de seguridad operacional y prevención de riesgos.

---

## Conclusión

Este proyecto demuestra cómo registros históricos de mantenimiento pueden transformarse en información útil para la gestión operacional.

A través de Python, fue posible estructurar datos provenientes de órdenes de trabajo, anonimizar información sensible, generar indicadores, visualizar patrones y construir una base publicable para análisis.

El proyecto conecta experiencia industrial real con herramientas de Data Science, aportando una mirada aplicada a mantenimiento, abastecimiento, planificación y control de gestión.
