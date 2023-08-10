# Clearkey

### Formato de parámetro: `&ck={cadena en base64}`

Ejemplo: `&ck=eyIwMTIzNDU2Nzg5YWJjZGVmMDEyMzQ1Njc4OWFiY2RlZiI6ImZlZGNiYTk4NzY1NDMyMTBmZWRjYmE5ODc2NTQzMjEwIn0=`

La cadena es un Base64 de un JSON que incluye kid y key `{"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"}`

# Servidor Widevine

### Formato de parámetro: `&wv={cadena en base64}`

Ejemplo: `&wv=aHR0cHM6Ly9taS1zZXJ2aWRvci5jb20vd2lkZXZpbmU=`

La cadena es un Base64 de la url del servidor de licencia widevine `https://mi-servidor.com/widevine`

# Headers personalizados

### Formato de parámetro: `&headers={cadena en Base64}`

Ejemplo: `&headers=eyJvcmlnaW4iOiJodHRwczovL215c2VydmVyLmNvbSIsInJlZmVyZXIiOiJodHRwczovL215c2VydmVyLmNvbS8ifQ==`

La cadena es un Base64 de la un JSON que incluye los header que se desean modificar `{"origin":"https://myserver.com","referer":"https://myserver.com/"}` 

Los headers más comunes a modificar son son `origin`, `referer`, `user-agent` o cualquier otro header que la URL del video necesite para reproducir.

# Filtro de URL

### Formato de parámetro: `&urlfilter={cadena en Base64}`

El filtro de URL se utiliza para filtrar a que `requests` se les tiene que modificar los headers. Esto es necesario de lo contrario se le aplicaría los headers custom a todos los request que hagamos en el navegador. 

**El filtro por defecto es el dominio del video que estamos tratando de reproducir.** Algunas veces esto no es suficiente porque el video redirige a otros dominios completamente diferentes y a estos no se les aplica los headers personalizados.

Por ejemplo el video `https://dominio1.com/manifest.mpd` redirige a `https://dominio2.net/video/manifest.mpd` al segundo dominio no se le aplicarían los headers personalizados. Por lo que si uno requiere que ambos dominios se le aplique la modificación de headers hay que usar este parámetro.

Ejemplo: `&urlfilter=ZG9taW5pbzEuY29tfGRvbWluaW8yLm5ldA==`

La cadena es un Base64 de un regex que valide los dominios `dominio1.com|dominio2.net` 

No necesariamente el regex tiene que validar el dominio completo, puede ser solo una parte del dominio o solo unos caracteres del mismo. Pero hay que tener cuidado de que el filtro no sea lo suficientemente específico y que se le termine aplicando los headers customs dominios que uno no desea. Como utilizar `www` o `video` como filtros.

# Título

### Formato de parámetro: `&title={cadena en texto}`

Ejemplo: `&title=Canal en vivo`