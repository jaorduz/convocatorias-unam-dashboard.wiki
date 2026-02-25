# Arquitectura del Sistema

## Diseño por Capas

### 1. Capa de Ingesta
- requests
- BeautifulSoup
- feedparser
- Manejo de errores HTTP (404/500)
- Timeout controlado

### 2. Capa de Normalización
- Extracción de fechas (dateutil)
- Detección de idioma
- Filtro por vigencia
- Deduplicación por hash

### 3. Persistencia
- SQLite
- Tabla calls
- first_seen_at
- Cleanup por antigüedad

### 4. Exportación
- data/calls.csv
- data/digest.md

### 5. Presentación
- Dashboard Streamlit
- Filtros por entidad
- Clasificación estratégica

### 6. Orquestación
- GitHub Actions (cron semanal)
- Commit automático de datos
- Despliegue automático en Streamlit Cloud

---

## Diagrama Lógico

Fuentes Web  
↓  
Scraper  
↓  
Parser  
↓  
SQLite  
↓  
CSV + Digest  
↓  
Dashboard + Email