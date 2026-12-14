⚙️ Arquitectura del Proyecto
# 🏦 Proyecto Big Data – Análisis de Pacientes, MongoDB y GitHub
## 📘 Descripción General

El proyecto simula un caso real del sector Salud, desde la creación y depuración de datos, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub e integración continua con Jenkins.

## 🗂️ Estructura del Proyecto

```bash
SaludDigital_2026/
│
├── data/
│   ├── base.csv
│   └── pacientes.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   ├── distribución_de_edades.png
│   ├── distribución_por_sexo.png
│   ├── pacientes_atendidos_por_servicio.png
│   └── promedio_de_montos_por_distrito.png
│
├── evidencia/
│   ├── 1_Crear_Carpetas.png
│   ├── 2_Creando_base.png
│   ├── 3_Creando_datos.png
│   ├── 4_ETL_LIMPIEZA.png
│   ├── 5_Conexion_MongoDB.png
│   ├── 6_Dataexport_MongoDB.png
│   └── 7_Reportes.png
│
├── ci/
│   ├── 1_Creando esquema.png
│   ├── 2_Generando_Datos.png
│   ├── 3_ETL.png
│   ├── 4_Conexion_Mongodb.png
│   └── 5_Reportes.png
│
├── git/
│   ├── 1er_commit.png
│   ├── 2do_commit.png
│   ├── 3er_commit.png
│   ├── 4to_commit.png
│   ├── 5to_commit.png
│   └── 6to_commit.png
│
├── scripts/
│   ├── 1_Crear_Carpetas.ipynb
│   ├── 2_Crear_Estructura.ipynb
│   ├── 3_Generar_Data_Turismo.ipynb
│   ├── 4_Proceso_ETL.ipynb
│   ├── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── .env.example
├── .gitignore
└── README.md
```
## 👨‍🏫 Autor

```bash
Proyecto desarrollado aplicando conceptos de Big Data, Vs Code, Python, MongoDB y Jenkins.
Jhosmer Jhonatan Saucedo Centurion
Fecha: 14.12.2026

## 📝 Conclusiones

- **Demanda por servicio:** El servicio más solicitado fue Medicina General con más de 40,000 atenciones, superando ampliamente a Cardiología, Odontología, Laboratorio y Pediatría, que rondan los 14,000 pacientes cada uno. Esto también refleja cómo el proceso de limpieza asignó a Medicina General los registros que originalmente venían vacíos o sin especificar.
- **Distribución por sexo:** Se observa una mayor participación del sexo femenino con un **75.3%** frente al **24.7%** del sexo masculino, tendencia influenciada por la imputación de valores nulos durante la etapa de limpieza de datos.
- **Comportamiento de edades:** Aunque los pacientes abarcan desde 1 hasta 90 años de forma pareja, se nota una concentración fuerte alrededor de los **45 años** (más de 50,000 registros), producto de haber rellenado las edades faltantes con la mediana para no perder información en el análisis.
- **Promedio de montos por distrito:** Los ingresos promedio son bastante estables entre todos los distritos analizados, manteniéndose entre **S/ 424.02** (Trujillo) y **S/ 427.63** (San Isidro), lo que indica un gasto similar por paciente sin importar su ubicación.
- **Entorno:** Trabajar con Python, MongoDB, Git/GitHub y Jenkins permitió automatizar todo el flujo de datos de forma ordenada, asegurando que la información esté limpia, respaldada en la nube y validada en cada avance.