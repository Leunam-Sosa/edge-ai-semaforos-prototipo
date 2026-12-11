# Control Semafórico Adaptativo (Edge AI) — Prototipo Web

Prototipo visual del **Capítulo IV** del proyecto final de Tecnólogo en Desarrollo de Software (ITLA), enfocado en un sistema de control semafórico adaptativo mediante **Edge AI, YOLOv8, OpenCV y SUMO**.

## Alcance
- Es un prototipo de **simulación** para dos intersecciones en Santo Domingo Oeste:
  - **Av. Los Beisbolistas / Prolongación 27 de Febrero**
  - **Av. Los Beisbolistas / Autopista Duarte**
- Compara control de **tiempos fijos** vs. **control adaptativo** usando longitud de colas, tiempo de espera y tiempo de retraso.
- No controla semáforos, cámaras ni equipos físicos en la calle.

## Qué incluye la web
- **Panel:** Resumen general e intersección activa.
- **Intersecciones:** Configuración de accesos y fases semafóricas.
- **Detección:** Conteo vehicular simulado por acceso con YOLOv8 y OpenCV.
- **Simulaciones:** Escenarios de demanda (baja, media y alta) y seguimiento de fases en SUMO.
- **Resultados:** Comparación de métricas entre estrategias de control.

## Autor
- **Leunam Sosa Espinosa** (2021-0312) — ITLA, Santo Domingo, RD (2026).
