# Reglas recomendadas de Firestore

El proyecto usa el proyecto Firebase `lista-de-compras-c8463`. Las reglas actuales son desconocidas (el código histórico sugería `true`), así que conviene reemplazarlas por estas en Firebase Console → Firestore Database → Rules.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Salas nuevas: datos por sala, nunca una colección global filtrada en el cliente.
    match /rooms/{roomId}/{collection}/{docId} {
      allow read, write: if request.auth != null
                         && roomId.matches('^[A-Z0-9-]{3,12}$');
    }

    // Colección vieja: solo lectura para migrar una vez.
    // Después de migrar todas las salas, borrá este bloque.
    match /artifacts/{appId}/public/data/{collection}/{docId} {
      allow read: if request.auth != null;
      allow write: if false;
    }
  }
}
```

## Qué logran

- Exigen sesión anónima de Firebase (`request.auth != null`).
- Aíslan los datos por sala en la propia ruta (`rooms/{roomId}/...`), no por un filtro que el navegador puede evadir.
- Impiden que se siga escribiendo en la colección global vieja.

## Lo que NO resuelven

El código de sala es un enlace compartible: **quien lo conozca puede entrar**. Eso es parte del diseño. Para reducir el riesgo:

- Los códigos nuevos se generan con `crypto.getRandomValues` (6 caracteres, sin caracteres confusos).
- No publiques capturas con el código de una sala real.
- Si necesitás privacidad real, el siguiente paso es agregar un PIN por sala, no solo el código compartible.
