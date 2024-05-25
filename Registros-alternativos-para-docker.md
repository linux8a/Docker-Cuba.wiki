## Registros alternativos para docker:

**Nota:** *No tiene porque agregar a su daemon.json el registro que desee usar. Solo debe ejecutar* `docker pull registro/la_imagen_a_descargar`

* Ejemplo:

```
docker pull docker.uclv.cu/alpine
```



Registros alternativos para docker:

Editar ```/etc/docker/daemon.json```


```
{
    "registry-mirrors": [
    "https://docker.uclv.cu",
    "https://registry.docker.ir",
    "https://rw21enj1.mirror.aliyuncs.com",
    "https://dockerhub.azk8s.cn",
    "https://reg-mirror.qiniu.com",
    "https://hub-mirror.c.163.com",
    "https://docker.mirrors.ustc.edu.cn",
    "https://1nj0zren.mirror.aliyuncs.com",
    "https://quay.io",
    "https://docker.mirrors.ustc.edu.cn",
    "http://f1361db2.m.daocloud.io",
    "https://registry.docker-cn.com"
    ]
}
```

Si deseas usar el registry hosteado en la Universidad de las villas (uclv) podría quedar asi.

```
{
        "registry-mirrors": [
                "https://docker.uclv.cu"
        ]
}
```

Si deseas optimizar las descargas en paralelo podrías agregar esta linea en el ```daemon.json``` y ajustarlo a tu conexión.

```
        "max-concurrent-downloads": 1,
```

 En windows:

Ir a C:\Users\USUARIOWIN2\.docker y editar el daemon.json, poner esto: 

```
{
        "max-concurrent-downloads": 8,
        "registry-mirrors": [
                "https://docker.uclv.cu"
        ]
}
```

Nota: 
 * En linux: Editar el fichero `/etc/docker/daemon.json` , luego reiniciar el servicio de docker. 
`service docker restart` o `systemctl daemon-reload && systemctl restart docker`