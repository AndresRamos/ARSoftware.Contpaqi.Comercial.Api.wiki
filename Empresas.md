# Modelo

## `Empresa`

### Propiedades
#### `nombre`
- **tipo**: string
- **descripcion**: Nombre de la empresa
#### `rfc`
- **tipo**: string
- **descripcion**: RFC de la empresa
#### `ruta`
- **tipo**: string
- **descripcion**: Ruta de la empresa
#### `baseDatos`
- **tipo**: string
- **descripcion**: Nombre de la base de datos de la empresa
#### `guidAdd`
- **tipo**: string
- **descripcion**: GUID del ADD de la empresa
#### `datosExtra`
- **tipo**: dictionary
- **descripcion**: Datos extra de la empresa

### Ejemplo
```json
{
  "nombre": "Empresa de prueba",
  "rfc": "XAXX010101000",
  "ruta": "C:\\Compac\\Empresas\\adPRUEBAS_COMERCIAL",
  "baseDatos": "adPRUEBAS_COMERCIAL",
  "guidAdd": "7e07b968-c30d-4809-b059-e809e4ef64e1",
  "datosExtra": {
    "CIDEMPRESA": "1",
    "CNOMBREEMPRESA": "Empresa de prueba",
    "CRFCEMPRESA": "XAXX010101000"
  }
}
```

# Solicitudes

## Buscar Empresas

### ContpaqiRequest

#### `$Type`
- **tipo**: string
- **valor**: `BuscarEmpresasRequest`

#### `Model`
El modelo de la solicitud es un objecto vacío.

#### `Options`
##### `cargarDatosExtra`
- **tipo**: boolean
- **descripcon**: Indica si se deben cargar los datos extra de las empresas

#### Ejemplo
```json
{
  "$type": "BuscarEmpresasRequest",
  "model": {},
  "options": {
    "cargarDatosExtra": false
  }
}
```

### ContpaqiResponse

#### `$Type`
- **tipo**: string
- **valor**: `BuscarEmpresasResponse`

#### `Model`
##### `numeroRegistros`
- **tipo**: int
- **descripcion** - Número de registros encontrados
##### `empresas`
- **tipo**: array de [Empresas](#empresa)
- **descripcion** - Empresas encontradas

#### Ejemplo
```json
{
  "$type": "BuscarEmpresasResponse",
  "model": {
    "numeroRegistros": 1,
    "empresas": [
      {
        "nombre": "Empresa de prueba",
        "rfc": "XAXX010101000",
        "ruta": "C:\\Compac\\Empresas\\adPRUEBAS_COMERCIAL",
        "baseDatos": "adPRUEBAS_COMERCIAL",
        "guidAdd": "7e07b968-c30d-4809-b059-e809e4ef64e1",
        "datosExtra": {
          "CIDEMPRESA": "1",
          "CNOMBREEMPRESA": "Empresa de prueba",
          "CRFCEMPRESA": "XAXX010101000"
        }
      }
    ]
  }
}
```