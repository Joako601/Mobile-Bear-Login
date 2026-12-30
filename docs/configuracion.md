# Configuración

Lo necesario para ejecutar la app con tu propio proyecto de Firebase. Los comandos básicos están en el
[inicio rápido](../README.md#inicio-rápido).

## Firebase

1. Crea un proyecto en la [consola de Firebase](https://console.firebase.google.com/).
2. En **Authentication**, activa el proveedor **Correo electrónico/contraseña**.
3. En **Users**, agrega un usuario. La app pide una contraseña de 8 caracteres o más, con mayúscula,
   minúscula, número y símbolo.
4. En **Configuración del proyecto**, registra una app para la plataforma que vas a usar.
5. Copia sus datos en `lib/firebase_options.dart`:

| Campo | Qué es |
|---|---|
| `apiKey` | Clave de API de la app |
| `appId` | Identificador de la app; cambia en cada plataforma |
| `messagingSenderId` | Número del proyecto |
| `projectId` | Identificador del proyecto |

En Android, el nombre del paquete es `com.example.login_rive_animation`.

El archivo define una sola configuración, así que sirve para una plataforma a la vez. Está en
`.gitignore`, junto con `google-services.json` y `GoogleService-Info.plist`.

`flutterfire configure` genera un archivo con el mismo nombre, pero con la clase
`DefaultFirebaseOptions`. La app espera una constante llamada `firebaseOptions`: usa la plantilla.

## Dirección del backend

La app pide `GET /products` a `http://localhost:8090`. Para usar otra dirección:

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8090
```

| Dónde corre la app | Dirección |
|---|---|
| Chrome o simulador de iOS | `http://localhost:8090` |
| Emulador de Android | `http://10.0.2.2:8090` |
| Teléfono | `http://IP_DE_TU_COMPUTADORA:8090`, en la misma red Wi-Fi |

Si la lista de productos muestra un error, comprueba que la API responda:

```bash
curl http://localhost:8090/products
```
