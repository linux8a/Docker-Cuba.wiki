## Docker Secret

Esta nueva funcionalidad surge para proteger de miradas indiscretas los datos de credenciales de usuarios, o de otro tipo, para las aplicaciones, montando únicamente en ejecución el contenido del objeto y así poder usarlo. Ahora bien, no podemos recuperar su contenido salvo que sea usado en un contenedor.

Uso:

```
docker secret COMMAND
```

Crear un secreto a partir de un archivo o por entrada estándar (STDIN) como contenido:

```
   docker secret create  
```

Mostrar información sobre uno o más secretos:

```
       docker secret inspect
```

Listar secretos:

```
       docker secret ls  
```

Eliminar uno o más secretos:

```
       docker secret rm       
```

 **Nota:** *Le invitamos a leer las referencias, donde podrá encontrar ejemplos de uso en archivos docker-compose.yml.*

**Referencia:**
https://docs.docker.com/engine/reference/commandline/secret_create/
https://www.rockyourcode.com/using-docker-secrets-with-docker-compose/