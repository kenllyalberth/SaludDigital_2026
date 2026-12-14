# SaludDigital 2026

Prototipo de análisis de pacientes y servicios del Centro Médico Bienestar 2026. El proyecto usa datos simulados para estudiar qué servicios se solicitan, cómo se distribuyen las edades y el sexo registrado, y cuál es el monto promedio por distrito.

## Estructura

| Carpeta | Contenido previsto |
| --- | --- |
| `scripts/` | Notebooks de generación, limpieza, carga y análisis. |
| `data/` | Esquema base y datos simulados de pacientes. |
| `database/` | CSV limpio para la carga a MongoDB. |
| `reports/` | Gráficos y reporte tabular. |
| `ci/` | Evidencias de la validación en Jenkins. |
| `git/` | Capturas del historial de commits. |

## Flujo de trabajo

1. Crear las carpetas del proyecto.
2. Definir los ocho campos de pacientes en `data/base.csv`.
3. Generar 100 000 filas simuladas con casos para practicar la limpieza.
4. Quitar duplicados, tratar valores faltantes, normalizar fechas y validar tipos. Guardar el resultado en `database/pacientes_clean.csv`.
5. Cargar los datos limpios en la colección `SaludDigital_2026.pacientes`.
6. Generar tres gráficos y una tabla de montos promedio por distrito.

## Ejecución y estado

Abre la carpeta del proyecto en Visual Studio Code y ejecuta los notebooks de `scripts/` en orden numérico con un kernel de Python. La primera fase está implementada y verificada con `scripts/1_Crear_Carpetas.ipynb`. Las demás fases, la validación de Jenkins y las conclusiones se documentarán conforme se completen.
