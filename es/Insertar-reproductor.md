# 🔴 Insertar el reproductor en tu web
Puede insertar el reproductor directo o IPTV en su página utilizando un iframe con un src con el enlace al reproductor de extensión completa y los parámetros correspondientes.

## 🟢 Comprobar si la extensión está instalada

Puede comprobar si la extensión está instalada con javascript y mostrar el iframe o pedir que se instale la extensión.  

El siguiente script es un ejemplo de cómo puede comprobar si la extensión está instalada o no. 

```javascript
function isInstalled(installed, uninstalled){
    let img = document.createElement('img');
    img.onerror = uninstalled;
    img.onload = installed;
    img.src = 'chrome-extension://opmeopcambhfimffbomjgemehjkbbmji/play-on.png'
}
isInstalled(
    // Instalada
    () => {
        // Su código cuando se detecta que la extensión está instalada
        alert('installed');
    },
    // Desinstalada
    () => {
        // Su código cuando se detecta que la extensión está desinstalada
        alert('uninstalled');
    }
);
```
*Nota: si la extensión está desactivada se detecta como desinstalada.*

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
