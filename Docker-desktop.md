# Docker desktop

## Instalacion de WSL y Docker Desktop

1. - Habilitar la característica WSL 2 en win:

Abre PowerShell como administrador y ejecuta:

        ```
        dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart 
        ```

2. - Instalar Docker Desktop (Va a pedir reiniciar, lo hacemos, y si auto inicia posiblemente de un error, lo cerramos)

3. - Instalar wsl_update_x64 

 En este enlace se puede encontrar https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi 

 (https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

  4. - Definir predeterminada WSK

Abra PowerShell y ejecute este comando para establecer WSL 2 como versión predeterminada:

```     
   wsl --set-default-version 2
```

5. - (Opcional)  Ir a ```C:\Users\USUARIOWIN2\.docker``` y editar el  `daemon.json`, poner esto: 

En la config que me pasaron viene con 8 pero por experiencia y para redes lentas yo el valor de los concurrent downloads lo pongo en 4.

```
{
        "max-concurrent-downloads": 8,
        "registry-mirrors": [
                "https://docker.uclv.cu"
        ]
}
```

Referencia: https://docs.microsoft.com/es-es/windows/wsl/install-win10#step-4---download-the-linux-kernel-update-package