# NewGlass — Optimizador de Corte de Vidrio

NewGlass es un sistema web para gestionar materiales y pedidos y optimizar la
distribución de piezas de vidrio sobre planchas y retazos reutilizables.

## Stack principal

- Frontend: React y Vite.
- Backend: Python y FastAPI, como una única aplicación desplegable.
- Persistencia: PostgreSQL/Supabase, con SQLAlchemy y Alembic.
- Validación: pytest en backend; ESLint y build de Vite en frontend.

## Organización del repositorio

```text
backend/       API y módulos del backend
frontend/      Interfaz web organizada progresivamente por features
docs/          Arquitectura, SPEC, pruebas, decisiones y evidencia
experiments/   Exploración reproducible, incluida rasterización
```

El repositorio está en migración progresiva hacia la
[arquitectura modular aprobada](docs/adr/ADR-001-seleccion-arquitectura.md).
El backend organiza cada módulo en `domain`, `application`, `infrastructure` y
`presentation`. El frontend utiliza `features/` y no replica esas capas.
El código anterior permanece operativo en sus rutas actuales hasta que el
responsable de cada módulo lo migre con pruebas.

## Experimentación: seis motores sobre 100 pedidos

Experimento reproducible que compara los seis motores de optimización (FF, BF, WF, HF, M5 y M6-BS) sobre **100 pedidos (3665 piezas)** generados con semilla fija, usando el código real del backend en el commit `106d6f4`. Cada pedido se resolvió con los seis motores (600 ejecuciones, todas completas, 7,0 min en Colab) con resolución 5 mm, margen 5 mm, separación 3 mm, retazo mínimo 100 mm, plancha 2440 × 1830 mm y paso angular de 5°. La comprobación de determinismo repitió 30 ejecuciones con resultados idénticos (30/30).

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/melendezzz26/newglass-backend/blob/main/docs/evidence/experimentacion-pedidos/Experimentacion_Seis_Motores_Pedidos.ipynb)

| Motor | Error medio vs. mejor (%) | Mejor solución (% de pedidos) | Exceso de merma (pp) | Merma media (m²) | Retazo recuperable (m²) | Planchas totales | Trazos por pedido | Aprovechamiento (%) | Tiempo medio (s) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| FF | 7,09 | 6 | 6,03 | 2,15 | 4,06 | 473 | 96,8 | 67,27 | 0,45 |
| BF | **2,29** | **32** | **1,52** | **1,54** | 4,00 | **458** | **94,9** | **69,91** | 0,71 |
| WF | 2,75 | 26 | 1,67 | 1,57 | 4,28 | 465 | 96,3 | 69,32 | 0,54 |
| HF | 3,25 | 16 | 2,41 | 1,65 | 4,07 | 462 | 96,8 | 69,32 | 0,92 |
| M5 | 5,64 | 3 | 3,61 | 1,84 | **4,50** | 476 | 103,2 | 67,63 | 0,56 |
| M6-BS | 5,56 | 29 | **1,52** | 1,54 | 4,35 | 466 | 97,5 | 68,18 | 1,04 |

La prueba de Friedman rechaza la igualdad entre motores en exceso de merma (χ² = 151,4; W = 0,303), planchas (χ² = 29,8; p = 1,6·10⁻⁵), trazos (χ² = 88,3) y tiempo (χ² = 410,4; W = 0,821), todas con p < 0,001. El par más parecido (BF–WF) difiere en el 87 % de los pedidos.

![Comparación de los seis motores](https://raw.githubusercontent.com/melendezzz26/newglass-backend/main/docs/evidence/experimentacion-pedidos/resultados_experimento/01_resumen_motores.png)

**Cómo reproducirlo.** Abrir el notebook en Colab y ejecutar todo (Entorno de ejecución → Ejecutar todo). El notebook clona el backend en el commit `106d6f4`, genera los 100 pedidos con la semilla `2026`, corre los seis motores y guarda las tablas y figuras en `resultados_experimento/`. Notebook, datos y resultados: [`docs/evidence/experimentacion-pedidos`](https://github.com/melendezzz26/newglass-backend/tree/main/docs/evidence/experimentacion-pedidos) del backend.

## Guías

- [Contribuir y organizar el trabajo](CONTRIBUTING.md).
- [Preparar y ejecutar el backend](backend/README.md).
- [Preparar y ejecutar el frontend](frontend/README.md).
- [Índice de documentación](docs/README.md).
- [Experimentos de rasterización](experiments/raster/README.md).

Durante Sprint 1, la experimentación de optimización se centra en rasterización.
First Fit, Best Fit y Worst Fit quedan fuera del alcance de ese sprint.
