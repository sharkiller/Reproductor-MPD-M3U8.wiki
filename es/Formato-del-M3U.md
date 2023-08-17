# 🔴 Reproductor de listas M3U
![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/fceeb2a4-ca08-44cb-8ff2-e64ea23ca614)
![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/97932264-affd-4d54-8806-56e45cdc6bde)

# 🔴 Ejemplo con todas las opciones
## 🟡 Clearkey
```
#KODIPROP:inputstream.adaptive.license_type=clearkey
#KODIPROP:inputstream.adaptive.license_key=0123456789abcdef0123456789abcdef:fedcba9876543210fedcba9876543210
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```
## 🟡 Widevine
```
#KODIPROP:inputstream.adaptive.license_type=com.widevine.alpha
#KODIPROP:inputstream.adaptive.license_key=https://miserver.com/widevine
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```
## 🟡 Widevine con certificado separado
```
#KODIPROP:inputstream.adaptive.license_type=com.widevine.alpha
#KODIPROP:inputstream.adaptive.license_key=https://miserver.com/widevine
#KODIPROP:inputstream.adaptive.server_certificate=https://miserver.com/widevine/certificate
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```
## 🟡 Headers personalizados
```
#KODIPROP:inputstream.adaptive.stream_headers=origin=https://videoplayer.com
#KODIPROP:inputstream.adaptive.stream_headers=referer=https://videoplayer.com/
#KODIPROP:inputstream.adaptive.stream_headers=user-agent=Mi UserAgent Personalizado/137.0
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```
```
#EXTVLCOPT:http-origin=https://videoplayer.com
#EXTVLCOPT:http-referrer=https://videoplayer.com/
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```
## 🟡 Forzar formato del video
```
#KODIPROP:inputstream.adaptive.file_type=mpd
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1.php
```
## 🟡 Todas las opciones
```
#KODIPROP:inputstream.adaptive.stream_headers=origin=https://videoplayer.com
#KODIPROP:inputstream.adaptive.stream_headers=referer=https://videoplayer.com/
#KODIPROP:inputstream.adaptive.stream_headers=user-agent=Mi UserAgent Personalizado/137.0
#EXTVLCOPT:http-origin=https://videoplayer.com [OPCIONAL]
#EXTVLCOPT:http-referrer=https://videoplayer.com/ [OPCIONAL]
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```

## 🟢 #KODIPROP:inputstream.adaptive.file_type=
Cuando el enlace del video no termina en un formato reconocido, como por ejemplo `.php` o carece de extensión, es necesario asignar el formato correcto del contenido.
Valores admitidos: `mpd`, `m3u8`  

## 🟢 #KODIPROP:inputstream.adaptive.stream_headers=
Utilizado para listar los headers que uno desea modificar. Se puede usar múltiples veces para todos los headers necesarios.
Formato `{header}={valor}`

## 🟢 #KODIPROP:inputstream.adaptive.license_type=
Valores admitidos: `clearkey`, `org.w3.clearkey`, `widevine` y `com.widevine.alpha`

## 🟢 #KODIPROP:inputstream.adaptive.license_key=
### 🔵 Para Clearkey (`clearkey` y `org.w3.clearkey`)
Formatos admitidos:

`0123456789abcdef0123456789abcdef:fedcba9876543210fedcba9876543210`

`"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"`
```JSON
{"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"}
```
```JSON
{"keys":[{"kty":"oct","k":"/ty6mHZUMhD+3LqYdlQyEA","kid":"ASNFZ4mrze8BI0VniavN7w"}],"type":"temporary"}
```
También se soporta keys múltiples:
```JSON
{
    "0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210", 
    "fedcba9876543210fedcba9876543210":"0123456789abcdef0123456789abcdef"
}
```
```JSON
{"keys":[
    {"kty":"oct","k":"/ty6mHZUMhD+3LqYdlQyEA","kid":"ASNFZ4mrze8BI0VniavN7w"},
    {"kty":"oct","k":"ASNFZ4mrze8BI0VniavN7w","kid":"/ty6mHZUMhD+3LqYdlQyEA"}
],"type":"temporary"}
```
URL que devuelve cualquiera de los formatos anteriores:

`http://servidor-de-clearkey.com/canal1.php`

Si la url no devuelve un formato válido, entonces se realiza un `POST` a la misma url con datos de key ids en [formato de petición de acuerdo especificación EME](https://w3c.github.io/encrypted-media/#clear-key-request-format):
```JSON
{"kids":[
    "ASNFZ4mrze8BI0VniavN7w",
    "/ty6mHZUMhD+3LqYdlQyEA"
],"type":"temporary"}
```
Que necesitan responder con un [formato de licencia de acuerdo especificación EME](https://w3c.github.io/encrypted-media/#clear-key-license-format) válido:
```JSON
{"keys":[
    {"kty":"oct","k":"/ty6mHZUMhD+3LqYdlQyEA","kid":"ASNFZ4mrze8BI0VniavN7w"},
    {"kty":"oct","k":"ASNFZ4mrze8BI0VniavN7w","kid":"/ty6mHZUMhD+3LqYdlQyEA"}
],"type":"temporary"}
```
### 🔵 Para Widevine (`widevine` y `com.widevine.alpha`)

URL del servidor de Widevine

Ejemplo: `#KODIPROP:inputstream.adaptive.license_key=https://miserver.com/widevine`

## 🟢 #KODIPROP:inputstream.adaptive.server_certificate=

Si el servidor de Widevine requiere una URL separada para obtener el certificado de encriptación se puede configurar con esta línea.

Ejemplo: `#KODIPROP:inputstream.adaptive.server_certificate=https://miserver.com/widevine/certificate`

## 🟢 #EXTVLCOPT:http-origin/referrer
Solo como compatibilidad. Es preferible usar `#KODIPROP:inputstream.adaptive.stream_headers=`

## 🟢 #EXTINF:-1
Información del canal.

### 🔵 tvg-logo
URL del logo del canal para ser listado.

### 🔵 group-title
Nombre del grupo del canal.

# 🔴 Parámetro de URL &ordenar

Si en la URL de la lista `.m3u` está presente el parámetro `&ordenar` los canales se ordenarán en el siguiente orden:

Alfabéticamente por `group-title` y dentro de los mismos alfabéticamente por `nombre de canal`