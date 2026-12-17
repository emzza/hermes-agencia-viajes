
# Hermes — Agente de Viajes con IA

Hermes es una plataforma de asistencia para viajes basada en inteligencia artificial. Su arquitectura integra un agente Agno, una API desarrollada con FastAPI y una interfaz web construida con Next.js.

Esta guía describe los requisitos, la configuración del entorno y los procedimientos para ejecutar el proyecto localmente mediante Docker Compose.

## Arquitectura y tecnologías

| Componente | Tecnología | Puerto |
|---|---|---|
| Frontend | Next.js + React + TypeScript | 3001 |
| Backend | Python + FastAPI | 8000 |
| Agente | Agno | 8765 (interno) |
| Infraestructura | Docker Compose | — |

El agente se comunica con el backend mediante la red interna de Docker. El puerto 8765 no está publicado en el host en la configuración actual.

## Requisitos previos

Antes de comenzar, asegurarse de disponer de:

- Git.
- Docker Desktop con Docker Compose v2.
- Una cuenta y una API Key de OpenRouter.

Verificar las instalaciones:

```bash
git --version
docker --version
docker compose version
```

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/emzza/hermes-agencia-viajes.git
cd hermes-agencia-viajes
```

## Configuración del entorno

Crear un archivo `.env` en la raíz del proyecto, junto a `docker-compose.yml`.

Agregar la siguiente variable:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
```

Reemplazar el valor de ejemplo por una API Key válida de OpenRouter.

**Seguridad:** no compartir credenciales ni incluir el archivo `.env` en commits o Pull Requests.

## Ejecución

Desde la raíz del proyecto, ejecutar:

```bash
docker compose up --build
```

Docker Compose construirá las imágenes y levantará los servicios definidos en `docker-compose.yml`.

Para ejecutar los servicios en segundo plano:

```bash
docker compose up --build -d
```

## Acceso a los servicios

Una vez iniciados los contenedores:

- Frontend: http://localhost:3001
- Backend: http://localhost:8000
- Documentación interactiva de la API: http://localhost:8000/docs

El agente Hermes utiliza el puerto 8765 dentro de la red interna de Docker.

## Verificación y diagnóstico

Consultar el estado de los contenedores:

```bash
docker compose ps
```

Consultar los registros de todos los servicios:

```bash
docker compose logs -f
```

Consultar los registros de un servicio específico:

```bash
docker compose logs -f backend
```

Para detener los servicios:

```bash
docker compose down
```

## Estructura del proyecto

```text
hermes-agencia-viajes/
├── backend/              # API, lógica de negocio y herramientas
├── frontend/             # Aplicación web Next.js
├── hermes/               # Agente Agno
├── docker-compose.yml    # Orquestación de servicios
├── .gitignore
└── SETUP.md              # Documentación de instalación
```

## Configuración y contribuciones

Se recomienda mantener las configuraciones de entorno fuera del control de versiones, documentar los cambios relevantes y validar los servicios antes de proponer modificaciones.

Para contribuir, trabajar sobre una rama independiente y enviar un Pull Request hacia `main`, describiendo el propósito, alcance y validaciones realizadas.

---

Hermes — Documentación técnica del proyecto.
