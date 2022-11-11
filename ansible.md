## Ansible

## ¿Qué es el Ansible?

Ansible es una plataforma de software libre para configurar y administrar ordenadores. Combina instalación multi-nodo, ejecuciones de tareas ad hoc y administración de configuraciones. Adicionalmente, Ansible es categorizado como una herramienta de orquestación.

### Instalación desde los paquetes de su distro Gnu\Linux

```
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

## Instalación desde Pip

Instalar en el ámbito del usuario solamente

```python -m pip install --user ansible```

**Nota:** Si desea puede agregar el plugin paramiko ```python -m pip install --user paramiko```

 #### Instalar globalmente ansible

```
sudo python get-pip.py
sudo python -m pip install ansible
```

**Nota:** Como la documentacion oficial de Ansible esta bloqueada para cuba puedes usar el mirror https://devdocs.io/ansible/ para no tener que usar VPN. 

Referencia: https://docs.ansible.com/ansible/latest/index.html

https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html
