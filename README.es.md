# Dominando Claude: guía de capacitación en IA para Biosteel

[English](README.md) · **Español**

Guía de capacitación interactiva para que el personal de Biosteel de Colombia use Claude, un asistente de IA, en su trabajo. Convierte el material de formación de la empresa en un curso web de 4 niveles y 16 módulos, con recetario de prompts, videos, presentación y evaluación.

## Contenido

| Nivel | Temas |
|---|---|
| 1. Fundamentos y primeros pasos | Qué es la IA generativa y qué es Claude, acceso y primera conversación, anatomía de un buen prompt (contexto · tarea · formato), qué esperar y qué no |
| 2. Productividad diaria | Redacción y mejora de documentos, resúmenes, plantillas reutilizables, casos prácticos por área en Biosteel |
| 3. Trabajo experto | Prompts estructurados y por pasos, análisis de Excel, PDF y CSV, flujos encadenados con Proyectos, verificación y control de calidad |
| 4. Dominio, ética y aplicación | Prompts reutilizables (Skills) del cargo, seguridad de la información y normativa colombiana, ética laboral, proyecto final: mi asistente personalizado |

Incluye también un recetario de prompts, lecciones en video, una presentación, una evaluación y un manual descargable (`assets/manual.pdf`).

## Tecnologías

HTML · React (JSX cargado en el navegador) · CSS · sin compilación

## Cómo verla

Abre `index.html` en el navegador o sirve la carpeta con cualquier servidor estático (por ejemplo `python3 -m http.server`).

## Estructura

```
index.html          # punto de entrada
guia/data.js        # contenido del curso (niveles, módulos, recetario)
guia/*.jsx          # vistas: núcleo, evaluación, recetario, videos, presentación
guia/styles.css     # estilos
assets/manual.pdf   # manual de capacitación
```

## Autora

**Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
