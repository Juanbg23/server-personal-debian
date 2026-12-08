## Server personal

Proyecto personal de server en debian, en donde se tiene un server de minecraft automatizado con ansible y monitoreado con grafana.

## Organización

- `ansible/`: inventario, playbooks, variables y roles.
- `services/`: configuraciones de los servicios.
- `docs/`: documentación técnica y bitácora.
- `/srv/jb_server/`: datos persistentes de las aplicaciones.
- `/etc/jb_server/`: credenciales y configuraciones sensibles.

Los mundos, archivos binarios, credenciales, registros y respaldos no se almacenarán en Git.

## Observabilidad

Se implementará Prometheus y Grafana para supervisar:

- Consumo de CPU, memoria y almacenamiento.
- Tráfico de red.
- Recursos utilizados por los contenedores.
- Disponibilidad de Minecraft.
- Cantidad de jugadores conectados.
- Rendimiento del servidor, según las métricas disponibles.
- Estado de los respaldos.

## Desarrollo futuro

- Reconciliación controlada de configuraciones mediante prácticas GitOps.
- Incorporación de Caddy como reverse proxy.
- Incorporación de Tailscale para acceso remoto privado.
- Migración hacia otro equipo físico.

No se contempla utilizar Kubernetes ni Terraform.

