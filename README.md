# tfg-metadatos-proyecto

Despliegue completo de la herramienta de generación de metadatos DCAT-AP (TFG).

## Arquitectura

| Servicio | Imagen | Puerto | Qué hace |
|---|---|---|---|
| front | ghcr.io/strast-upm/tfg-metadatos-front | 3000 | Página web |
| back | ghcr.io/strast-upm/tfg-metadatos-back | 8000 | API (FastAPI) con el generador de metadatos |
| db | postgres:16 | 5432 | Base de datos |
| pgadmin | dpage/pgadmin4 | 5050 | Opcional: ver la base de datos |

El front llama al back por HTTP y solo el back habla con la base de datos.

Código fuente de cada pieza:

- Back: https://github.com/STRAST-UPM/tfg-metadatos-back
- Front: https://github.com/STRAST-UPM/tfg-metadatos-front

Cada repositorio tiene su `Dockerfile` y un `build_and_push.sh` que construye la imagen y la sube a GitHub Packages.

## Cómo desplegarlo

Requisito: Docker.

```
docker compose up -d
```

Comprobar:

- http://localhost:3000 muestra "Estado del back: conectado (ok)"
- http://localhost:8000/docs muestra la API

Para pararlo: `docker compose down`
