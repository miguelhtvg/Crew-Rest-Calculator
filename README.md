<p align="center">
  <img src="icons/icon-192.png" width="96" alt="Icono de Crew Rest Calculator">
</p>

<h1 align="center">Crew Rest Calculator</h1>

<p align="center">
  Calculadora para repartir el descanso de la tripulación en vuelos largos.<br>
  App web instalable en el móvil que funciona sin conexión.
</p>

<p align="center">
  <a href="https://miguelhtvg.github.io/Crew-Rest-Calculator/"><b>Abrir la app →</b></a>
</p>

<p align="center">
  <img src="docs/calculo.png" width="260" alt="Cálculo de turnos de descanso">
  &nbsp;
  <img src="docs/sol.png" width="260" alt="Posición del sol durante el vuelo">
  &nbsp;
  <img src="docs/instalar.png" width="260" alt="Ventana para instalar la app">
</p>

## Qué hace

Introduces la hora de despegue y de aterrizaje en Z (UTC) y el número de tripulantes. La app reparte el tiempo de crucero en turnos de descanso iguales y te da la hora exacta de cada uno.

- **3 o 4 tripulantes.** Con 3, el descanso se reparte en 3 turnos. Con 4, en 2 turnos en los que descansan de dos en dos.
- **Márgenes configurables.** Se reservan unos minutos tras el despegue, entre relevos y antes del aterrizaje. Se guardan en hasta 3 perfiles (por ejemplo 30/15/30).
- **Vuelos que cruzan la medianoche.** Si la hora de aterrizaje es anterior a la de despegue, cuenta como día siguiente y se marca con ⁺¹.
- **Barra de reparto.** Muestra de un vistazo los márgenes, cada turno y cada relevo a lo largo del vuelo.

## Mi alarma

<img src="docs/alarma.png" width="360" alt="Mi alarma" align="right">

Eliges qué tripulante eres y cuántos minutos antes quieres despertarte. La app te muestra la hora a la que tienes que poner la alarma, en la hora local de tu teléfono y también en Z.

<br clear="right">

## Posición del sol durante el vuelo

Con el aeropuerto de origen y de destino (código IATA o ICAO), el nivel de crucero y la fecha, la app dibuja la altura del sol a lo largo de la ruta ortodrómica:

- Amaneceres y anocheceres en vuelo, teniendo en cuenta la refracción y la depresión del horizonte según la altitud.
- Si cada turno de descanso cae de día o de noche.
- Cálculo solar con el algoritmo de la NOAA. La lista de aeropuertos (OurAirports, dominio público) va incluida en la app, así que funciona sin conexión.

## Instalar en el móvil

Al abrir la web en el navegador del móvil aparece una ventana que te guía para instalarla.

- **iPhone (Safari):** botón Compartir → *Añadir a pantalla de inicio* → *Añadir*.
- **Android (Chrome):** botón *Instalar*, o menú ⋮ → *Instalar aplicación*.

Una vez instalada se abre a pantalla completa como cualquier app y **funciona sin conexión**, también en vuelo. Cuando hay conexión se actualiza sola.

## Privacidad

No hay cuentas ni servidores. Todo se calcula en el propio teléfono y los perfiles y ajustes se guardan solo en tu dispositivo.

## Estructura

Sitio estático sin dependencias ni proceso de compilación, publicado con GitHub Pages.

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La app completa: interfaz, estilos y lógica |
| `manifest.webmanifest` | Datos para instalarla como app (nombre, iconos y colores) |
| `sw.js` | Service worker que guarda la app para usarla sin conexión |
| `airports.json` | Aeropuertos con sus coordenadas para el cálculo del sol |
| `icons/` | Iconos de la app y favicon |
| `docs/` | Capturas de este README |

Para probarla en local basta con servir la carpeta, por ejemplo con `python3 -m http.server`, y abrir `http://localhost:8000`.

---

<p align="center">© 2026 <b>Miguel H. T.</b></p>
