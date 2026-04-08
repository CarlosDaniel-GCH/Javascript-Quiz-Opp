# JavaScript Quiz

Un simple proyecto de quiz interactivo hecho con JavaScript vanilla.

## Características

- Sistema de preguntas con múltiples opciones
- Seguimiento de puntuación
- Interfaz responsiva
- Uso de módulos ES6

## Estructura del Proyecto

```
├── app.js              # Punto de entrada
├── index.html          # Archivo principal
├── data/
│   ├── data.js         # Preguntas y respuestas
│   └── questionss.js    # Transformador de datos
├── models/
│   ├── question.js     # Clase Question
│   ├── Quiz.js         # Clase Quiz
│   └── UI.js           # Interfaz de usuario
└── styles/
    └── style.css       # Estilos
```

## Cómo Ejecutar

Abre `index.html` en tu navegador. Necesitas un servidor local para módulos ES6 (como Live Server en VS Code).

## Cómo Funciona

1. Las preguntas se cargan desde `data/data.js`
2. `questionss.js` las transforma en objetos Question
3. `Quiz.js` gestiona el índice y puntuación
4. `UI.js` renderiza las preguntas y opciones
5. Cuando el usuario selecciona una respuesta, se verifica contra la respuesta correcta y se actualiza el puntaje

## Tecnologías

- HTML5
- CSS3
- JavaScript (ES6 Modules)
