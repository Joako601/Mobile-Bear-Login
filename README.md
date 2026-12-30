<p align="center">
  <img src="docs/assets/banner.svg" alt="Mobile Bear Login, en Flutter, con Rive y Firebase. Un oso se tapa los ojos detrás de un campo de contraseña y espía entre los dedos." width="100%">
</p>

# Mobile Bear Login

![Flutter 3.47](https://img.shields.io/badge/Flutter-3.47-lightgrey)
![Dart 3.13](https://img.shields.io/badge/Dart-3.13-lightgrey)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-lightgrey)](LICENSE)

Mobile Bear Login es una app de Flutter con un inicio de sesión animado, para quien quiere ver cómo se
conecta una animación de Rive con un formulario real.

Un oso reacciona a lo que haces: sigue el correo con la mirada, se tapa los ojos al escribir la
contraseña y celebra o se asusta según la respuesta de Firebase. Al entrar, la app muestra los productos
de [market-backend](https://github.com/Joako601/market-backend), una API hecha con Spring Boot.

## Estado

Proyecto escolar, sin versiones publicadas. Se usó en un teléfono Android y también compila para web. Las
demás plataformas no se han probado.

## Capturas

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/capturas-oscuro.png">
    <img src="docs/assets/capturas-claro.png" alt="Dos celulares con el inicio de sesión. Con una contraseña incorrecta, el oso se asusta y aparece el aviso Correo o contraseña incorrectos. Con el acceso correcto, el oso celebra." width="100%">
  </picture>
</p>

<p align="center"><sub>El correo y la contraseña de las capturas se reemplazaron por datos de ejemplo.</sub></p>

## Qué hace

- **Sigue lo que escribes.** La mirada del oso avanza con el correo y vuelve a su lugar tras 3 segundos
  sin teclear.
- **Respeta la contraseña.** El oso se tapa los ojos mientras ese campo está activo.
- **Valida antes de enviar.** Revisa el formato del correo y de la contraseña sin llamar a Firebase.
- **No da pistas.** Si los datos no coinciden, el aviso no dice si falló el correo o la contraseña.
- **Muestra productos.** Lista nombre, existencias, categoría y precio desde la API.

## Inicio rápido

Necesitas Flutter 3.47 o superior, un proyecto de Firebase y
[market-backend](https://github.com/Joako601/market-backend#quick-start) en el puerto 8090.

```bash
git clone https://github.com/Joako601/Mobile-Bear-Login.git
cd Mobile-Bear-Login
cp lib/firebase_options.dart.example lib/firebase_options.dart
flutter pub get
```

Pon los datos de tu proyecto en `lib/firebase_options.dart` y crea un usuario de prueba, como explica la
[guía de configuración](docs/configuracion.md). Después, inicia la app en Chrome:

```bash
flutter run -d chrome
```

En un emulador o en un teléfono, indica la [dirección del backend](docs/configuracion.md#dirección-del-backend).
Funciona bien si el oso celebra al entrar y aparece la lista de productos.

## Arquitectura

Flutter, Rive, Firebase Auth y el paquete `http`, sin una librería de manejo de estado.

```mermaid
flowchart LR
    usuario(["Usuario"])
    login["LoginScreen<br/>formulario y validación"]
    rive["Rive<br/>máquina Login Machine"]
    firebase["Firebase Auth"]
    productos["ProductsScreen<br/>lista"]
    api["market-backend<br/>GET /products"]

    usuario --> login
    login -->|foco, texto y resultado| rive
    login -->|correo y contraseña| firebase
    login -->|acceso correcto| productos
    productos --> api
```

| Entrada de Rive | Cuándo cambia |
|---|---|
| `isChecking` | Al escribir el correo |
| `numLook` | Con la cantidad de letras del correo, de 0 a 100 |
| `isHandsUp` | Al entrar o salir del campo de contraseña |
| `trigSuccess` y `trigFail` | Con el resultado del inicio de sesión |

## Limitaciones conocidas

- Exige una contraseña de 8 caracteres con mayúscula, minúscula, número y símbolo. Una cuenta de Firebase
  con una más simple no puede entrar.
- El inicio de sesión no protege los productos: la API no pide autenticación.
- **Register** y **Forgot password?** todavía no hacen nada.
- Entrar tarda al menos 4 segundos, por dos pausas que dejan ver las animaciones.
- En Android se permite HTTP sin cifrar, necesario para el backend local.
- No tiene pruebas automáticas. `flutter analyze` revisa el código.

## Documentación

- [Configuración](docs/configuracion.md): Firebase, usuario de prueba y dirección del backend.
- [ADR 0001](docs/adr/0001-mensaje-de-error-generico.md): por qué el aviso de error es genérico.

## Autor

**Joaquin Uriona**, Backend Developer Jr. Autor de la app, desarrollada como proyecto escolar, y de su
[backend](https://github.com/Joako601/market-backend).
[GitHub](https://github.com/Joako601) · [LinkedIn](https://www.linkedin.com/in/joaquin-uriona-3b47133ab/)

La animación del oso es
[Animated Login Character](https://rive.app/marketplace/2244-7248-animated-login-character/), de JcToon.

## Licencia

El código tiene [licencia MIT](LICENSE): puedes usarlo, modificarlo, distribuirlo y venderlo si conservas
el aviso de copyright. La animación `assets/login-bear-animation.riv`, que también aparece en las capturas,
no entra en esa licencia: su autor la publicó como CC BY, que exige darle crédito.
