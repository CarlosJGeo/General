Las diferencias entre **WGS84** y **ETRS89** son **pequeñas pero importantes**, especialmente si necesitas precisión geodésica o trabajas en aplicaciones de cartografía o topografía en Europa.

---

### 🗺️ Resumen rápido

| Característica           | **WGS84**                                | **ETRS89**                             |
| ------------------------ | ---------------------------------------- | -------------------------------------- |
| Sistema                  | Mundial                                  | Europeo                                |
| EPSG                     | 4326 (geográfico), 4979 (con altura)     | 4258 (geográfico), 25830 (UTM zona 30) |
| Basado en                | Sistema global GPS                       | WGS84 "congelado" en 1989              |
| Referencia en el tiempo  | Se actualiza con el movimiento de placas | Fijo al año 1989 (sin desplazamiento)  |
| Desplazamiento en Europa | Hasta 1–2 metros (a 2025)                | Sin desplazamiento en Europa           |
| Uso típico               | Navegación, Google Earth, GPS            | Cartografía oficial europea            |

---

### 🔍 Detalles técnicos

#### 1. **Origen y definición**

* **WGS84 (World Geodetic System 1984)**:

  * Sistema global definido por el Departamento de Defensa de EE.UU. para GPS.
  * Se actualiza regularmente para tener en cuenta el **movimiento de placas tectónicas** (versión actual es WGS84(G2139), desde 2021).
* **ETRS89 (European Terrestrial Reference System 1989)**:

  * Es un sistema fijo en el tiempo, definido por el IAG (International Association of Geodesy).
  * Coincide con WGS84 **en 1989.0**, pero **no se actualiza** para moverse con las placas.

#### 2. **Movimiento de placas tectónicas**

* La placa euroasiática se desplaza \~2.5 cm por año respecto al marco global WGS84.
* En 2025, eso implica una diferencia de hasta **90 cm – 1.2 metros** entre coordenadas en WGS84 actuales y ETRS89 (dependiendo de la ubicación exacta en Europa).

#### 3. **¿Cuándo importa esta diferencia?**

* **No importa** si estás trabajando con datos generales o navegando con GPS o usando Google Earth.
* **Importa mucho** si trabajas con cartografía de precisión, redes geodésicas nacionales, o topografía legal en Europa.

---

### 📐 Ejemplo de diferencia en coordenadas

Supón que estás en Madrid (aprox. 40.42° N, -3.70° E):

| Sistema | Coordenadas ejemplo  |
| ------- | -------------------- |
| ETRS89  | 40.416775, -3.703790 |
| WGS84   | 40.416768, -3.703799 |

Esto da una diferencia de:

* Aproximadamente **1 metro** en dirección noreste.
* En longitud y latitud, la diferencia puede ser del orden de 0.00001° a 0.00002° en Europa occidental (1° ≈ 111 km).

---

### 🧭 En resumen

* ✅ Usa **ETRS89** si estás trabajando en **cartografía oficial europea, topografía o SIG en Europa**.
* ✅ Usa **WGS84** si estás trabajando con **GPS, Google Earth, mapas web o datos globales**.
* ⚠️ Si necesitas convertir entre ellos, puedes usar `pyproj` en Python con los EPSG correspondientes (`4258` ↔ `4326`), aunque para muchas aplicaciones prácticas la diferencia es menor a 1 metro.

¿Quieres un ejemplo en Python para convertir entre ambos?

### Recuerda:

EPSG:25830 → coordenadas UTM zona 30N (metros).

EPSG:4326 → WGS84 (grados, lon/lat).

UTM X (Este) → Longitud
UTM Y (Norte) → Latitud

