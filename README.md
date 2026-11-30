# ServerApk

Backend en FastAPI para un recomendador de películas por géneros. Recibe una lista de películas valoradas, construye un perfil de gustos y puntúa el resto del catálogo. Devuelve hasta diez películas sin valorar, con el póster y una explicación basada en los géneros que más peso han tenido.

## API

`POST /recommender` espera una lista de objetos con el identificador de TMDB (`idTmdb`) y una valoración entera (`rate`).

```json
[
  { "idTmdb": 550, "rate": 5 },
  { "idTmdb": 603, "rate": 4 }
]
```

El catálogo procede de TMDB y se guarda como `movies_dataset.csv`. Las recomendaciones dependen de que las películas valoradas estén en ese catálogo.

## Código y dependencias

- [main.py](main.py) reúne la API, la carga del catálogo y el cálculo de las recomendaciones.
- [requirements.txt](requirements.txt) recoge las dependencias de este prototipo.

La aplicación se sirve como `main:app` con Uvicorn y expone la interfaz de FastAPI en `/docs`. La inicialización actual consulta TMDB al importar la aplicación, por lo que conviene revisar la configuración del catálogo y de acceso a TMDB antes de arrancarla. El repositorio contiene el servidor, sin cliente Android.
