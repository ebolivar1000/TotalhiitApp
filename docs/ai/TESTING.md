# Estrategia de Pruebas y Verificación — TOTALHIIT App

## Framework de Testing
- **Runner:** Vitest 5.0
- **Entorno:** `happy-dom` / `node` para pruebas unitarias de algoritmos, esquemas y repositorios.

## Ejecución de Pruebas
```bash
# Ejecutar todas las suites de prueba en modo single-run
npm test

# Ejecutar con watcher para desarrollo activo
npm run test:watch
```

## Cobertura Crítica Requerida
Cualquier cambio en los siguientes módulos debe pasar obligatoriamente sus pruebas antes de commitear:
1. `src/lib/salud/__tests__/`: Fórmulas metabólicas (BMR, TDEE, macros, IMC).
2. `src/lib/nutricion/__tests__/`: Exclusión inviolable de alérgenos en recetas.
3. `src/lib/datos/__tests__/`: Migraciones Dexie y operaciones CRUD offline.
4. `src/lib/seguridad/__tests__/`: Cifrado y descifrado PBKDF2 + AES-GCM del ciclo íntimo.
