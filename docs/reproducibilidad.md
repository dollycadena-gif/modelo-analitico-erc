# Reproducibilidad v0.2

Dos ejecuciones del mismo escenario sintético (semilla 42), no dos semillas independientes. Los registros originales se conservan en `results/ejecuciones/`. El consolidado diferencia los identificadores y agrega ENTORNO. Las fechas originales no incluyen zona horaria. Los resultados y datos publicados corresponden a Colab; los registros de VS Code se limitan al entorno y resumen experimental aportados.

| Entorno | Python | Pandas | NumPy | Sistema |
|---|---|---|---|---|
| VS Code | 3.15.2 | 3.1.1 | 2.5.4 | Windows AMD64 |
| Colab | 3.13.18 | 2.2.3 | 2.4.6 | Linux x86_64 |

Coincidieron 50.857 ocurrencias, 16.039 grupos, 15.766 mediciones resueltas, 9.931 resueltas en 2026 y 275 resultados KPI (conteos reportados en ambas ejecuciones). Se aprobaron 76/76 controles, 18/18 conciliaciones y 10/10 casos. No se verificó igualdad de todos los archivos ni robustez multisemilla. E5a = 100% sobre los diez casos ejecutados; cobertura 10/60 = 16,67%. Las conciliaciones no son necesariamente independientes de los controles.

El notebook público conserva el código y Markdown originales; se limpiaron las salidas para reducir exposición accidental. El flujo escribe sus nuevas salidas en ACA2_Flujo_Sintetico/ y sobrescribe su registro experimental al repetirlo; conservar cada corrida por separado. No se deben sustituir los registros históricos publicados.
