# 0001: mostrar un mensaje genérico cuando falla el acceso

- **Estado:** aceptada
- **Fecha:** 2026-11-16

## Contexto

Firebase puede informar por qué falló un inicio de sesión. Si la app dijera "ese correo no existe",
cualquiera podría averiguar qué correos tienen cuenta.

## Opciones consideradas

El historial no registra otras opciones. La alternativa habitual es señalar el campo que falló, que ayuda
al usuario, pero revela si la cuenta existe.

## Decisión

Mostrar "Correo o contraseña incorrectos", sin marcar ningún campo. El commit
[`08391ec`](https://github.com/Joako601/Mobile-Bear-Login/commit/08391ec) indica que se siguió la guía de
autenticación de OWASP.

## Consecuencias

- El aviso no confirma qué correos están registrados.
- Quien se equivoca no sabe qué dato corregir.
- Cualquier error de Firebase, salvo la falta de conexión, muestra el mismo aviso. Un problema de
  configuración también parece una contraseña incorrecta.
- Los errores de formato sí se marcan en su campo, porque se revisan antes de consultar a Firebase.
