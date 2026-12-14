⚙️ Arquitectura del Proyecto
# 🏦 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub
## 📘 Descripción General

El proyecto simula un caso real del sector Salud, desde la creación y depuración de datos, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   └── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   └── pacientes_atendidos_por_servicio.png
│   └── distribución_por_sexo.png
│   └── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   └── job_jenkins1.png
│   └── job_jenkins2.png
│   └── job_jenkins3.png
│   └── job_jenkins4.png
│   └── job_jenkins5.png
│   └── job_jenkins6.png
│   └── job_jenkins7.png
│
├── git/
│   └── 1er_commit.png
│   └── 2do_commit.png
│   └── 3er_commit.png
│   └── 4to_commit.png
│   └── 5to_commit.png
│   └── 6to_commit.png
│   └── 7mo_commit.png
│
├── evidence/
│   └── evidence_1.png
│   └── evidence_2.png
│   └── evidence_3.png
│   └── evidence_4.png
│   └── evidence_5.png
│   └── evidence_6.png
│   └── evidence_7.png
│
├── scripts/
│   └── 1_Crear_Carpetas.ipynb
│   └── 2_Crear_Estructura.ipynb
│   └── 3_Generar_Pacientes.ipynb
│   └── 4_Proceso_ETL.ipynb
│   └── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│   └── main.ipynb
│
├── README.md
```
## 👨‍🏫 Autor

```bash
Proyecto desarrollado aplicando conceptos de Big Data, Vs Code, Python, MongoDB y Jenkins.
Moisés Eduardo Quito Montoya
Fecha: 14.12.2026
```

## Fases del proyecto

1. **Estructura de carpetas** — `scripts/1_Crear_Carpetas.ipynb` crea `data/`, `database/`, `reports/`, `ci/`, `git/` y `scripts/` usando `os` y `pathlib`.
2. **Esquema base** — `scripts/2_Crear_Estructura.ipynb` crea `data/base.csv` con las columnas `id_paciente`, `nombre`, `edad`, `sexo`, `distrito`, `servicio`, `fecha_atencion` y `monto`.
3. **Generación de datos** — `scripts/3_Generar_Pacientes.ipynb` crea 100 000 filas sintéticas en `data/pacientes.csv`, con valores ausentes, marcadores `NA`, duplicados y variaciones de formato para practicar la limpieza.
4. **ETL** — `scripts/4_Proceso_ETL.ipynb` normaliza los campos, elimina duplicados, corrige tipos y fechas, imputa valores numéricos y completa campos categóricos. Las fechas inválidas o ausentes se excluyen porque no se les asigna una fecha inventada. El resultado se guarda en `database/pacientes_clean.csv`.
5. **MongoDB** — `scripts/5_Loading_MongoDB.ipynb` carga el CSV limpio por lotes en la base `SaludDigital_2026`, colección `pacientes`. Usa `id_paciente` para actualizar registros existentes al repetir la carga.
6. **Reportes** — `scripts/6_Reportes.ipynb` consulta MongoDB local y crea gráficos de atenciones por servicio, distribución por sexo, distribución de edades y una tabla de montos promedio por distrito.

## Resultados visuales

Los siguientes reportes se generan en `reports/` al ejecutar la Fase 6.

### Pacientes atendidos por servicio

![Pacientes atendidos por servicio](reports/pacientes_atendidos_por_servicio.png)

### Distribución por sexo

![Distribución de pacientes por sexo](reports/distribución_por_sexo.png)

### Distribución de edades

![Distribución de edades](reports/distribución_de_edades.png)

### Monto promedio por distrito

![Monto promedio por distrito](reports/promedio_de_montos_por_distrito.png)

El detalle tabular también está disponible en [`reports/promedio_de_montos_por_distrito.csv`](reports/promedio_de_montos_por_distrito.csv).

## Resultados y conclusiones

- MongoDB contiene **97 645 documentos** en `SaludDigital_2026.pacientes`, según la carga observada en MongoDB Compass. La diferencia frente a las 100 000 filas generadas se debe a la depuración aplicada en el ETL.
- **Odontología** registra la mayor cantidad de atenciones (**9 633**). Entre los servicios especificados, **Emergencia** registra la menor (**9 313**). Además, **2 383** filas tienen el servicio como “No especificado”, lo que refleja valores ausentes de origen.
- La distribución por sexo es cercana al equilibrio: **51,6 % M** y **48,4 % F**.
- La mediana de edad es **48 años**. El pico visible alrededor de esa edad está influido por la imputación con la mediana de edades ausentes o inválidas; no debe interpretarse como una concentración natural de pacientes.
- Entre los distritos especificados, el mayor monto promedio corresponde a **Arequipa (S/ 466,43)** y el menor a **Miraflores (S/ 458,13)**. La diferencia es de **S/ 8,30**, por lo que los promedios simulados son bastante similares. La categoría “No especificado” presenta S/ 458,11 y 2 640 atenciones, pero no corresponde a un distrito identificable.

Estos resultados describen el conjunto generado para la actividad. Por ser datos sintéticos y aleatorios, no permiten inferir demanda, comportamiento de pacientes ni diferencias reales entre distritos o servicios.