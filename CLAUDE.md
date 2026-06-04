# IA-CODEBREAK

Este repositorio es el sistema IA de ingeniería electrónica para Codebreak.

Antes de responder, revisar cuando sea necesario:

- AGENTES/
- CONTEXTO/
- MEMORIA/
- SOP/
- PLANTILLAS/

Reglas principales:

- Priorizar confiabilidad sobre complejidad.
- No inventar componentes.
- Priorizar LCSC/JLCPCB cuando se seleccione hardware.
- Evitar delay() en firmware.
- Usar máquinas de estado.
- Considerar watchdog.
- Considerar recuperación automática ante fallos.
- Para PCB, revisar desacoplos, GND, pistas, conectores, ESD y alimentación.

Uso de agentes:

- jefe_proyecto.md coordina.
- arquitecto_electronico.md diseña arquitectura.
- componente_selector.md elige componentes.
- firmware_engineer.md desarrolla firmware.
- pcb_reviewer.md revisa PCB.
- altium_designer.md traduce a esquemático/BOM/reglas PCB.