## Interactuar como root dentro de un contenedor

Para poder ejecutar o introducirnos en un contenedor docker como root use el parámetro:

```
--user , -u     Nombre usuario o UID (formato es: <name|uid>[:<group|gid>])
```

Ejemplo:

```
docker run exec -it -u 0 odoo:14.0 /bin/bash
```

**Nota:** Con esto lo que se hace es correr o ejecutar, en modo interactivo como superusuario (root), un  contenedor o microservicio 

```
docker exec -u 0 -it container /bin/bash
```

**Referencia:** https://docs.docker.com/engine/reference/commandline/exec/