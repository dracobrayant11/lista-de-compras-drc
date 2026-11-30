# Lista de Compras DRC (planificador + calculadora)

Aplicación de una sola página pensada para usarse en el celular, con salas compartibles para hacer compras en conjunto.

```
https://listadecomprasdr.netlify.app
```

`index.html` contiene todo: interfaz, estilos y JavaScript. No hay build ni dependencias de instalación; Tailwind y Firebase se cargan por CDN.

## Funciones

- **Planificador**: productos pendientes antes de ir a comprar.
- **Calculadora**: precio, cantidad, descuento por item, descuento global de billetera, total y cuotas 2/3/4.
- **Salas compartidas**: se entra con un código `DRC-XXXXXX` o por link `?room=...`.
- **Modo offline**: los datos se guardan primero en el dispositivo; los cambios se encolan y se reenvían al reconectar.
- **Apoyo opcional**: botón y QR de PayPal, sin desbloquear funciones.

## Seguridad y datos

- Los datos ya no se leen de una colección global filtrada en el navegador: viven en `rooms/{roomId}/items` y `rooms/{roomId}/plan`.
- Los nombres se escapan antes de dibujarse (no se usa `innerHTML` con texto del usuario directamente).
- Hay una migración única desde el esquema anterior y desde el caché local antiguo.
- Las reglas recomendadas de Firestore están en [`FIRESTORE_RULES.md`](FIRESTORE_RULES.md). **Deben aplicarse en la consola de Firebase**; el código no puede cambiarlas.

## Comportamiento offline

1. Toda escritura se aplica y se guarda en `localStorage` antes de tocar la red.
2. Si hay conexión, se encola la operación y se envía a Firestore; si falla, se reintenta cada 5 s.
3. Al reconectar se reanuda la suscripción y se fusionan los cambios por ID y `updatedAt` (último cambio gana).
4. Bloquear el celular ya no pierde la lista: el estado sobrevive porque siempre está en el almacenamiento local.

## Despliegue

El sitio original se subió con Netlify Drop, que no actualiza la URL existente. Para publicar esta versión manteniendo la misma dirección hay que conectar el repo al proyecto de Netlify mediante GitHub App (en *Project configuration → Build & deploy → Link repository*).
