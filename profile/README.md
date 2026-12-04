<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-oscuro.svg">
    <img src="logo.svg" alt="Logo del sistema: tres líneas que convergen en una estación" width="150">
  </picture>
</p>

<h1 align="center">Telemetría URU</h1>

<p align="center">
  Sistema distribuido para el monitoreo y análisis de métricas de rendimiento en entornos cliente-servidor
  <br>
  <a href="https://telemetria-uru.tech">telemetria-uru.tech</a>
</p>

Un agente en cada nodo mide el hardware, la red y las peticiones del servicio que corre ahí, sin modificar ese servicio.
Un servidor central recibe las mediciones, las guarda y avisa si un nodo deja de responder. Todo se ve en vivo en un
tablero web.

> **Trabajo Especial de Grado**, Universidad Rafael Urdaneta. Esta cuenta la llevan los autores: no es una página
> oficial de la universidad. Los repositorios están en privado mientras se escribe y se mide. Cuando un número sea un
> resultado de la tesis, se va a decir que lo es.

## Repositorios

| Repositorio | Contenido |
|---|---|
| [`sistema-telemetria`](https://github.com/telemetria-uru/sistema-telemetria) | El agente en Rust, el servidor central y el tablero web en React |
| [`gacetin`](https://github.com/telemetria-uru/gacetin) | Aplicación distribuida observada (pasarela HTTP, cuatro servicios gRPC y PostgreSQL) |
| [`sitio-publico`](https://github.com/telemetria-uru/sitio-publico) | Página pública en Astro ([telemetria-uru.tech](https://telemetria-uru.tech)) |

## Autores

[Marcelo Perozo](https://marcelopcx.me) y [Andrés Arrias](https://andresarrias.me). Tutor: Ing. Rafael Andrés Mata Ramos.

Facultad de Ingeniería, Escuela de Ingeniería en Computación. Maracaibo, Venezuela, 2026.

---

<p align="center"><em>Dedicated to Javier Pérez (<a href="https://github.com/kaucrow">@kaucrow</a>)</em></p>
