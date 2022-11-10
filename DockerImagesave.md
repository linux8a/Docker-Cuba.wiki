## DockerImagesave

¿Cómo usar el cliente?

Descárgalo para tu distribución desde <a href="https://github.com/jadolg/DockerImageSave/releases" title="Title">Github de Jadolg</a>  o desde <a href="https://snapcraft.io/docker-image-save" title="Title">Snap</a>.

```snap install docker-image-save```

### Ayuda del cliente

El cliente viene con su ayuda incluida. 

```./DockerImageSave-linux-amd64 -h```

* Uso de .*/DockerImageSave*-linux-amd64:
  
-i cadena
        Imagen a descargar

  -no-animations
        Oculta las animaciones

  -no-download
        Hacer todo el trabajo menos la descarga de la imagen

  -s cadena
        URL del servidor de descarga de imágenes Docker (por defecto "_https://dockerimagesave.copincha.org/__")_

  -search  cadena
        Realiza una búsqueda

Cargar la imagen en su Docker local

- Descomprimir el archivo descargado 
  ```unzip alpine\:latest.tar.zip```

- Cárgalo en Docker
 ```docker load -i alpine\:latest.tar```

Ahora deberías poder verla en la lista de imágenes con 
```docker images | grep alpine```

**Nota:** *Lo invitamos a que lea toda la documentación desde la pagina del creador @jadolg*

Referencia:  https://github.com/jadolg/DockerImageSave/
https://binary-coffee.dev/post/descargando-imagenes-de-docker-al-estilo-cubano#