# Uso de la API de FileBeam

La **API de FileBeam** permite subir archivos de forma rápida y sencilla, devolviendo una URL pública para su descarga. Está diseñada para ser fácil de integrar en cualquier proyecto.


## Endpoint base

```
https://api.filebeam.xyz/
```


## Tipo de petición

* **Método:** `POST`
* **Content-Type:** `multipart/form-data`

La API únicamente acepta solicitudes `POST` utilizando el formato `multipart/form-data`, ideal para la subida de archivos.


## Parámetros soportados

* **`file`** *(File · obligatorio)*
  Archivo a subir mediante `multipart/form-data`.
  **Tamaño máximo:** 200 MB.

* **`time`** *(String · opcional)*
  Define el tiempo de expiración del archivo para subidas temporales.
  **Tamaño máximo permitido:** 1 GB.

> [!NOTE]
>
> * Si se envía el parámetro `time`, el archivo será tratado como **temporal** SOLO SI LOS VALORES SON VÁLIDOS, de lo contrario la petición se cancelará.
> * Si no se envía `time`, se asume una subida estándar con límite de 200 MB.


## Valores permitidos para `time`

Los siguientes valores determinan cuánto tiempo estará disponible el archivo:

* `5m`  → 5 minutos
* `30m` → 30 minutos
* `1h`  → 1 hora
* `6h`  → 6 horas
* `12h` → 12 horas
* `24h` → 24 horas


## Respuesta de la API

Si la subida es exitosa, la API devolverá una **URL pública** desde donde se podrá acceder al archivo.

### Ejemplo de respuesta

```
https://files.filebeam.xyz/i5m7Oi.jpg
```

Esta URL es accesible desde cualquier navegador mientras el archivo esté disponible.


## Ejemplo de uso con `curl`

```bash
curl -X POST https://api.filebeam.xyz/ \
  -F "file=@/ruta/al/archivo.jpg"
```

### Subida de archivo temporal

```bash
curl -X POST https://api.filebeam.xyz/ \
  -F "file=@/ruta/al/archivo.zip" \
  -F "time=1h"
```


## Consideraciones finales

* No se requiere autenticación por el momento, en caso de que la autenticación se implemente, por defecto no pedirá tokens de autenticación haciendo que la subida sea anónima.
* Ideal para integraciones rápidas, bots, scripts y herramientas públicas.
* La API no tiene ninguna restricción técnica (ej. rate limit), por lo que confiamos en que le darás un uso adecuado y justo al servicio.
* Asegúrate de respetar los límites de tamaño para evitar errores.
