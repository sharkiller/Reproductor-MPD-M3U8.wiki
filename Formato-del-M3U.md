# Reproductor de listas M3U
![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/fceeb2a4-ca08-44cb-8ff2-e64ea23ca614)
![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/97932264-affd-4d54-8806-56e45cdc6bde)

# Ejemplo con todas las opciones

```
#KODIPROP:inputstream.adaptive.file_type=mpd
#KODIPROP:inputstream.adaptive.url_filter=dominio1|dominio2.net
#KODIPROP:inputstream.adaptive.stream_headers=origin=https://videoplayer.com
#KODIPROP:inputstream.adaptive.stream_headers=referer=https://videoplayer.com/
#KODIPROP:inputstream.adaptive.stream_headers=user-agent=Mi UserAgent Personalizado/137.0
#KODIPROP:inputstream.adaptive.license_type=clearkey
#KODIPROP:inputstream.adaptive.license_key=0123456789abcdef0123456789abcdef:fedcba9876543210fedcba9876543210
#EXTVLCOPT:http-origin=https://videoplayer.com
#EXTVLCOPT:http-referrer=https://videoplayer.com/
#EXTINF:-1 tvg-logo="http://dominio1.com/logos/canal1.png" group-title="Noticias",Canal 1
https://dominio1.com/live/canal1/manifest.mpd
```

## #KODIPROP:inputstream.adaptive.file_type=
Cuando el enlace del video no termina en un formato reconocido, como por ejemplo `.php` o carece de extensión, es necesario asignar el formato correcto del contenido.
Valores admitidos: `mpd`, `m3u8`  

## #KODIPROP:inputstream.adaptive.url_filter=
RegEx del filtro de dominios al que se le aplicará los headers personalizados.
Explicado mas en detalle en [Parámetros de URL](https://github.com/sharkiller/Reproductor-MPD-M3U8/wiki/Par%C3%A1metros-de-URL#filtro-de-url).

## #KODIPROP:inputstream.adaptive.stream_headers=
Utilizado para listar los headers que uno desea modificar. Se puede usar múltiples veces para todos los headers necesarios.
Formato `{header}={valor}`

## #KODIPROP:inputstream.adaptive.license_type=
Valores admitidos: `clearkey`, `org.w3.clearkey`, `widevine` y `com.widevine.alpha`

## #KODIPROP:inputstream.adaptive.license_key=
### Para clearkey
Formatos admitidos:

`0123456789abcdef0123456789abcdef:fedcba9876543210fedcba9876543210`

`"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"`

`{"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"}`

`{"keys":[{"kty":"oct","k":"/ty6mHZUMhD+3LqYdlQyEA","kid":"ASNFZ4mrze8BI0VniavN7w"}],"type":"temporary"}`

`http://servidor-de-clearkey.com/canal1.php` > URL que devuelve cualquiera de los formatos anteriores. 

### Para widevine
Url del servidor de Widevine

## #EXTVLCOPT:http-origin/referrer
Solo como compatibilidad. Es preferible usar `#KODIPROP:inputstream.adaptive.stream_headers=`

## #EXTINF:-1
Información del canal.

### tvg-logo
URL del logo del canal para ser listado.

### group-title
Nombre del grupo del canal.

# Parámetro de URL &ordenar

Si en la URL de la lista .m3u está presente el parámetro `&ordenar` los canales se ordenarán en el siguiente orden:

Alfabéticamente por `group-title` y dentro de los mismos alfabéticamente por `nombre de canal`