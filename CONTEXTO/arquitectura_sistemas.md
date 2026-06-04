# ARQUITECTURA DE SISTEMAS

Estructura preferida:

Dispositivo
↓
MQTT
↓
Broker
↓
Home Assistant
↓
Dashboard

Siempre que sea posible:

- MQTT como capa principal.
- Home Assistant para monitoreo.
- Node-RED para lógica.
- PostgreSQL para almacenamiento.