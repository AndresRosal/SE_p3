## Circuito y demo

![Esquema del circuito](./circuito.png)

<video src="./video_explicativo.mp4" controls width="480">
  Tu navegador no soporta vídeo embebido. Puedes descargarlo desde
  <a href="./video_explicativo.mp4">este enlace</a>.
</video>

## Detalles de la implementación

He implementado la práctica usando una máquina de estados con un enum para los estados principales y otro para los sub-menús de admin. Para el botón de reset/admin usé una interrupción hardware en modo CHANGE que detecta cuando se pulsa y cuando se suelta. En la ISR solo marco el tiempo de inicio y fin con variables volatile, y luego en el loop principal evalúo la duración de la pulsación: si son 2-3 segundos reinicia el servicio, si son 5+ segundos entra o sale de admin. El watchdog lo configuré a 8 segundos y lo reseteo al inicio de cada loop para que si algo se bloquea, el sistema se reinicie automáticamente.

Implementé un caché en el LCD para que solo se actualice cuando el mensaje realmente cambia y así evitar parpadeos. Para los precios los guardo en centavos como enteros para evitar problemas de precisión con floats, y solo los convierto a decimales cuando los muestro. En el estado de servir café, el LED se ilumina de forma proporcional al progreso (si está al 30% del tiempo aleatorio, brilla al 30% de intensidad), calculando el progreso como porcentaje del tiempo transcurrido.

He evitado usar delay() y uso millis() para todo, con una función auxiliar que calcula si ha pasado un intervalo. Por cierto, el LCD no puede mostrar los símbolos de ºC ni %, así que los quité y pongo "Temp: XX C" y "Hum: XX" directamente.