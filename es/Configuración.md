# 🔴 Opciones del Reproductor

### 🟢 Reproducir enlaces automáticamente
Activar o desactivar la reproducción automática de enlaces .mdp / .m3u8 / .m3u

### 🟢 Detectar streams de baja latencia
Activar o desactivar la reproducción de streams en vivo con bajo delay.

### 🟢 Lenguaje predeterminado de audio
Elegir el idioma del canal de audio predeterminado. Esta función depende de que los canales tengan correctamente catalogado el idioma de la pista de audio.

# 🔴 Formato de servidores Widevine personalizados

![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/29626af5-b03a-4897-a769-2b10e66bb66f)

```
domain1.com>https://example1.com/widevine
domain2.com>https://example2.com/widevine
```
El formato consta de un RegEx y un servidor de Widevine separados por el caracter `>`  
`[RexEx]>[Servidor Widevine]`  

El `RegEx` se utiliza para filtrar la aplicación del servidor Widevine personalizado.  

### 🔵 Ejemplo

Teniendo una URL de video como la siguiente:  
`https://video.server64.akamaized.com/testdevideo/manifest.mpd`  

Uno puede crear un RegEx como el siguiente para validar la URL:  
`server[\d]+\.akamaized\.com.*\.mpd`  

Fácilmente, se puede ver si es un RegEx correcto con webs de validaciones de RegEx como el siguiente:  
https://regex101.com/r/ygqIaw/1  

_El reproductor ya valida el RegEx sin distinguir minúsculas o mayúsculas por lo que no es necesario agregar caracteres extras._

Ya teniendo el RegEx personalizado y la URL del servidor de Widevine solo hay que juntarlos en una sola línea y separados por el caracter `>`  
`server[\d]+\.akamaized\.com.*\.mpd>https://servidorparaakamaized.com/de/widevine`  


***


# 🔴 Formato de la lista de ClearKeys personalizadas

![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/25d03b0f-f08b-4bbe-be69-be990f02b0d7)

El formato es simple. Es un Objeto JSON con infinitas entradas ClearKey de `"key_id":"key"`  

### 🔵 Ejemplo

```JSON
{
	"11223344556677889900aabbccddeeff":"11223344556677889900aabbccddeeff",
	"223344556677889900aabbccddeeff11":"223344556677889900aabbccddeeff11",
	"deadbeefdeadbeefdeadbeefdeadbeef":"18675309186753091867530918675309",
	"02030507011013017019023029031037":"03050701302303204201080425098033",
}
```
