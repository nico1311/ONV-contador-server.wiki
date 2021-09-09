## Registrar un evento

Para registrar un evento (entrada o salida) se debe realizar una solicitud de tipo `POST` a la siguiente URL:

`http://ip-servidor:8000/sucursales/{id}/eventos/hw`

La solicitud debe contener lo siguiente:

* Encabezado (header) `Content-Type` con un valor de `application/json`.

* Encabezado (header) `X-Api-Key`: El mismo valor colocado en la [variable de entorno](https://github.com/nico1311/ONV-contador-server/blob/master/.env.example#L4) `HW_SECRET`. Esto se utiliza para que solo dispositivos autorizados puedan registrar eventos.

* El cuerpo (body) de la solicitud: `{"tipo": 1}` o `{"tipo": 2}`, para registrar una entrada o salida respectivamente.

## Obtener la capacidad actual

Para obtener la capacidad actual de una sucursal específica, realizar un `GET` a:

`http://ip-servidor:8000/sucursales/{id}/capacidad`

Esta URL devuelve los siguientes datos, que pueden utilizarse para mostrar en la pantalla:

```
{
    "sucursal": 1,
    "capacidad": 20,
    "ocupacion_actual": 2
}
```
