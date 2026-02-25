# Sistema de Monitoreo de Convocatorias

Plataforma automatizada para la recolección, análisis, priorización y visualización de convocatorias académicas, científicas y de financiamiento con énfasis en México.

## Objetivo

Reducir la fricción en la identificación de oportunidades estratégicas y mejorar el tiempo de respuesta institucional ante convocatorias vigentes.

## Componentes Principales

- Scraper automatizado (HTML + RSS)
- Normalización y extracción de fechas
- Base de datos SQLite
- Exportación CSV y Digest Markdown
- Dashboard en Streamlit
- Automatización vía GitHub Actions
- Envío semanal por correo institucional

## Flujo General

Fuentes → Scraper → Normalización → SQLite → CSV/Digest → Dashboard + Email

## Documentación

- [Architecture](Architecture)
- [Data Model](Data-Model)
- [Configuration](Configuration)
- [Deployment](Deployment)
- [Security](Security)
- [Running Locally](Running-Locally)
- [Source Health & QA](Source-Health-&-QA)