# Registro de Decisiones de Arquitectura (ADR) — TOTALHIIT App

## D1 (2026-10-28) — Proyecto independiente con base de código única
- **Decisión:** TotalhiitApp es un proyecto completamente separado del sitio web MiPrimeraApp. Un solo código React genera el APK Android y la PWA Web/iOS.
- **Motivo:** Evitar duplicación de código y desacoplar la aplicación privada del portal público de ventas.

## D2 (2026-10-28) — Versiones de stack auditadas
- **Decisión:** React 19 + Vite 8 + Tailwind v4 + Dexie 4.
- **Motivo:** Máximo rendimiento local y alineación con estándares web modernos.

## D3 (2026-10-28) — Almacenamiento Local-First con Dexie (IndexedDB)
- **Decisión:** El MVP opera 100% offline sin backend obligatorio. Todos los datos persisten en IndexedDB del navegador o WebView.
- **Motivo:** Privacidad máxima, costo de servidor $0 y disponibilidad inmediata para la usuaria.

## D4 (2026-10-28) — Cifrado Zero-Knowledge para Datos Íntimos
- **Decisión:** Los registros del ciclo menstrual se cifran mediante PBKDF2 (100k iteraciones) y AES-GCM-256 antes de guardarse en Dexie.
- **Motivo:** Protección absoluta de la intimidad médica y biológica de la mujer.

## D5 (2026-10-28) — Generación de PDF en el Cliente con pdf-lib
- **Decisión:** Las recetas y planes semanales se exportan a PDF directamente en el cliente mediante `pdf-lib` en un chunk lazy.
- **Motivo:** Funciona sin internet y no requiere procesadores de PDF en la nube.

## D6 (2026-11-25) — Descarte Definitivo de Google Play Console (AAB) en favor de APK Directo + PWA
- **Decisión:** Se cancela la generación y firma de bundles `.aab` para Google Play Console. La aplicación se distribuye únicamente como:
  1. **APK Android directo** para descarga e instalación libre.
  2. **PWA instalable** vía navegador.
- **Motivo:** Eliminación de dependencias burocráticas y comisiones de Google Play Store, simplificación del pipeline de entrega y mayor agilidad.
- **Impacto:** Los certificados y archivos de firmas para Play Console (`totalhiit-upload.pem`, keystores de subida) se excluyen de Git y no son requeridos para la operación del proyecto.
