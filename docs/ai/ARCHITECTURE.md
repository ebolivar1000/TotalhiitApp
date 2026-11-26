# Arquitectura del Sistema — TOTALHIIT App

## Visión General
TOTALHIIT App utiliza una arquitectura **SPA (Single Page Application) Local-First**:

```mermaid
flowchart TD
    UI["Frontend React 19 + Tailwind v4<br>(Componentes UI + Rutas)"] --> State["React Context / Hooks"]
    State --> Logic["Capa de Dominio y Lógica<br>(Salud, Nutrición, Entrenamientos, PDF)"]
    Logic --> Storage["Capa de Persistencia Local<br>(Dexie.js / IndexedDB)"]
    Logic --> Crypto["Capa Criptográfica<br>(Zero-Knowledge PIN + AES-GCM)"]
    
    UI --> DistPWA["Distribución 1: PWA<br>(vite-plugin-pwa / Service Worker)"]
    UI --> DistAPK["Distribución 2: APK Android<br>(Capacitor 8 / WebView Nativa)"]
```

## Estructura de Módulos (`src/`)
- `src/componentes/`: UI modular reutilizable (navegación, modales, tarjetas, formularios).
- `src/paginas/`: Vistas completas por módulo funcional:
  - `/onboarding`: Flujo de inducción de 5 pasos.
  - `/perfil` y `/perfil/editar`: Perfil biológico y preferencias.
  - `/salud`: Métricas metabólicas e IMC interactivo.
  - `/entrenamientos`: Catálogo, filtros por equipamiento y reproductor.
  - `/recetas`: Catálogo con alérgenos y escalado de porciones.
  - `/recetas/pdf`: Generación cliente de recetas en PDF.
  - `/progreso`: Gráficos de evolución y registro diario.
  - `/ciclo`: Gestión del ciclo menstrual con puerta de consentimiento y cifrado.
  - `/plan`: Planificador semanal determinista.
- `src/lib/`:
  - `datos/`: Repositorios Dexie (IndexedDB) con esquemas versionados v1 a v6.
  - `salud/`: Fórmulas comprobables (BMR, Harris-Benedict, TDEE, macros).
  - `nutricion/`: Motor determinista de recomendación por reglas de alérgenos y metas.
  - `entrenamiento/`: Catálogo de sesiones HIIT adaptadas.
  - `pdf/`: Generador PDF cliente con `pdf-lib` (chunk lazy) y marca de agua.
  - `seguridad/`: PBKDF2 (100k iteraciones) + AES-GCM-256 para datos íntimos.
  - `premium/`: Entitlements y reglas de gratuidad inviolables.
