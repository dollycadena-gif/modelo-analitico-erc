# Modelo analítico para el seguimiento de ERC — ACA 2

Versión académica 0.2. Prototipo técnico de integración longitudinal, calidad, selección de mediciones, modelo dimensional e indicadores para enfermedad renal crónica (ERC).

## Datos y alcance

Exclusivamente datos artificiales, sin calibración institucional. Semilla 42; 1.050 identificadores, universo de 1.000 pacientes, nueve cortes de enero a septiembre de 2026. QUERY complementa el universo MES A MES. Las distribuciones y defectos son parámetros de simulación, no estimaciones clínicas.

## Reproducción

1. Abrir `notebooks/04_Flujo_Sintetico_ACA2.ipynb` en Google Colab o Jupyter.
2. Usar Python 3.13.18 y las dependencias de `requirements.txt` para replicar el entorno Colab registrado (en Colab pueden estar preinstaladas; comprobar versiones). En un entorno local compatible: `pip install -r requirements.txt`.
3. Ejecutar todas las celdas en orden desde una sesión limpia. No requiere archivos externos. Genera `ACA2_Flujo_Sintetico/` con configuración, datos y resultados. No sustituir las evidencias históricas del repositorio.

## Resultados

| Indicador | Resultado |
|---|---:|
| Ocurrencias integradas | 50.857 |
| Grupos consolidados | 16.039 |
| Mediciones resueltas | 15.766 |
| Mediciones resueltas 2026 | 9.931 |
| Resultados KPI | 275 |
| Controles | 76/76 |
| Conciliaciones | 18/18 |
| Casos aprobados | 10/10 |
| E5a | 100% |
| Cobertura experimental | 16,67% |

Resultados principales coincidentes en VS Code y Colab. Véase [reproducibilidad](docs/reproducibilidad.md). Estado: APROBADO_ALCANCE_PARCIAL.

## Organización

- `notebooks/`: flujo autónomo de seis pasos.
- `config/`: parámetros y generación sintética.
- `data/raw/`, `data/processed/`: datos artificiales y modelo dimensional.
- `results/`: tablas de Colab y registro consolidado de dos ejecuciones; originales en `results/ejecuciones/`.
- `docs/`: documentación técnica.

## Limitaciones y ética

No contiene datos institucionales ni pretende validar clínicamente el algoritmo CAC. Pendientes: algoritmo integral, selección histórica a fecha de cada corte, variables administrativas e IPS, dashboard, casos restantes y evaluación clínica. Los KPI técnicos son provisionales. No se demuestra equivalencia de rendimiento ni robustez multisemilla. Licencia pendiente de definición.
