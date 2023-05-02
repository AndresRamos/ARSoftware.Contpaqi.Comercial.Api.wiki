# General
Esta solución está conformada de dos servicios: un Web API y un Sync. 

El Web Api es un servicio web en la nube a donde se mandan las solicitudes. El Sync es el sincronizador es un servicio local que procesa en CONTPAQi Comercial las solicitudes enviadas a la API.

## Flujo De Trabajo
1. Tu envías una solicitud a la API en `[POST] /api/Requests`
1. La API crea tu solicitud en la base de datos y la agrega en una cola
1. La API te retorna tu solicitud con un `Id` y `Status: "Pending"`
1. El Sync manda a buscar las solicitudes pendientes por procesar
1. El Sync procesa tu solicitud en CONTPAQi Comercial
1. El Sync envía el resultado de tu solicitud a la API
1. La API asocia el resultado a la solicitud
1. Deberas consultar el estatus y respuesta de la solicitud por `Id` en `[GET] /api/Requests/{id}`
    1. Si el `status` de la solicitud es `Pending` la solicitud no ah sido procesada en Comercial
    1. Si el `status` de la solicitud es `Processed` la solicitud ya fue procesada en Comercial

# Web API

El Web API es el servicio web a donde enviaras tus solicitudes. Esta diseñada principalmente para trabajar con dos modelos: `ApiRequest` y `ApiResponse` cada uno con sus Endpoints diferentes.

## Solicitudes

### Headers

Cuando envias una solicitud HTTP a la API debes agrear los siguientes `Headers`:

- `Ocp-Apim-Subscription-Key` - La llave o licencia de la suscripción al servicio web. Si no agregas el header la API te regresara un `Status: 400 BadRequest` y el mensaje de error `"The ApimSubscriptionKey field is required."`
- `x-Empresa-Rfc` - El RFC de la empresa de Comercial en la cual se va a procesar la solicitud.

```json
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "traceId": "00-23d4487dfe6fcd2693f0186d3147d602-9fd00de353ab0257-00",
    "errors": {
        "Ocp-Apim-Subscription-Key": [
            "The ApimSubscriptionKey field is required."
        ]
    }
}
```

### API Request

La API trabaja con la estructura `ApiRequest`. Hay diferentes tipos de `ApiRequest` pero todas tienen la misma estructura y se diferencian por el tipo de `ContpaqiRequest`.

Estructura JSON de una solicitud de tipo `BuscarEmpresasRequest`:
```json
{
    "id": "8ff41bb6-b5fb-4e82-7e3b-08db41a48abd",
    "subscriptionKey": "00000000000000000000000000000000",
    "empresaRfc": "URE180429TM6",
    "dateCreated": "2023-04-20T08:38:35.3890297-05:00",
    "contpaqiRequestType": "BuscarEmpresasRequest",
    "contpaqiRequest": {
        "$type": "BuscarEmpresasRequest",
        "model": {},
        "options": {
            "cargarDatosExtra": false
        }
    },
    "status": "Processed",
    "response": {}
}
```

Estructura JSON de una solicitud de tipo `CrearProductoRequest`:
```json
{
    "id": "f0a3610f-91e1-4177-c671-08db41b1b8ee",
    "subscriptionKey": "00000000000000000000000000000000",
    "empresaRfc": "URE180429TM6",
    "dateCreated": "2023-04-20T10:44:40.9005279-05:00",
    "contpaqiRequestType": "CrearProductoRequest",
    "contpaqiRequest": {
        "$type": "CrearProductoRequest",
        "model": {
            "producto": {
                "tipo": "Producto",
                "codigo": "PROD001",
                "nombre": "Producto 1",
                "claveSat": "43231500",
                "datosExtra": {
                    "CFECHAALTAPRODUCTO": "04/20/2023",
                    "CNOMBREPRODUCTO": "Producto 1",
                    "CCLAVESAT": "43231500",
                    "CTEXTOEXTRA1": "Texto Extra"
                }
            }
        },
        "options": {
            "cargarDatosExtra": false
        }
    },
    "status": "Pending",
    "response": null
}
```


* **`id`** - El identificador de la solicitud.
* **`subscriptionKey`** - La llave o licencia de la suscripción al servicio.
* **`empresaRfc`** - El RFC de la empresa asociada a la solicitud.
* **`dateCreated`** - Fecha de creación de la solicitud.
* **`status`** - El estatus de la solicitud. `Pending` si la solicitud está pendiente por ser procesada o `Processed` si la solicitud ya fue procesada por el sincronizador.
* **`contpaqiRequestType`** - Tipo de la solicitud CONTPAQi
* **`contpaqiRequest`** - Solicitud CONTPAQi
* **`response`** - Resultado de la solicitud.

### CONTPAQI Request
Cuando enviamos una solicitud a la API no es necesario enviar toda la estructura de `ApiRequest`. Solamente debemos enviar la estructura de JSON de una `ContpaqiRequest`.

Todas las `ContpaqiRequest` tiene la misma estructura y se diferencian por  `"$type"`, `model`, `options`

* **`"$type"`** - El tipo de solicitud. E.g. `CrearFacturaRequest` para crear una factura o `CrearProductoRequest` para crear un producto.
* **`model`** - Modelo de la solicitud. Cada tipo de solicitud tiene un modelo asociado, aun si el modelo es un objecto vacío. Por ejemplo, la solicitud  `CrearFacturaRequest` tiene el modelo `CrearFacturaRequestModel`.
* **`options`** - Opciones de la solicitud. Cada tipo de solicitud tiene opciones, aun si las opciones son un modelo vacío. Por ejemplo, la solicitud  `CrearFacturaRequest` tiene las opciones `CrearFacturaRequestOptions`.

