# ProyectImportSunat - Importación de Facturas desde Excel

Sistema para importar ventas desde Excel/CSV y generar facturas electrónicas consumiendo la API SUNAT (`post.php`).

## Requisitos

- PHP 7.4+
- XAMPP (o servidor con Apache + PHP)
- Proyecto **API_SUNAT_UNICO_CLIENTE** en `C:\xampp\htdocs\API_SUNAT_UNICO_CLIENTE`
- Documentación de plantilla: `API_SUNAT_UNICO_CLIENTE/PLANTILLA_EXCEL_FACTURACION.md`

## Instalación

1. **Dependencias npm** (jQuery, Bootstrap, etc.):
   ```bash
   cd C:\xampp\htdocs\ProyectImportSunat
   npm install
   ```

2. **PhpSpreadsheet** (para Excel):
   - Habilitar `extension=zip` y `extension=gd` en `php.ini`
   - `composer install`
   - **Alternativa**: exportar a CSV y subir el CSV

3. **Configurar empresa** en `config/ConfigEmpresa.php`:
   - RUC, razón social, domicilio fiscal
   - Serie factura (F001) y boleta (B001)

## Formato de la plantilla (Excel/CSV)

Una fila = un comprobante. Columnas en este orden:

| Columna | Obligatorio | Descripción | Ejemplo |
|---------|-------------|-------------|---------|
| FECHA_EMISION | Sí | Fecha DD/MM/YYYY | 25/10/2024 |
| HORA_EMISION | No | HH:MM:SS (vacío = 12:00:00) | 12:00:00 |
| TIPO_DOC | Sí | 01=Factura, 03=Boleta | 03 |
| TIPO_DOC_CLIENTE | Sí | DNI, RUC, CE | DNI |
| NUM_DOC_CLIENTE | Sí | Nº documento sin espacios | 43535445 |
| NOMBRE_CLIENTE | Sí | Razón social o nombres | JUAN PEREZ |
| DIRECCION_CLIENTE | Sí | Dirección (mínimo ciudad) | LIMA - PERÚ |
| DESCRIPCION | Sí | Descripción producto/servicio | Servicio USDT... |
| CANTIDAD | Sí | Cantidad del ítem | 1 |
| MONTO_TOTAL | Sí | Monto total con IGV | 500 |
| CODIGO_PRODUCTO | No | Código interno (default 00001) | 00001 |
| CODIGO_SUNAT | No | Catálogo 25 (default 01010101) | 01010101 |
| TIPO_IGV | No | 10=Gravado, 20=Exonerado, 30=Inafecto (default 10) | 10 |
| MONEDA | Sí | SOL, PEN, DOLAR, USD | SOL |
| FORMA_PAGO | Sí | 1 o CONTADO, 2 o CREDITO | 1 |
| NOTA | No | Observaciones | Operación realizada... |

- **MONTO_TOTAL**: el usuario ingresa el monto total (con IGV). El sistema calcula base imponible e IGV (18% si TIPO_IGV=10).
- **SERIE y NÚMERO**: no van en el Excel; se generan al crear cada comprobante.
- **TIPO_DOC**: 01=Factura, 03=Boleta (también BOL/FAC). Si se deja vacío, se infiere (RUC→01, DNI/CE→03).

Archivo de plantilla: `plantilla/RegistroVenta_plantilla.xlsx` (también se acepta .csv al subir).

## Uso

1. Descargar la plantilla oficial desde la pantalla de importación.
2. Completar las filas (una por comprobante).
3. Guardar como CSV (UTF-8) o Excel (.xlsx).
4. En `http://localhost/ProyectImportSunat/` → Importar → subir archivo → "Importar y Generar Facturas".
5. Revisar resultados en pantalla.

## Estructura del proyecto

```
ProyectImportSunat/
├── config/
│   ├── Enrutamiento.php
│   └── ConfigEmpresa.php
├── helpers/
│   └── NumeracionHelper.php
├── plantilla/
│   └── RegistroVenta_plantilla.xlsx
├── views/importar/index.php
├── process_import.php
├── index.php
├── composer.json
└── package.json
```

## API consumida

- **URL**: `http://localhost/API_SUNAT_UNICO_CLIENTE/post.php`
- **Método**: POST
- **Body**: JSON con `empresa`, `cliente`, `venta`, `items`, `cuotas`, `guias_adjuntas` (ver `ejemplo_post.json` en la API)
# subircomprobantes_sunat
