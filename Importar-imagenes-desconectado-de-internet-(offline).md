## Importar imagenes desconectado de internet (offline)

Abra el terminal desde la ubicación donde este las imagenes descargadas y ejecute este comando:

Importar una sola imagen:

```
docker load < laimagenaimportar.tar.gz
```

Importar un lote de imagenes:

```
docker load <./*.tar.gz
```

Referencia: https://docs.docker.com/engine/reference/commandline/load/