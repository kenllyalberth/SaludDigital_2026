# 🏥 Proyecto Big Data – Análisis de Pacientes con Python, MongoDB y GitHub

## 📘 Descripción General

SaludDigital 2026 es un proyecto de análisis de datos del Centro Médico Bienestar 2026. Con datos simulados, el proyecto permite identificar qué servicios reciben más atenciones, cómo se distribuyen las edades y el sexo de los pacientes, y cuál es el monto promedio por distrito.

El trabajo sigue el flujo de BancoDigital, desde la generación y limpieza de archivos CSV hasta el almacenamiento en MongoDB y la visualización con Python. Git y GitHub registran los cambios del proyecto, y Jenkins se utilizará para validar la integración continua.

## 🚀 Fases del Proyecto

1. **Creación de carpetas.** Preparar la estructura de SaludDigital con Python.
2. **Definición del esquema.** Crear `base.csv` con los campos `id_paciente`, `nombre`, `edad`, `sexo`, `distrito`, `servicio`, `fecha_atencion` y `monto`.
3. **Generación de datos.** Simular 100 000 filas con duplicados, valores faltantes y datos inconsistentes.
4. **Proceso ETL.** Eliminar duplicados, tratar nulos, normalizar fechas y validar tipos antes de exportar `pacientes_clean.csv`.
5. **Almacenamiento en MongoDB.** Cargar el CSV limpio en la colección `SaludDigital_2026.pacientes`.
6. **Visualización.** Elaborar un gráfico de barras de pacientes atendidos por servicio, un gráfico circular por sexo, un histograma de edades y una tabla de montos promedio por distrito.

## 🧠 Competencias a Desarrollar

- Organizar proyectos en Visual Studio Code y controlar sus versiones con Git y GitHub.
- Generar, limpiar y analizar datos con Python, pandas y NumPy.
- Cargar y consultar datos de pacientes en MongoDB.
- Comunicar resultados con gráficos de Matplotlib y reportes tabulares.
- Validar la ejecución del proyecto mediante Jenkins.

## 🗂️ Estructura Prevista del Proyecto

```text
SaludDigital_2026/
├── data/
│   ├── base.csv
│   └── pacientes.csv
├── database/
│   └── pacientes_clean.csv
├── reports/
│   ├── pacientes_atendidos_por_servicio.png
│   ├── distribución_por_sexo.png
│   ├── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
├── ci/
│   ├── job_jenkins1.png
│   ├── job_jenkins2.png
│   ├── job_jenkins3.png
│   ├── job_jenkins4.png
│   └── job_jenkins5.png
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Turismo.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
└── README.md
```

## 🧰 Requisitos

- Python con Jupyter, pandas, NumPy, Matplotlib y PyMongo.
- Visual Studio Code con las extensiones Python y Jupyter.
- MongoDB para almacenar y consultar la colección de pacientes.
- Git Bash y una cuenta de GitHub para el versionamiento.
- Jenkins para la validación de integración continua.

## 🌐 Versionamiento

Desde Git Bash, verifica los cambios, prepara los archivos de la tarea y registra un commit. Cuando el repositorio remoto ya esté configurado, sube los cambios a GitHub.

```bash
git status
git add README.md
git commit -m "Actualizar la documentación de SaludDigital"
git push origin main
```

La carpeta `git/` reunirá las seis capturas de commits solicitadas. La carpeta `ci/` reunirá las cinco capturas de Jenkins.

## 📊 Resultados y Conclusiones

El ETL procesó 100 000 filas, eliminó 500 duplicados y dejó 99 500 registros. El notebook de reportes leyó los 99 500 documentos desde MongoDB.

- Cardiología registró 19 887 pacientes y fue el servicio con mayor frecuencia, seguido de Odontología con 19 837.
- La distribución por sexo fue casi uniforme: 49 756 registros masculinos y 49 744 femeninos.
- El histograma se calculó con 98 587 edades válidas. Quedaron 913 registros sin edad.
- Lince tuvo el mayor monto promedio entre los distritos identificados, con S/ 276.44.

Estos resultados describen los datos simulados del laboratorio. La validación de Jenkins está pendiente.

### Reportes disponibles

- [Pacientes atendidos por servicio](reports/pacientes_atendidos_por_servicio.png)
- [Distribución por sexo](reports/distribución_por_sexo.png)
- [Distribución de edades](reports/distribución_de_edades.png)
- [Monto promedio por distrito](reports/promedio_de_montos_por_distrito.png)

## 👤 Autor

Kenlly Alberth Robles Morales
