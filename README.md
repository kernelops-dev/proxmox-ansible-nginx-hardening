# Aprovisionamiento Automatizado de Nginx y Hardening UFW en Proxmox LXC con Ansible

Proyecto práctico publicado en **[KernelOps.dev](https://kernelops.dev/)** para configurar y asegurar de forma automatizada tres servidores web sobre contenedores **Proxmox LXC** usando **Ansible**.

## Qué cubre este repositorio

- Inventario multi-host (`inventory.ini`) y playbook idempotente (`play.yml`).
- Despliegue automatizado de **Nginx** con plantilla Jinja2 (`index.html.j2`).
- Hardening inicial de red mediante reglas de firewall **UFW**.

## Artículo completo paso a paso

Lee la guía detallada en [kernelops.dev/post/laboratorio3](https://kernelops.dev/post/laboratorio3/).
