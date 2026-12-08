# Argentina — OpenStreetMap places and cities

The named places and the cities of **Argentina** (AR), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 281,675 places in 26 part(s) of this repository
- 53,830 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **83 cities**, **516 towns** and 53,231 smaller settlements, 53,830 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Avellaneda | city | -34.6648 | -58.3628 |
| Bahía Blanca | city | -38.7176 | -62.2655 |
| Banfield | city | -34.7437 | -58.3961 |
| Berazategui | city | -34.7633 | -58.2117 |
| Berisso | city | -34.8689 | -57.8829 |
| Bernal | city | -34.7114 | -58.2813 |
| Bernal Oeste | city | -34.7204 | -58.3030 |
| Buenos Aires | city | -34.6096 | -58.3888 |
| Caseros | city | -34.6074 | -58.5661 |
| Castelar | city | -34.6556 | -58.6425 |
| Cipolletti | city | -38.9313 | -67.9906 |
| Comodoro Rivadavia | city | -45.8632 | -67.4753 |
| Concordia | city | -31.3972 | -58.0173 |
| Corrientes | city | -27.4687 | -58.8312 |
| Córdoba | city | -31.4167 | -64.1834 |
| Ezpeleta Oeste | city | -34.7630 | -58.2613 |
| Florencio Varela | city | -34.8044 | -58.2783 |
| Formosa | city | -26.1853 | -58.1745 |
| General Roca | city | -39.0268 | -67.5755 |
| Godoy Cruz | city | -32.9253 | -68.8444 |
| González Catán | city | -34.7692 | -58.6480 |
| Gregorio de Laferrere | city | -34.7505 | -58.5846 |
| Gualeguaychú | city | -33.0079 | -58.5110 |
| Guaymallén | city | -32.9001 | -68.7875 |
| Isidro Casanova | city | -34.7037 | -58.5862 |
| Ituzaingó | city | -34.6583 | -58.6671 |
| José C. Paz | city | -34.5119 | -58.7777 |
| Junín | city | -34.5934 | -60.9462 |
| La Banda | city | -27.7357 | -64.2434 |
| La Plata | city | -34.9207 | -57.9538 |
| La Rioja | city | -29.4127 | -66.8559 |
| Lanús Este | city | -34.7109 | -58.3742 |
| Lanús Oeste | city | -34.7031 | -58.3954 |
| Libertad | city | -34.7004 | -58.6835 |
| Lomas de Zamora | city | -34.7573 | -58.4027 |
| Maipú | city | -32.9846 | -68.7882 |
| Mar del Plata | city | -37.9976 | -57.5482 |
| Mendoza | city | -32.8894 | -68.8446 |
| Merlo | city | -34.6605 | -58.7322 |
| Monte Grande | city | -34.8193 | -58.4664 |
| Moreno | city | -34.6397 | -58.7898 |
| Morón | city | -34.6510 | -58.6217 |
| Neuquén | city | -38.9520 | -68.0592 |
| Olavarría | city | -36.8939 | -60.3232 |
| Paraná | city | -31.7330 | -60.5299 |
| Pergamino | city | -33.8975 | -60.5750 |
| Posadas | city | -27.3665 | -55.8943 |
| Puerto Madryn | city | -42.7673 | -65.0366 |
| Quilmes | city | -34.7257 | -58.2631 |
| Quilmes Oeste | city | -34.7461 | -58.2878 |
| Rafael Castillo | city | -34.6996 | -58.6309 |
| Rafaela | city | -31.2527 | -61.4917 |
| Ramos Mejía | city | -34.6482 | -58.5623 |
| Resistencia | city | -27.4511 | -58.9865 |
| Rivadavia | city | -31.5305 | -68.5945 |
| Rosario | city | -32.9594 | -60.6617 |
| Río Cuarto | city | -33.1238 | -64.3490 |
| Río Gallegos | city | -51.6215 | -69.2150 |
| Río Grande | city | -53.7858 | -67.7019 |
| Salta | city | -24.7893 | -65.4103 |

The other 539 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
