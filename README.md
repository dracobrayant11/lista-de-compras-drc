# Lista de Compras DRC (versión con planificador + calculadora)

Código fuente recuperado del sitio desplegado en Netlify:

```
https://listadecomprasdr.netlify.app
```

Es una aplicación de una sola página: `index.html` contiene el HTML, los estilos (Tailwind por CDN) y todo el JavaScript.

## Funcionalidad

- Salas compartidas por código (`DRC-XXXXX`).
- **Planificador**: productos pendientes antes de ir a comprar.
- **Calculadora**: precio, cantidad y descuento por item, descuento global de billetera, total y cuotas (2/3/4).
- Persistencia en Firebase Firestore (`lista-de-compras-c8463`) con modo local como fallback.

## Estado

Recuperado desde el deploy público para revisión y modificación. El sitio original fue subido con Netlify Drop, así que no se actualiza en el lugar: un nuevo deploy crea una URL nueva salvo que se conecte este repo al proyecto de Netlify.
