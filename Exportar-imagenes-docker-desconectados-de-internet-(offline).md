## Exportar imagenes docker desconectados de internet (offline)

Exportar una sola imagen:


```
docker save busybox > busybox.tar.gz
```

Exportar un lote de imagenes en archivos diferentes:

Te recomiendo este script para hacerlo: <a href="https://raw.githubusercontent.com/linux8a/Docker-Cuba/master/tools/SaveAllimagesDocker_in_Separate_archives.sh" title="Title">Saveallimages</a>.

Este es el codigo

```sh
#!/bin/bash
# Script create for linux8a@gmail.com
mkdir -p images
for var in $(docker images --format '{{.Repository}}:{{.Tag}}');do
docker save $var > ./images/$var.tar.gz
done

```


Referencia: https://docs.docker.com/engine/reference/commandline/save/