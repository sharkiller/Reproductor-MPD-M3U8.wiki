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