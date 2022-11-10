## Usar proxy en la variables de entorno

Poner las siguientes líneas al final de este archivo

Con el editor de su preferencia edite el `/etc/bash.bashrc`

```
export http_proxy=http://username:password@ip:port/
export https_proxy=http://username:password@ip:port/
export ftp_proxy=http://username:password@ip:port/
```
o

```
export http_proxy=http://ip:port/
export https_proxy=http://ip:port/
export ftp_proxy=http://ip:port/
```

Editar el archivo `/etc/environment`

Poner las siguientes lineas al final de este archivo

```
http_proxy=http://username:password@ip:port/
https_proxy=http://username:password@ip:port/
ftp_proxy=http://username:password@ip:port/
```