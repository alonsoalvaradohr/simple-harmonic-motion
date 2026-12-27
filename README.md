# Simple Harmonic Motion

**Dinámica, retrato de fase y conservación de energía**

**Estado:** Estructura inicial; no hay dossier final publicado. · `TATTO-09`

[Atlas de ingeniería visual](https://github.com/alonsoalvaradohr/engineering-visual-atlas) · [Objetivo](GOAL.md) · [Plan](PLAN.md)

## 1. Alcance Preliminar

Derivación dinámica de la ecuación del Movimiento Armónico Simple, solución general paramétrica, proyección fasorial, retrato de fase y conservación de energía mecánica.

## 2. Estándares Previstos

- **Motor documental:** LuaLaTeX modular (main.tex -> main.pdf) con patrón wrapper + body y embebido ISO 32000-1 (embedfile).
- **Síntesis gráfica:** TikZ + PGFPlots (sistema masa-resorte/péndulo, círculo fasorial, retrato de fase y balance energético).
- **Validación computacional:** Verificación simbólica e integración temporal en Python (SymPy/SciPy) y MATLAB (.m).
- **Rigor paramétrico:** Formulación 100% simbólica/agnóstica en teoría y figuras canónicas; valores concretos confinados a simulations/.

## 3. Estructura del Proyecto

```text
09_movimiento_armonico_simple/
├── README.md          # Esta ficha del proyecto
├── GOAL.md            # Meta, criterios verificables y restricciones (pendiente de detalle)
├── PLAN.md            # Plan táctico de capítulos y Phase Gates (pendiente de detalle)
├── KnowledgeBase/     # Fuentes primarias y catálogo de referencias
├── preamble/          # Preámbulos modulares LaTeX
├── chapters/          # Capítulos del dossier
├── appendices/        # Anexos y modelos embebidos ISO 32000-1
├── figures/tikz/      # Figuras vectoriales standalone
├── simulations/       # Modelos verificables (python, matlab)
└── attachments/       # Entregables consolidados
```

## Próximo entregable

Cerrar la derivación dinámica, la lámina de retrato de fase y las pruebas de conservación de energía. No se declara una prueba ejecutada aún.

---

**Licencia:** [licencia publicada del Atlas (CERN-OHL-S-2.0)](https://github.com/alonsoalvaradohr/engineering-visual-atlas/blob/main/LICENSE). Este repositorio independiente no incorpora actualmente un archivo `LICENSE` propio; el enlace no amplía por sí mismo los permisos de reutilización.
