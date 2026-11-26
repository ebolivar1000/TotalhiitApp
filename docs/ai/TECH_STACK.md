# Stack Tecnológico — TOTALHIIT App

## Core & Frameworks
- **Runtime / Bundler:** Vite 8.3
- **Librería de UI:** React 19.3
- **Lenguaje:** TypeScript 7.0 (con compatibilidad garantizada en 5.9+)
- **Estilos:** Tailwind CSS 4.3 (vía `@tailwindcss/vite`, sin `tailwind.config.js` manual)
- **Rutas:** `react-router` 8.5
- **Formularios & Validación:** `react-hook-form` 7.91 + `@hookform/resolvers` + `zod` 4.6

## Persistencia & Almacenamiento Local
- **Base de Datos Local:** Dexie.js 4.4 (IndexedDB envolvente)
- **Migraciones:** Esquema versionado de v1 a v6 con índices optimizados.

## Generación de Documentos
- **PDF Engine:** `pdf-lib` 1.17 (ejecución cliente pura, compatible con WebView móvil).

## Testing & Calidad
- **Test Runner:** Vitest 5.0
- **Suites Activas:** 147 pruebas unitarias pasando (fórmulas de salud, motor de recetas, esquemas Dexie, criptografía).

## Distribución
- **PWA:** `vite-plugin-pwa` 2.0 (Service Worker + Cache + AutoUpdate).
- **Móvil Android:** Capacitor 8.5.3 (Compilación local APK).
- **Google Play AAB:** DESCARTADO (No aplica).

## Comandos Oficiales
```bash
# Desarrollo frontend (puerto 5174 protegido)
npm run dev

# Compilación TypeScript + Bundle producción
npm run build

# Ejecución de pruebas unitarias
npm test

# Previsualización local del bundle PWA
npm run preview
```
