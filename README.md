# React Virtual Wallet

Billetera virtual para registrar ingresos y gastos, hecha con React, Redux y Firebase.

## Funciones

- Registro e inicio de sesión con correo o Google (Firebase Auth).
- Ingresos y gastos por usuario, guardados en Firestore y actualizados en tiempo real.
- Totales de ingresos y gastos.
- Rutas públicas y privadas según la sesión.

## Stack

React 16, Redux con redux-observable, React Router 5, Firebase 7, Sass, Jest y Enzyme.

## Estructura

- `src/api/`: acceso a Firebase.
- `src/store/`: estado, acciones y epics.
- `src/containers/`: pantallas y sus pruebas.
- `src/routers/`: rutas públicas y privadas.

## Estado

Proyecto de aprendizaje, sin mantenimiento. Quedó a mitad de una migración de redux-thunk a redux-observable, y `package.json` no declara todas las dependencias que usa el código.
