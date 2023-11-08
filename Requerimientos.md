# CONTPAQi Comercial Premium
* Tener instalado el sistema de [CONTPAQi Comercial Premium](https://www.contpaqi.com/comercial)
* Version 9.0.1 SP 1

El sincronizador está probado para funcionar con la version especificada. Es probable que funcione con versiones anteriores de CONTPAQi Comercial pero no está garantizado, todo depende de si cambio o no el esquema de las bases de datos o el SDK entre las versiones.

# .NET Runtime
* .NET Desktop Runtime (x86) >= 7.0.0 - Este es un requerimiento del sincronizador.

Puedes descargar el .NET Runtime en [Download .NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0).

# SQL Server
* Instancia de [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads). Normalmente cuando se instala el sistema de CONTPAQi Comercial Premium o algún otro sistema de CONTPAQi estos generan una instancia de SQL con el nombre `[Servidor]\COMPAC`

# Preguntas Frecuentes

<details><summary>¿Se necesita ejecutar el sincronizador en el servidor de CONTPAQI o puede instalarse en una terminal?</summary>
<p>

No es un requerimiento que se instale y se ejecute el sincronizador en el servidor de CONTPAQi. El sincronizador puede instalarse en otra terminal o servidor, siempre y cuando este se encuentre en la misma red y tenga acceso al servidor de SQL.

Es necesario que la terminal tenga instalado el sistema de CONTPAQi Comercial Premium. Como resumen, si el sistema de CONTPAQi Comercial Premium funciona en la terminal, el sincronizador también debe funcionar.

</p>
</details>