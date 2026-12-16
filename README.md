# Twitch Clip Finder · caso de estudio

> *From a Twitch VOD to ready-to-publish vertical clips: local signal analysis + Claude (vision, propose → self-critique) + ffmpeg/Remotion rendering with an automatic QA loop.*

Herramienta de línea de comandos que toma un directo de Twitch y entrega, por cada momento que vale la pena, un clip vertical **listo para subir**: cámara arriba, juego abajo, gancho en pantalla, subtítulos por palabra, burbujas con mensajes reales del chat, portada, variante B del gancho, descripción y hashtags.

> 🔒 El código es privado. Este repositorio documenta el problema, la arquitectura y las decisiones técnicas. Puedo mostrar el código en una entrevista.

![Arquitectura](img/arquitectura.svg)

## En números

| | |
|---|---|
| Código | ~63.000 líneas de Python |
| Pruebas | 2.000+ pruebas con pytest, lint con ruff |
| Historia | 430+ commits |
| Stack | Python 3.11 · uv · Typer · Pydantic · faster-whisper / whisper.cpp (GPU) · PANNs · Tesseract · ffmpeg · Remotion (React) · Claude |

## Cómo decide qué es un buen clip

```mermaid
flowchart LR
  A[VOD + chat] --> B[Transcripción<br/>whisper GPU → CPU]
  A --> C[Señales locales<br/>chat, audio, escenas,<br/>webcam, OCR del HUD]
  B --> D[Ventanas candidatas]
  C --> D
  D --> E[Visión: frames en el pico<br/>de los mejores candidatos]
  E --> F[Claude propone]
  F --> G[Claude se autocritica<br/>con rúbrica más dura]
  G --> H[Plan de corte por clip]
  H --> I[Render ffmpeg + Remotion]
  I --> J{Lint de retención<br/>+ QA con visión}
  J -- falla --> H
  J -- pasa --> K[Clip + portada + publish.json]
```

1. **Señales baratas primero.** Picos de volumen, risas y gritos (PANNs), ráfagas y pedidos de clip en el chat, cambios de escena, movimiento de la webcam y texto del HUD. Todo local y sin gastar tokens; solo el 20 % mejor pasa al modelo.
2. **Dos pasadas con el LLM.** La primera propone y la segunda revisa esa misma propuesta con un criterio más duro: puede descartar, fusionar o reescribir. Lo agregué porque una sola pasada justificaba con buena prosa clips que al verlos no aportaban nada. Cada descarte queda registrado con su motivo.
3. **Criterio medido con datos reales.** Los patrones narrativos y las dos puntuaciones (alcance y conversión a seguidor) salen de analizar la retención real de los videos publicados. En este canal, retención y conversión resultaron independientes (correlación −0,04), por eso se puntúan por separado.
4. **QA automático del render.** Un lint mide el video final (primer segundo con contenido, duración, silencios, cierre) y un revisor con visión mira fotogramas reales. Si algo falla, se corrige el plan y se vuelve a renderizar una vez.
5. **El ciclo se cierra.** Después de publicar, el sistema trae las métricas reales (YouTube, Instagram, Facebook), compara predicción contra resultado por clip y por patrón, y esos aprendizajes entran al siguiente análisis.

## Decisiones técnicas que destaco

- **Costo bajo control:** las instrucciones fijas van como *system prompt* para aprovechar el caché de prompts entre la propuesta y la autocrítica, los pases baratos usan un modelo pequeño y un modo `--minimo` apaga todo lo que gasta tokens.
- **Degradación elegante:** la transcripción intenta GPU (CUDA o Vulkan), luego otro tamaño de modelo y luego CPU.
- **Dos calidades de descarga:** 480p para analizar rápido y 1080p solo de los rangos elegidos para la entrega.
- **Retroalimentación persistente:** `clipfinder feedback "..."` guarda una corrección que se inyecta en todas las corridas futuras.

## Autor

Esteban Solarte, desarrollador backend (Node.js, TypeScript, Python) · [Portafolio](https://estebandev-portfolio.netlify.app) · [GitHub](https://github.com/EstebanDev08)
