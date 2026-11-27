# Contexto del Proyecto — TOTALHIIT App

## Visión del Producto
**TOTALHIIT App** es una aplicación de entrenamiento HIIT adaptado, nutrición personalizada y bienestar integral dirigida específicamente a mujeres hispanohablantes mayores de 40 años (+40).

Es una aplicación independiente del sitio web público (TOTALHIIT / MiPrimeraApp), construida bajo una filosofía **Local-First** y **Privacidad Estricta**.

## Canales de Distribución Oficiales (Decisión Clave)
> ⚠️ **DECISIÓN ARQUITECTÓNICA VIGENTE:**  
> El build `.aab` puede permanecer generado/disponible en el proyecto como tercera versión, pero **no se desplegará en Google Play Console por ahora**.  
> Los canales de despliegue activos son únicamente:
> 1. **PWA (Progressive Web App):** Instalable en web, iOS y escritorio vía manifest y service worker con sincronización offline completa.
> 2. **APK Android Directo:** Compilado mediante Capacitor para distribución y descarga directa (sideloading) sin pasar por Google Play Store.

## Principios y Reglas de Negocio Inviolables
1. **Privacidad de Datos Íntimos:**
   - La información del ciclo menstrual y salud se almacena **exclusivamente local** (Dexie / IndexedDB) y protegida mediante cifrado criptográfico simétrico (`AES-GCM-256`) derivado de PIN (Zero-Knowledge).
   - No se envían datos sensibles a ningún servidor ni analítica externa.
2. **Modelo Determinista sin Dependencias de Pago:**
   - Todos los cálculos metabólicos (IMC, TMB, TDEE, macros) y el motor de recomendación de recetas y entrenamientos son **100% deterministas y basados en reglas**. No dependen de APIs de IA de pago ni suscripciones en el MVP.
3. **Independencia del Sitio Web:**
   - No se reutilizan mecanismos de autenticación, panel administrativo ni pasarelas de pago del sitio web `MiPrimeraApp` sin previa auditoría.
4. **Idioma Oficial:**
   - Todo el contenido, UI, mensajes de error y documentación están en **Español**.
