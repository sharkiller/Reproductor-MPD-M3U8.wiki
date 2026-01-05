# 🔴 Insertar el reproductor en tu web
Puede insertar el reproductor directo o IPTV en su página utilizando un iframe con un src con el enlace al reproductor de extensión completa y los parámetros correspondientes.

## 🟢 Comprobar si la extensión está instalada

Puede comprobar si la extensión está instalada con javascript y mostrar el iframe o pedir que se instale la extensión.  

El siguiente script es un ejemplo de cómo puede comprobar si la extensión está instalada o no. 

### NPM
https://www.npmjs.com/package/videoplayer-extension

```html
<!-- Usa unpkg, o puedes alojar el script en tu propio sitio. -->
<script src="https://unpkg.com/videoplayer-extension@latest/index.min.js"></script>

<script>
    (async () => {
        // Esto verifica que la extensión esta instalada y rellena las variables.
        const vp = await VideoPlayer.init();

        // Pregunta si la extensión se pudo encontrar
        if ( vp.isInstalled() ) {
            // Firefox: moz-extension://{RANDOM-UUID}/pages/player.html
            // Chrome: chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/pages/player.html
            let direct_player_url = vp.getDirectPlayer();

            // Firefox: moz-extension://{RANDOM-UUID}/iptv/player.html
            // Chrome: chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/iptv/player.html
            let iptv_player_url = vp.getIPTVPlayer();

            /**
             * Tu código si se encuentra la extensión.
             */
                    
            // Ejemplo
            const extension_url = new URL(direct_player_url);

            const media_url = new URL('https://livesim.dashif.org/livesim/chunkdur_1/ato_7/testpic4_8s/Manifest.mpd');
            media_url.searchParams.set('title', 'Ejemplo Stream Test');
            // Ejemplo HTTP Headers
            media_url.searchParams.set('headers', btoa(JSON.stringify({
                'User-Agent': 'VideoPlayer Extension',
                'referer': 'https://sharkiller.dev/videoplayer/',
            })));
            // Ejemplo ClearKey
            media_url.searchParams.set('ck', btoa(JSON.stringify({
                "11223344556677889900aabbccddeeff":"11223344556677889900aabbccddeeff",
                "223344556677889900aabbccddeeff11":"223344556677889900aabbccddeeff11",
                "3344556677889900aabbccddeeff1122":"3344556677889900aabbccddeeff1122"
            })));

            // O puedes asignar al hash la url completa de tu media
            extension_url.hash = media_url.href;

            const iframe = document.querySelector('iframe.example');
            iframe.setAttribute('src', extension_url.href);
            iframe.style.display = 'block';

        } else {
            // Devuelve https://sharkiller.dev/videoplayer/ para permitir a los usuarios instalar la extensión.
            let install_url = VideoPlayer.getInstallUrl();

            /**
             * Tu código si la extensión no se puede encontrar.
             */
            
            // Ejemplo
            const div = document.querySelector('div.install');
            div.innerHTML = `Instalá la extensión: <a href="${install_url}" target="_blank">${install_url}</a>`;
            div.style.display = 'block';
        }
    })();
</script>

<div class="install" style="display: none"></div>
<iframe class="example" allow="encrypted-media *; autoplay" width="1280" height="720" style="display: none"></iframe>
```
> [!IMPORTANT]  
> *Si la extensión está desactivada se detecta como desinstalada.*

## 🟢 Reproductor directo

Puedes generar un enlace directo adecuado utilizando el "Convertidor Clearkey" en la configuración de la extensión.

```html
<iframe allow="encrypted-media *; autoplay" src="chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/pages/player.html#{LINK GENERADO EN CONVERTIDOR CLEARKEY}" width="1280" height="720"></iframe>
```

### 🔵 Ejemplo
```html
<iframe allow="encrypted-media *; autoplay" src="chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/pages/player.html#https://dash.akamaized.net/akamai/bbb_30fps/bbb_30fps.mpd" width="1280" height="720"></iframe>
```

## 🟢 IPTV Player

Puede insertar el reproductor IPTV de extensión con la lista m3u al final.

```html
<iframe allow="encrypted-media *; autoplay" src="chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/iptv/player.html#{LINK A LA LISTA M3U}" width="1280" height="720"></iframe>
```

### 🔵 Ejemplo

Aquí un ejemplo con una lista de: https://github.com/iptv-org/iptv

```html
<iframe allow="encrypted-media *; autoplay" src="chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/iptv/player.html#https://iptv-org.github.io/iptv/categories/animation.m3u" width="1280" height="720"></iframe>
```
