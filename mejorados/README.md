# Mejorados

Aquí van las versiones mejoradas de cada simulador, en `mejorados/<slug>/index.html`, con el mismo nombre de carpeta que su original en `originales/<slug>/`.

Regla: una versión mejorada se sube **solo cuando Ricardo la aprueba**. Al subirla, se registra en `simuladores.js` rellenando el campo `mejorado` del simulador:

```js
"mejorado": {"ruta": "mejorados/<slug>/", "fecha": "dd-mm-aaaa", "nota": "qué cambió"}
```

El índice muestra entonces el original y el mejorado lado a lado, con el botón «Comparar lado a lado».
