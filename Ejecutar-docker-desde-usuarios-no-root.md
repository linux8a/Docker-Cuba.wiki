## Ejecutar docker desde usuarios no root

Asignar permisos a una cuenta no root para usar Docker.

```
sudo usermod -aG docker elusuarioquedeseasusarcondocker
```

**Advertencia:**  Agregar un usuario al grupo "docker" le otorga la capacidad de ejecutar contenedores que se pueden usar para obtener privilegios de root en el host de Docker. Para conocer más del tema Docker Daemon Attack Surface (https://docs.docker.com/engine/security/#docker-daemon-attack-surface)

Referencia: https://docs.docker.com/engine/install/ubuntu/#install-using-the-convenience-script