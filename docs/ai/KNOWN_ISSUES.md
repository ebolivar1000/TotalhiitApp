# Problemas Conocidos y Advertencias Técnicas — TOTALHIIT App

## 1. Vulnerabilidades Bajas en Dependencias de Build
- `npm audit` reporta 4 vulnerabilidades de severidad LOW en la cadena de empaquetado de Service Worker:
  `deepmerge` -> `@rollup/plugin-node-resolve` -> `workbox-build` -> `vite-plugin-pwa`.
- **Diagnóstico:** Son dependencias exclusivas de compilación (build-time). **No afectan el runtime** ni la seguridad de la usuaria final en producción. No actualizar a ciegas para evitar roturas de compatibilidad con Vite 8.

## 2. Compatibilidad de TypeScript 7
- Se utiliza TypeScript 7.0.2 con fallback testeado a 5.9. Si una librería externa reporta conflictos de tipado estricto, mantener el tipado defensivo documentado en `TECH_STACK.md`.

## 3. Manejo de Secretos de Firma
- Los archivos `key.properties`, `local.properties` y keystores están blindados en `.gitignore`. Jamás deben subirse a Git.