**El campo `"$type"` debe ser el primer campo del JSON siempre y lleva el simbolo `$`.**

Las estructuras de `model` y `options` pueden tener campos que son opcionales o con valores ya predeterminados. Puedes omitir estos campos de la estructura JSON al enviar tu solicitud a la API. Asi puedes crear un JSON mas claro y leibe si asi lo deseas.

La API al serializar tu JSON asignara valores predeterminados a los campos que no incluiste.

Por ejemplo:

```json
{
    "$type": "CrearDocumentoRequest",
    "model": {
        "documento": {
            "concepto": {
                "codigo": "400", // Solo se asgino el codigo que es obligatorio y se omite la estrucutra completa del concepto
            },
            "serie": "", // Valor predeterminado. Se puede remover este campo si si se va a buscar el consecutivo
            "folio": 0, // Valor predeterminado. Se puede remover este campo si si se va a buscar el consecutivo
            "cliente": {
                "codigo": "CTE001" // Solo se asgino el codigo y y se omite la estrucutra del cliente
            },
        }
    },
    "options": {
        // Podemos remover las opciones con valor predeterminado y solo agregar las que queremos modificar
        "usarFechaDelDia": true,
        "buscarSiguienteFolio": true,
        "crearCatalogos": false
    },
}
```

### Convención De Nombramiento

Como podras darte cuenta la convención de nombramiento para:
* Tipos de solicitud es = [tipo de solicitud] + Request e.g., `CrearFacturaRequestModel`
* Modelos de solicitud es = [tipo de solicitud] + Request + Model e.g., `CrearFacturaRequestModel`
* Opciones de solicitud = [tipo de solicitud] + Request + Options e.g., `CrearFacturaRequestOptions`

## Respuestas

### Body

```json
{
    "id": "8ff41bb6-b5fb-4e82-7e3b-08db41a48abd",
    "dateCreated": "2023-04-20T08:58:50.0742764-05:00",
    "isSuccess": true,
    "contpaqiResponseType": "BuscarEmpresasResponse",
    "contpaqiResponse": {
        "$type": "BuscarEmpresasResponse",
        "model": {
            "numeroRegistros": 2,
            "empresas": [
                {
                    "nombre": "PRUEBAS COMERCIAL",
                    "rfc": "AAA010101AAA",
                    "ruta": "C:\\Compac\\Empresas\\adPRUEBAS_COMERCIAL",
                    "baseDatos": "adPRUEBAS_COMERCIAL",
                    "guidAdd": "7e07b968-c30d-4809-b059-e809e4ef64e1",
                    "datosExtra": {}
                },
                {
                    "nombre": "UNIVERSIDAD ROBOTICA ESPAÑOLA SA DE CV",
                    "rfc": "URE180429TM6",
                    "ruta": "C:\\Compac\\Empresas\\adUNIVERSIDAD_ROBOTICA",
                    "baseDatos": "adUNIVERSIDAD_ROBOTICA",
                    "guidAdd": "25a6398c-be63-482f-ad11-0460e5cf21cd",
                    "datosExtra": {}
                }
            ]
        }
    },
    "errorMessage": "",
    "executionTime": 69
}
```

* **`id`** - El identificador de la respuesta. Es el mismo que la solicitud.
* **`dateCreated`** - Fecha de creacion de la respuesta.
* **`errorMessage`** - Mensaje de error cuando la solicito se proceso con errores.
* **`isSuccess`** - Valor si la solicitud se proceso exitosamente o no. `true` si se proceso exitosamente. `false` si hubo algun error. 
* **`contpaqiResponseType`** - Tipo de respuesta CONTPAQi
* **`contpaqiResponse`** - Respuesta CONTPAQi
* **`executionTime`** - Tiempo de ejecucion de la solicitud en el sincronizador.

### CONTPAQI Response
Cuando se procesa una solicitud se crea un `ApiResponse` con el `contpaqiResponse` del tipo rlacionado al `contpaqiRequest` de la solicitud. Todas las respuestas tienen la misma estructura y se diferencian por el dato `model`. Por ejemplo, la respuesta para el `contpaqiResponse` de tipo `CrearFacturaResponse` tiene el modelo `CrearFacturaResponseModel`.

### Convención De Nombramiento

Como podrán darse cuenta la convención de nombramiento para:
* Respuestas de solicitud es = [tipo de solicitud] + Response e.g., `CrearFacturaResponse`
* Modelos de respuestas de solicitud = [tipo de solicitud] + Response + Model e.g., `CrearFacturaResponseModel`

# Sync

El sincronizador es el servicio local que procesa las solicitudes en CONTPAQi Comercial. 

El sincronizador periodicamente va y busca las solicitudes pendientes por procesar y las procesa en Comercial. Una vez procesada la solicitud envia la respuesta a la API y repite el proceso.

Flujo de trabajo:
1. Inicializar el proceso
1. Iniciar conexion con CONTPAQi Comercial
1. Abrir empresa de trabajo
1. Iniciar loop
1. Buscar solicitudes pendientes por procesar
1. Procesar solicitud
1. Enviar la respuesta de la solicitud a la API
1. Esperar tiempo de espera entre llamadas
1. Si es hora de apagarse terminar loop
1. Ir a paso 5
1. Cerrar conexion con CONTPAQi Comercial 
1. Terminar proceso