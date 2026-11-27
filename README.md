<div align="center">

<img src="LoveSpeaks/Assets.xcassets/AppIcon.appiconset/Gemini_Generated_Image_wzzgeuwzzgeuwzzg-3.png" alt="Ícono de LoveSpeaks" width="140"/>

# LoveSpeaks

**Puente sensorial entre padres sordos y sus bebés**

![iOS](https://img.shields.io/badge/iOS-26%2B-black?logo=apple)
![Swift](https://img.shields.io/badge/Swift-5.9%2B-F05138?logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-0A84FF)
![CoreML](https://img.shields.io/badge/ML-CoreML-34C759)
![Xcode](https://img.shields.io/badge/Xcode-15%2B-147EFB?logo=xcode&logoColor=white)

</div>

---

## Índice

- [Presentación](#presentación)
- [¿Qué es LoveSpeaks?](#qué-es-lovespeaks)
- [El problema](#el-problema)
- [Usuarios](#usuarios)
- [Funcionalidades](#funcionalidades)
- [Pantallas](#pantallas)
- [Arquitectura y flujo de datos](#arquitectura-y-flujo-de-datos)
- [Tecnologías](#tecnologías)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Estado del proyecto](#estado-del-proyecto)
- [Siguientes pasos](#siguientes-pasos)
- [Equipo](#equipo)

---

## Presentación

<!-- Las imágenes se exportan desde Canva (Compartir → Descargar → JPG, todas las páginas)
     y se guardan en docs/presentacion/ con los nombres de abajo. -->

<p align="center">
  <img src="docs/presentacion/diapositiva-1.jpg" alt="Portada" width="80%"/>
</p>

<details>
<summary><b>Ver todas las diapositivas</b></summary>
<br/>

| | |
|:---:|:---:|
| <img src="docs/presentacion/diapositiva-2.jpg" alt="El problema"/> | <img src="docs/presentacion/diapositiva-3.jpg" alt="Nuestra solución"/> |
| <img src="docs/presentacion/diapositiva-4.jpg" alt="Usuarios"/> | <img src="docs/presentacion/diapositiva-5.jpg" alt="Cómo funciona"/> |
| <img src="docs/presentacion/diapositiva-6.jpg" alt="Pantallas principales"/> | <img src="docs/presentacion/diapositiva-7.jpg" alt="Tecnologías"/> |
| <img src="docs/presentacion/diapositiva-8.jpg" alt="Siguientes pasos"/> | <img src="docs/presentacion/diapositiva-9.jpg" alt="Gracias"/> |

</details>

---

## ¿Qué es LoveSpeaks?

LoveSpeaks es una aplicación nativa para iOS que escucha el ambiente en tiempo real con **dos modelos de IA en paralelo**, detecta cuando el bebé está llorando y activa una **alerta háptica continua e intensa** en el iPhone, para que el padre o la madre sorda perciba la emergencia sin tener que estar mirando al bebé.

Además, monitorea el bienestar del cuidador (frecuencia cardiaca, HRV y sueño) mediante HealthKit y un modelo CoreML que clasifica su estado en 6 niveles. Si detecta tensión en el cuidador mientras el bebé está tranquilo, le sugiere una pausa de respiración guiada. También genera resúmenes del día narrados en español.

## El problema

Los monitores de luces tradicionales no atienden dos problemas que viven los padres sordos:

- **Hipervigilancia:** el agotamiento mental crónico de tener que mirar constantemente al bebé para saber si está bien.
- **Aislamiento emocional:** la pérdida de la "textura emocional" del crecimiento del hijo; no saber si llora de hambre, cansancio o malestar.

## Usuarios

- Padres y madres con discapacidad auditiva (sordera profunda o hipoacusia severa) en edad de crianza.
- Familias **CODA** (*Children of Deaf Adults*), donde el padre o la madre es sordo y el hijo es oyente.
- Cuidadores secundarios con altos niveles de estrés que buscan apoyo en la atención del bebé.

## Funcionalidades

- 🎧 **Detección de llanto 24/7**, incluso en segundo plano y durante llamadas entrantes.
- 📳 **Alerta háptica continua** (CoreHaptics) que persiste hasta que el cuidador la reconoce manualmente.
- 🔔 **Notificaciones críticas** cuando se detecta llanto con la app en segundo plano.
- ❤️ **Monitoreo de bienestar** del cuidador sin que tenga que pedirlo.
- 🫁 **Respiración guiada** cuando el cuidador está tenso y el bebé tranquilo.
- 📝 **Resúmenes inteligentes del día** narrados en lenguaje humano.
- 👁️ **Interfaz 100 % visual y accesible**, sin dependencia del audio.

## Pantallas

La app se organiza en un `TabView` nativo y arranca con una `SplashView` animada de 2.5 s.

| Vista | Qué hace |
|---|---|
| **SplashView** | Logo con dos auras radiales (Menta y Sky) que pulsan; transición *fade* a la app. |
| **HomeView** | Escucha en tiempo real. Orbe orgánico (`FluctuatingBlob`, hecho con `Canvas` + `blur`), barra tipo Dynamic Island, mensajes de estado empáticos y botón Empezar/Detener. |
| **ProfileView** | Bienestar del cuidador: anillo de bienestar animado, tarjetas glassmorphism con FC, HRV, pasos y respiración, desglose de sueño, gráficas semanales e *insight* de IA. |
| **SummaryView** | Resumen del día: total de llantos, mayor periodo de calma, hora pico, narrativa de IA y línea de tiempo de eventos. |
| **BreathingView** | Respiración guiada con 3 anillos concéntricos: Inhala (4 s) → Sostén (2 s) → Exhala (4 s), 3 ciclos, y pantalla final "¡Te has nivelado!". |
| **ConfigView** | Ajustes estilo iOS: Apple Watch, micrófono, notificaciones, modo nocturno, háptica, nombre del bebé e idioma. |
| **FullDataView** | Historial completo de eventos de sonido agrupado por días. |

<!-- Opcional: capturas de la app. Guárdalas en docs/capturas/ y descomenta.
<p align="center">
  <img src="docs/capturas/home.png" width="22%"/>
  <img src="docs/capturas/profile.png" width="22%"/>
  <img src="docs/capturas/summary.png" width="22%"/>
  <img src="docs/capturas/breathing.png" width="22%"/>
</p>
-->

## Arquitectura y flujo de datos

La app sigue **MVVM** con Combine. El estado fluye en una sola dirección:

```
Service  →  Store (singleton)  →  ViewModel  →  View
```

Tres *pipelines* corren en paralelo y se cruzan en la capa de presentación:

```mermaid
flowchart LR
    subgraph P1["1 · Detección de llanto"]
        MIC[Micrófono<br/>AVAudioEngine] --> ACS[AudioClassifierService]
        ACS --> APPLE[Sound Analysis de Apple<br/>baby_crying]
        ACS --> CUSTOM[LoveSpeaksML<br/>modelo propio]
        APPLE --> FUSION[Fusión → BabySound]
        CUSTOM --> FUSION
    end
    subgraph P2["2 · Bienestar del cuidador"]
        HK[HealthKit<br/>FC · HRV · sueño] --> SP[SaludProfile<br/>CoreML tabular]
    end
    subgraph P3["3 · Narrativa IA"]
        FM[Foundation Models]
    end
    FUSION --> CES[(CryEventStore)]
    FUSION --> HAP[HapticsManager<br/>alerta continua]
    SP --> WS[(WellnessStore)]
    CES --> FM
    WS --> FM
    FM --> UI[Insights y<br/>resumen del día]
```

**1. Detección de sonido del bebé.** `AudioClassifierService` captura el micrófono y corre dos `SNClassifySoundRequest` en paralelo: el clasificador de Apple (`baby_crying`) y el modelo propio `LoveSpeaksML` (entrenado con Create ML). Las etiquetas *discomfort*, *hungry* y *tired* se mapean a **crying**; *ambient_noise*, *babbling* y *laughter* a **quiet**. Si la confianza supera el umbral, se publica un `BabySound`, se guarda en `CryEventStore` y `HomeViewModel` dispara la alerta háptica.

**2. Bienestar del cuidador.** `HealthManager` lee HealthKit (con `HKObserverQuery` y *background delivery* sobre HRV y FC), arma un `HealthSnapshot` y lo pasa al modelo `SaludProfile`, que devuelve uno de 6 niveles: `recovered`, `normal`, `fatigued`, `stressed`, `hypervigilance`, `critical`.

**3. Narrativa con Foundation Models.** Se cruza el nivel de bienestar con el estado del bebé para generar un *insight* empático (título, explicación y acción sugerida) y el resumen narrativo del día. Si Foundation Models no está disponible, se usan *insights* precargados con los datos reales.

Los eventos de sonido se guardan en disco como JSON (`Documents/sound_events.json`).

## Tecnologías

| Categoría | Herramientas |
|---|---|
| Lenguaje | Swift 5.9+ |
| Interfaz | SwiftUI (Glassmorphism, `Canvas`, `TimelineView`), UIKit, Charts |
| Reactividad | Combine (`@Published`) |
| Audio | AVFoundation (`AVAudioEngine`), Sound Analysis |
| Machine Learning | CoreML, Create ML, Foundation Models |
| Salud | HealthKit |
| Háptica | CoreHaptics (`CHHapticAdvancedPatternPlayer`) con *fallback* a `UIImpactFeedbackGenerator` |
| Notificaciones | UserNotifications |
| Diseño | Figma |
| Desarrollo | Xcode 15+, Git / GitHub |

**Paleta de colores**

| Menta | Sky | Salmón | Crema | Slate |
|:---:|:---:|:---:|:---:|:---:|
| ![#B8F2E6](https://placehold.co/60x30/B8F2E6/B8F2E6.png) | ![#AED9E0](https://placehold.co/60x30/AED9E0/AED9E0.png) | ![#FFA69E](https://placehold.co/60x30/FFA69E/FFA69E.png) | ![#FAF3DD](https://placehold.co/60x30/FAF3DD/FAF3DD.png) | ![#5E6472](https://placehold.co/60x30/5E6472/5E6472.png) |
| `#B8F2E6` | `#AED9E0` | `#FFA69E` | `#FAF3DD` | `#5E6472` |

## Estructura del proyecto

```
LoveSpeaks/
├── LoveSpeaksApp.swift          # Punto de entrada
├── Appcolors.swift              # Paleta de colores (ls*)
├── LoveSpeaksML.mlmodel         # Modelo de clasificación de sonidos
├── Models/
│   └── BabySound.swift          # SoundCategory, BabySound, SoundEvent
├── Services/
│   └── AudioClassifierService.swift
├── ViewModels/
│   ├── HomeViewModel.swift
│   ├── ProfileViewModel.swift
│   ├── SummaryViewModel.swift
│   ├── BreathingViewModel.swift
│   └── FullDataViewModel.swift
├── Views/
│   ├── ContentView.swift        # TabView principal
│   ├── SplashView.swift
│   ├── HomeView.swift
│   ├── ProfileView.swift
│   ├── SummaryView.swift
│   ├── BreathingView.swift
│   ├── ConfigView.swift
│   └── FullDataView.swift
└── Assets.xcassets
LoveSpeaksTests/
LoveSpeaksUITests/
```

## Instalación y ejecución

**Requisitos**

- Mac con Xcode (el proyecto tiene como *deployment target* iOS 26.4).
- iPhone físico recomendado: el micrófono, la háptica y HealthKit no funcionan completos en el simulador.

**Pasos**

```bash
git clone https://github.com/luluugr/LoveSpeaks.git
cd LoveSpeaks
open LoveSpeaks.xcodeproj
```

1. En Xcode, selecciona el target **LoveSpeaks** → *Signing & Capabilities* y elige tu equipo de desarrollo.
2. Conecta tu iPhone y selecciónalo como destino.
3. Presiona **Run** (⌘R).
4. Acepta los permisos de **micrófono**, **notificaciones** y **Salud** cuando la app los pida.

## Estado del proyecto

Avance aproximado: **~92 %**

**Retos encontrados**

- El dataset inicial tenía ruido no relevante, así que el modelo se simplificó a clasificación binaria (*crying* / *quiet*) para asegurar precisión confiable.
- Foundation Models requiere iOS 26+; mientras tanto se usa un *fallback* de *insights* precargados.
- La háptica en Apple Watch está pendiente; por ahora las vibraciones son en el iPhone.

## Siguientes pasos

- [ ] Clasificación multiclase del audio (risa, balbuceo, malestar específico) con un dataset más limpio y amplio.
- [ ] App complementaria para watchOS con háptica nativa en el Apple Watch.
- [ ] Detección de sonidos de peligro: vidrios rotos, alarmas de humo, llanto prolongado.
- [ ] Análisis de la duración de cada llanto para diferenciar la urgencia.
- [ ] Optimizar el `FluctuatingBlob` en dispositivos antiguos (iPhone 12 o anterior).
- [ ] Pruebas de usabilidad con padres sordos y la comunidad CODA.

## Equipo

| Nombre | Rol | Contacto |
|---|---|---|
| **Lourdes María García Garfias** | UI Design, Diseño, Accesibilidad | lourdes.garciags@udlap.mx |
| **Emiliano Ruíz Plancarte** | Desarrollo iOS / SwiftUI / Arquitectura | emiliano.ruizpe@udlap.mx |
| **Melanie Sayuri Solis Fuentes** | ML / Modelos CoreML | melanie.solisfs@udlap.mx |

<div align="center">
<br/>

Hecho con 💛 en la UDLAP · Abril 2026

</div>
