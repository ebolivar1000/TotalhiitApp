# Reglas Generales de Asistentes IA (Antigravity & Cursor) — TOTALHIIT App

Este archivo gobierna el comportamiento de **TODOS los agentes de Inteligencia Artificial** (Google Antigravity, Cursor Composer, etc.) que trabajen en este repositorio.

---

## 🚨 PROTOCOLO OBLIGATORIO DE INICIO DE SESIÓN
Antes de proponer o modificar cualquier archivo, el agente DEBE:
1. **Comprobar el estado de Git:** Ejecutar `git status` para verificar que no haya trabajo pendiente o colisiones no resueltas.
2. **Leer el testigo de continuidad:** Leer obligatoriamente `docs/ai/HANDOFF.md`.
3. **Consultar la memoria técnica compartida:**
   - `docs/ai/PROJECT_CONTEXT.md`: Reglas de negocio y objetivos.
   - `docs/ai/DEVELOPMENT_STATUS.md` y `docs/ai/TODO.md`: Estado actual y tareas vivas.
   - `docs/ai/ARCHITECTURE.md`: Estructura antes de tocar componentes críticos.
   - `docs/ai/DECISIONS.md`: Decisiones técnicas irreversibles (ADR).
4. **NO asumir vigencia de chats previos:** La única fuente de la verdad son los archivos en disco.

---

## 🔒 REGLAS INVIOLABLES DE ARQUITECTURA Y CÓDIGO
1. **Distribución Oficial (APK + PWA):**
   - Prohibido configurar pipelines o artefactos `.aab` para Google Play Console. La app solo se distribuye como PWA y APK directo.
2. **Local-First y Privacidad Criptográfica:**
   - Los datos íntimos del ciclo menstrual SIEMPRE deben guardarse cifrados con AES-GCM vía `src/lib/seguridad/pin-crypto.ts`.
   - Jamás enviar datos sensibles o médicos a servidores externos.
3. **Cero Dependencias de Pago:**
   - El MVP funciona 100% sin APIs de pago ni llamadas a modelos de IA en la nube.
4. **Pruebas Unitarias Obligatorias:**
   - Todo cambio de lógica en salud, nutrición o datos debe validarse ejecutando `npm test` (deben pasar los 147 tests).

---

## 🏁 PROTOCOLO OBLIGATORIO DE CIERRE DE SESIÓN
Al finalizar cualquier tarea relevante, el agente DEBE:
1. Registrar cambios en `docs/ai/CHANGELOG_AI.md`.
2. Actualizar el estado de tareas en `docs/ai/TODO.md`.
3. Actualizar `docs/ai/HANDOFF.md` indicando el entorno que operó, archivos modificados, tests ejecutados y el siguiente paso sugerido.
