# Instrucciones Específicas para Google Antigravity — TOTALHIIT App

Este archivo complementa a `AGENTS.md` con las capacidades y herramientas nativas del entorno **Google Antigravity**.

---

## 1. Subagentes y Auto-Vigilante (`schedule`)
- Si delegas tareas prolongadas (como ejecuciones masivas de pruebas o procesamiento de assets), programa siempre un temporizador con `schedule` (`IsDaemon: true`, 900s).
- Esto evita que el agente quede en pausa infinita ante desconexiones.

## 2. Compatibilidad con el Watchdog Externo
- La máquina cuenta con `D:\ProyectosIA\scripts\antigravity_watchdog.ps1`.
- Si recibes un mensaje que comienza con `[WATCHDOG AUTO-TRIGGER]`:
  - Inspecciona `docs/ai/HANDOFF.md` y el estado del disco.
  - Reanuda la tarea pendiente sin esperar intervención del usuario.

## 3. Comprobación de Tests
- Utiliza la herramienta `run_command` con PowerShell para ejecutar `npm test` antes de reportar una tarea como completada.
