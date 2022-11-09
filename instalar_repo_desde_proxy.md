## Instalar paquetes en tu pc o server desde proxy

Poner las siguientes líneas al final del archivo:

```/etc/apt/apt.conf```

```
Acquire::http::Proxy “http://username:password@ip:port”;
Acquire::https::Proxy “http://username:password@ip:port”;
Acquire::ftp::Proxy “http://username:password@ip:port”;
```

**Nota:** *Si no existen usuario y contraseña para validar, solo se pone lo que
continua después de @, en formato ip:puerto*