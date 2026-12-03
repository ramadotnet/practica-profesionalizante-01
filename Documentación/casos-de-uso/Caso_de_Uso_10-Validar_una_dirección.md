**Caso de uso:** Validar una dirección

_Actor_: Visitante (actor primario)  
_Actor secundario_: Google Maps

_Precondición_: Ninguna.

_Camino básico_

1. El visitante envía dirección, ciudad, provincia y país (`POST /ubicaciones/maps`).
2. El sistema solicita a Google Maps la validación de la dirección.
3. Google Maps devuelve la dirección normalizada.
4. El sistema responde con código 200 y la dirección normalizada, con su código postal.

_Caminos alternativos_

- 3.a Google Maps no puede determinar calle, número, ciudad, provincia y país.
    - 3.a.1 El sistema responde con código 400 e indica el motivo.
    - 3.a.2 Vuelve al paso 1.

_Escenario de éxito_

El visitante obtiene la dirección normalizada.

_Escenario de fracaso_

La dirección ingresada no puede ser reconocida.
