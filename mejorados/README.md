# Mejorados

Aquí van las versiones mejoradas de cada simulador, en `mejorados/<slug>/index.html`, con el mismo nombre de carpeta que su original en `originales/<slug>/`.

Regla: una versión mejorada se sube **solo cuando Ricardo la aprueba**. Al subirla, se registra en `simuladores.js` rellenando el campo `mejorado` del simulador:

```js
"mejorado": {"ruta": "mejorados/<slug>/", "fecha": "dd-mm-aaaa", "nota": "qué cambió"}
```

La tarjeta del índice muestra entonces el botón «Abrir versión mejorada» y, debajo, la versión antigua; cada una se abre en una pestaña nueva.
