## Instalar docker-compose

* En Linux: Ejecute estos comandos:

```
sudo curl -L "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

sudo chmod +x /usr/local/bin/docker-compose

sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

* En Windows Server: Ejecute estos comandos:

```
1- Ejecute PowerShell con permisos administrativos
2- Para darle soporte TLS1.2, ejecute esto:

Net.ServicePointManager]::SecurityProtocol = Net.SecurityProtocolType]::Tls12

Invoke-WebRequest "https://github.com/docker/compose/releases/download/v2.12.2/docker-compose-Windows-x86_64.exe" -UseBasicParsing -OutFile $Env:ProgramFiles\Docker\docker-compose.exe
```

**Referencia:** https://docs.docker.com/compose/install/