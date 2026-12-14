# mapas-carro

Mapas sin conexión por departamento de Colombia para **Car iOS Launcher** (SentraLabs).

- `indice.json`: la lista que lee la app (nombre, tamaño, fecha de los datos y SHA-256 de cada paquete).
- `<departamento>.bin`: la base vectorial (calles, agua, verde y nombres) de cada departamento.

La app verifica el tamaño y el SHA-256 antes de instalar un paquete, y la descarga sigue donde quedó si se corta.

## Datos y licencia

Los datos de los mapas son © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), disponibles bajo la
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Estos paquetes son una base de datos
derivada y se publican bajo la misma licencia ODbL.
