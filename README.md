# embedded-system-db-mongo

> MongoDB database for flexible analytics data and machine learning model storage in the Embedded Hardware-Software System.  
> *Base de datos MongoDB para datos analíticos flexibles y almacenamiento de modelos de aprendizaje automático del Sistema Embebido Hardware-Software.*

---

## Language / Idioma

- [English Documentation](#en--english)
- [Documentación en Español](#es--español)

---

## EN | English

### Overview

This repository manages the NoSQL database component of the system. It is powered by MongoDB and serves as the primary storage layer for high-volume, flexible schema data oriented toward analytics workloads, time-series telemetry, and machine learning model inputs and outputs.

### Role in the Ecosystem

MongoDB complements PostgreSQL within the system's dual-database strategy. While PostgreSQL enforces relational structure and ACID compliance for operational data, MongoDB handles data that is too variable or voluminous for a fixed schema. It is consumed by the AI API (`embedded-system-api-ai`) for model training and inference, and may also be written to by the Core API when storing raw or aggregated telemetry.

Primary responsibilities:

- Raw and aggregated time-series telemetry from devices.
- Feature datasets for machine learning model training.
- Inference results and model prediction outputs.
- Flexible documents that do not conform to a fixed relational schema.

### Technology Stack

| Component | Technology |
|:---|:---|
| Database Engine | MongoDB 7+ |
| Deployment | Docker / Docker Compose |
| ODM (optional) | Beanie / Motor (async Python) |

### Prerequisites

- Docker 24+ and Docker Compose v2+
- Open network port: `27017`

### Project Structure

```
embedded-system-db-mongo/
├── init/                  # Initialization scripts run on first container start
├── scripts/               # Utility scripts (backup, restore, index management)
├── docker-compose.yml
└── README.md
```

### Environment Variables

| Variable | Description | Default |
|:---|:---|:---|
| `MONGO_INITDB_ROOT_USERNAME` | Root admin username | `admin` |
| `MONGO_INITDB_ROOT_PASSWORD` | Root admin password | *(required)* |
| `MONGO_INITDB_DATABASE` | Initial database name | `embedded_analytics` |
| `MONGO_PORT` | Exposed port | `27017` |

### Setup and Deployment

```bash
# Start the database
docker compose up -d

# View database logs
docker compose logs -f mongo

# Connect via Mongo shell
docker compose exec mongo mongosh -u admin -p

# Stop the database
docker compose down
```

### Collection Design Guidelines

- Use separate collections per data domain (e.g., `telemetry_raw`, `telemetry_aggregated`, `model_predictions`).
- Include `device_id` and `timestamp` fields as indexed keys in all telemetry collections.
- Do not replicate data that already exists in PostgreSQL; MongoDB stores complementary, analytics-oriented documents only.

---

## ES | Español

### Descripción General

Este repositorio gestiona el componente de base de datos NoSQL del sistema. Funciona sobre MongoDB y actúa como la capa principal de almacenamiento para datos de alto volumen, esquema flexible, orientados a cargas de trabajo analíticas, telemetría en series de tiempo y entradas/salidas de modelos de aprendizaje automático.

### Rol en el Ecosistema

MongoDB complementa a PostgreSQL dentro de la estrategia de doble base de datos del sistema. Mientras PostgreSQL aplica estructura relacional y cumplimiento ACID para datos operativos, MongoDB gestiona datos demasiado variables o voluminosos para un esquema fijo. Es consumido por la API de IA (`embedded-system-api-ai`) para entrenamiento e inferencia de modelos, y también puede ser escrito por la API Core al almacenar telemetría cruda o agregada.

Responsabilidades principales:

- Telemetría cruda y agregada en series de tiempo proveniente de los dispositivos.
- Conjuntos de datos de características para entrenamiento de modelos de aprendizaje automático.
- Resultados de inferencia y salidas de predicciones de modelos.
- Documentos flexibles que no se ajustan a un esquema relacional fijo.

### Stack Tecnológico

| Componente | Tecnología |
|:---|:---|
| Motor de Base de Datos | MongoDB 7+ |
| Despliegue | Docker / Docker Compose |
| ODM (opcional) | Beanie / Motor (Python asíncrono) |

### Prerequisitos

- Docker 24+ y Docker Compose v2+
- Puerto de red abierto: `27017`

### Estructura del Proyecto

```
embedded-system-db-mongo/
├── init/                  # Scripts de inicialización ejecutados al primer arranque del contenedor
├── scripts/               # Scripts de utilidad (backup, restore, gestión de índices)
├── docker-compose.yml
└── README.md
```

### Variables de Entorno

| Variable | Descripción | Valor por defecto |
|:---|:---|:---|
| `MONGO_INITDB_ROOT_USERNAME` | Usuario root administrador | `admin` |
| `MONGO_INITDB_ROOT_PASSWORD` | Contraseña root administrador | *(requerido)* |
| `MONGO_INITDB_DATABASE` | Nombre de la base de datos inicial | `embedded_analytics` |
| `MONGO_PORT` | Puerto expuesto | `27017` |

### Configuración y Despliegue

```bash
# Iniciar la base de datos
docker compose up -d

# Ver logs de la base de datos
docker compose logs -f mongo

# Conectar vía Mongo shell
docker compose exec mongo mongosh -u admin -p

# Detener la base de datos
docker compose down
```

### Directrices de Diseño de Colecciones

- Utilizar colecciones separadas por dominio de datos (p. ej., `telemetry_raw`, `telemetry_aggregated`, `model_predictions`).
- Incluir los campos `device_id` y `timestamp` como claves indexadas en todas las colecciones de telemetría.
- No replicar datos que ya existan en PostgreSQL; MongoDB almacena exclusivamente documentos complementarios orientados a analítica.
