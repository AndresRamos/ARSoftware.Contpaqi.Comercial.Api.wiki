# Postman

[Postman](https://www.postman.com/) es una herramienta muy popular usada para el desarrollo y documentacion de APIs. Postman nos proporciona una interfaz gráfica de usuario fácil de usar para enviar solicitudes HTTP e inspeccionar las respuestas de las API. Te recomiendo usar Postman para probar las diferentes solicitudes disponibles.

En este repositorio podrás encontrar ejemplos en JSON de las diferentes [CONTPAQi Requests](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial.Api/tree/master/docs/Requests) disponibles. Puedes usar estos ejemplos como referencia para crear tus porpias solicitudes y enviarlas a la API utilizando Postman.
 
Tambien eh puesto a tu disposicion la Collection [CONTPAQi Comercial API.postman_collection.json](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial.Api/blob/master/docs/CONTPAQi%20Comercial%20API.postman_collection.json) que ya tienen definidas todas las solicitudes disponibles. Puedes descargar este archivo e importarlo directamente en Postman para empezar a hacer tus pruebas.

## Importar Collection
1. Descarga el archivo [CONTPAQi Comercial API.postman_collection.json](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial.Api/blob/master/docs/CONTPAQi%20Comercial%20API.postman_collection.json)
1. Abre Postman
1. En la barra de la izquierda busca y da click en Collections
1. Busca el boton "Import"
1. Busca el archivo que descargarste previamente
1. Ve a Collections y busca la coleccion "CONTPAQi Comercial API"

## Configurar la Collection
1. Abre postman
1. En Collections busca y selecciona CONTPAQi Comercial API
1. En las pestanas busca y selecciona Variables
1. En las variables busca la variable `subscriptionKey` y asigna tu licencia de uso
1. En las variables busca la variable `empresaRfc` y asigna el RFC de la empresa que se asociara a tus solicitudes

## Enviar Una Solicitud
1. Abre Postman
1. En Collections busca CONTPAQi Comercial API
1. Busca y selecciona una solicitud
1. Modifica las pestañas Params y Body asignando los valores correctos
1. Envia la solicitud dandole click en Send
1. Inspecciona el resultado de la solicitud en Response