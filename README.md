# OpenClaw Tutorials

Guías prácticas para instalar y probar OpenClaw desde cero en Ubuntu/WSL.

Este repo reúne dos rutas de arranque:

1. **OpenClaw + Ollama** para empezar con modelo local y sin API keys.
2. **OpenClaw + NVIDIA + Kimi K2.5** para pasar de una base limpia a un proveedor cloud útil.

## Qué incluye

- tutorial completo para OpenClaw + Ollama
- tutorial completo para OpenClaw + NVIDIA + Kimi K2.5
- copys base para redes
- prompts visuales de referencia
- logos y assets base para piezas visuales

## Estructura

```text
openclaw-tutorials/
  README.md
  docs/
    tutorial-openclaw-ubuntu-ollama.md
    tutorial-openclaw-ubuntu-nvidia-kimi.md
    copys-redes-openclaw.md
    prompts-imagenes-openclaw.md
  assets/
    logos/
    posters/
  notebooks/
  visual-prompts/
```

## Tutoriales

- [OpenClaw desde cero con Ollama](docs/tutorial-openclaw-ubuntu-ollama.md)
- [OpenClaw desde cero con NVIDIA + Kimi K2.5](docs/tutorial-openclaw-ubuntu-nvidia-kimi.md)

## Cómo usar este repo

### Si quieres empezar con la ruta más simple
Sigue primero la guía de **Ollama**.

### Si ya quieres un proveedor cloud
Sigue la guía de **NVIDIA + Kimi K2.5**.

## Sobre notebooks

Se dejó una carpeta `notebooks/`, pero en este caso el formato principal correcto sigue siendo Markdown.

¿Por qué?

- las guías son lineales y de lectura rápida
- GitHub renderiza mejor Markdown para este tipo de tutorial
- un notebook solo aportaría valor si después quieres demos ejecutables, pruebas automáticas o walkthroughs más interactivos

Mi recomendación actual: usar notebooks solo en una fase posterior, si quieres convertir parte del material en demos reproducibles.

## Activos visuales

La carpeta `assets/posters/` queda lista para guardar los posters finales usados en LinkedIn o GitHub.

La carpeta `visual-prompts/` contiene prompts refinados para regenerar piezas con el pipeline visual.
