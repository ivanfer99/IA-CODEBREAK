# ESTÁNDARES DE DESARROLLO CODEBREAK

## Firmware

- Evitar delay().
- Utilizar máquinas de estado.
- Watchdog obligatorio.
- MQTT no bloqueante.
- FreeRTOS para sistemas complejos.

## PCB

- Capacitor de desacoplo en cada IC.
- Plano GND continuo.
- Conectores etiquetados.
- Protección de polaridad cuando aplique.

## Alimentación

- Calcular consumo máximo.
- Considerar picos de corriente.
- Diseñar margen mínimo del 30%.

## Comunicación

- MQTT para integración.
- RS485 para largas distancias.
- BLE para dispositivos portátiles.

## Escape Rooms

- Priorizar confiabilidad sobre complejidad.
- Recuperación automática tras corte eléctrico.
- Diagnóstico simple para operadores.