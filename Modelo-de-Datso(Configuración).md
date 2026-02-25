# Modelo de Datos

## Tabla calls

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id | TEXT | Hash SHA256 del URL |
| source | TEXT | Entidad convocante |
| title | TEXT | Título de la convocatoria |
| url | TEXT | Enlace original |
| snippet | TEXT | Extracto |
| detected_deadline | TEXT | Fecha ISO |
| detected_language | TEXT | es / en / mixed |
| fetched_at | TEXT | Fecha de scraping |
| first_seen_at | TEXT | Primera detección |

## Deduplicación
Se realiza mediante hash SHA256 del URL.

## Filtros Activos
- Solo convocatorias vigentes
- Opcional: solo año actual