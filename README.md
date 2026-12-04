# CW07 · Uso de gestos

Juego de la serpiente hecho con Expo SDK 58, React Native y TypeScript. Desliza el dedo sobre el tablero para cambiar de dirección. Cada manzana suma 10 puntos y hace crecer la serpiente. Usa los botones de la parte superior para pausar, continuar o reiniciar la partida.

## Cómo ejecutar el proyecto

Instala las dependencias y arranca Expo desde la carpeta del proyecto.

```bash
npm ci
npm start
```

Para abrir la versión web, ejecuta `npm run web`. En el navegador puedes arrastrar sobre el tablero para cambiar de dirección.

## Estructura del proyecto

- `src/app/` contiene la pantalla inicial y el layout de Expo Router.
- `components/` contiene el tablero, la serpiente, la manzana y los controles.
- `types/` define las coordenadas y las direcciones.
- `utils/` comprueba si la serpiente comió o salió del tablero y genera nuevas posiciones para la comida.
- `styles/` contiene la paleta de colores.
