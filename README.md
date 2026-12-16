# Crew Rest Calculator

App web instalable (PWA) para repartir el descanso de la tripulación en vuelo.

- Entrada: hora de despegue y de aterrizaje en Z (UTC) (si el aterrizaje es anterior, se entiende día siguiente) y 3 o 4 tripulantes (con 3 se reparte en 3 turnos; con 4, en 2 turnos de dos en dos).
- Se excluyen 30 min tras el despegue y 30 min antes del aterrizaje, y se dejan 15 min entre relevos (se guardan en dos perfiles personalizables; el primero viene con 30/15/30).
- El tiempo restante se reparte en turnos iguales.

Sitio estático: `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`.
- Mi alarma: eliges qué tripulante eres y cuántos minutos antes quieres despertarte; muestra la hora de la alarma en la hora local del móvil y en Z.
- Posición del sol durante el vuelo: con origen, destino (IATA/ICAO), FL de crucero y fecha, muestra la altura del sol (algoritmo NOAA) a lo largo de la ruta ortodrómica, con depresión del horizonte según altitud, amaneceres/anocheceres y si cada turno cae de día o de noche. Aeropuertos de OurAirports (dominio público) incluidos en airports.json para uso sin conexión.
