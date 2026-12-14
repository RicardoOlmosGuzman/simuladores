# Simuladores de física y matemática

Simuladores escolares hechos por Ricardo Olmos con Claude, para clases de física y matemática en Chile (enseñanza media, preuniversitario y formación docente).

**Índice navegable:** https://ricardoolmosguzman.github.io/simuladores/

## Estructura

- `originales/<slug>/`: el simulador tal como estaba antes del proyecto de investigación (14-12-2026). El código no se modificó: cada archivo es una copia exacta del artefacto de Claude, del archivo local o del repositorio donde estaba.
  - Si hay varias versiones del mismo simulador, están en `v1/`, `v2/`, etc., en orden de fecha.
- `mejorados/<slug>/`: versión mejorada, cuando Ricardo la aprueba.
- `simuladores.js`: catálogo (código, curso, unidad, tema, uso en clase, versiones, mejorado, ícono y pregunta que responde). Lo lee `index.html`.
- `index.html`: índice por pasos (área › curso › unidad › tarjetas). Cada tarjeta abre la versión mejorada y la antigua en pestañas nuevas.

## Archivos que no son HTML

- **C3 Urano y el planeta oculto** (`originales/urano-planeta-oculto/clase-3-kepler-y-newton.pdf`): presentación de la Clase 3; la animación está en las diapositivas 20 a 26. Se abre en el navegador.
- **C8 GIF de mareas** (`originales/gif-mareas/mareas-tierra-luna-sin-rotacion.gif`): se abre en el navegador.
- **CM9 Fichas en cajas** (`originales/fichas-en-cajas-geogebra/fichas-en-cajas.ggb`): archivo de GeoGebra. Descárgalo y ábrelo en https://www.geogebra.org/classic (menú ☰ › Abrir › desde tu equipo) o con GeoGebra Clásico.
- **CM5 Homotecia en GeoGebra**: registrado en el catálogo, pero sin archivo (no se encontró el .ggb).

## Simuladores ajenos (por confirmar)

- **N2 Propagación de ondas sísmicas** es de Sebastián Azargado (Ricardo lo asesoró). Está aquí con autorización provisional de Ricardo, mientras conversa con él. Para quitarlo: borrar `originales/ondas-sismicas/` y su entrada en `simuladores.js`.
