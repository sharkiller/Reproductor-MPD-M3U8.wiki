# 🔴 M3U list player
![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/fceeb2a4-ca08-44cb-8ff2-e64ea23ca614)
![image](https://github.com/sharkiller/Reproductor-MPD-M3U8/assets/712193/97932264-affd-4d54-8806-56e45cdc6bde)

# 🔴 Example with all options
## 🟡 Clearkey
```
#KODIPROP:inputstream.adaptive.license_type=clearkey
#KODIPROP:inputstream.adaptive.license_key=0123456789abcdef0123456789abcdef:fedcba9876543210fedcba9876543210
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1/manifest.mpd
```
## 🟡 Widevine
```
#KODIPROP:inputstream.adaptive.license_type=com.widevine.alpha
#KODIPROP:inputstream.adaptive.license_key=https://myserver.com/widevine
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1/manifest.mpd
```
## 🟡 Widevine with separate certificate
```
#KODIPROP:inputstream.adaptive.license_type=com.widevine.alpha
#KODIPROP:inputstream.adaptive.license_key=https://myserver.com/widevine
#KODIPROP:inputstream.adaptive.server_certificate=https://myserver.com/widevine/certificate
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1/manifest.mpd
```
## 🟡 Customized headers
```
#KODIPROP:inputstream.adaptive.stream_headers=origin=https://videoplayer.com
#KODIPROP:inputstream.adaptive.stream_headers=referer=https://videoplayer.com/
#KODIPROP:inputstream.adaptive.stream_headers=user-agent=Mi UserAgent Personalizado/137.0
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1/manifest.mpd
```
```
#EXTVLCOPT:http-origin=https://videoplayer.com
#EXTVLCOPT:http-referrer=https://videoplayer.com/
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1/manifest.mpd
```
## 🟡 Forzar formato del video
```
#KODIPROP:inputstream.adaptive.file_type=mpd
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1.php
```
## 🟡 Todas las opciones
```
#KODIPROP:inputstream.adaptive.stream_headers=origin=https://videoplayer.com
#KODIPROP:inputstream.adaptive.stream_headers=referer=https://videoplayer.com/
#KODIPROP:inputstream.adaptive.stream_headers=user-agent=My Custom UserAgent/137.0
#EXTVLCOPT:http-origin=https://videoplayer.com [OPTIONAL]
#EXTVLCOPT:http-referrer=https://videoplayer.com/ [OPTIONAL]
#EXTINF:-1 tvg-logo="https://domain1.com/logos/channel1.png" group-title="News",Channel 1
https://domain1.com/live/channel1/manifest.mpd
```

## 🟢 #KODIPROP:inputstream.adaptive.file_type=
When the video link does not end in a recognized format, such as `.php` or lacks an extension, it is necessary to assign the correct format of the content.  
Supported values: `mpd`, `m3u8`.  

## 🟢 #KODIPROP:inputstream.adaptive.stream_headers=
Used to list the headers you want to modify. Can be used multiple times for all headers needed.  
Format `{header}={value}`.

## 🟢 #KODIPROP:inputstream.adaptive.license_type=
Supported values: `clearkey`, `org.w3.clearkey`, `widevine` y `com.widevine.alpha`

## 🟢 #KODIPROP:inputstream.adaptive.license_key=
### 🔵 For Clearkey (`clearkey` y `org.w3.clearkey`)
Supported formats:

`0123456789abcdef0123456789abcdef:fedcba9876543210fedcba9876543210`

`"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"`
```JSON
{"0123456789abcdef0123456789abcdef":"fedcba9876543210fedcba9876543210"}
```
```JSON
{"keys":[{"kty":"oct","k":"/ty6mHZUMhD+3LqYdlQyEA","kid":"ASNFZ4mrze8BI0VniavN7w"}],"type":"temporary"}
```
Multiple keys are also supported:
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
URL that returns any of the above formats:

`https://servidor-de-clearkey.com/channel1.php`

If a valid format is not returned by the url then it make a `POST` to the same url with key ids data in [EME spec request format](https://w3c.github.io/encrypted-media/#clear-key-request-format):
```JSON
{"kids":[
    "ASNFZ4mrze8BI0VniavN7w",
    "/ty6mHZUMhD+3LqYdlQyEA"
],"type":"temporary"}
```
That need to respond with a valid [EME spec license format](https://w3c.github.io/encrypted-media/#clear-key-license-format):
```JSON
{"keys":[
    {"kty":"oct","k":"/ty6mHZUMhD+3LqYdlQyEA","kid":"ASNFZ4mrze8BI0VniavN7w"},
    {"kty":"oct","k":"ASNFZ4mrze8BI0VniavN7w","kid":"/ty6mHZUMhD+3LqYdlQyEA"}
],"type":"temporary"}
```
### 🔵 For Widevine (`widevine` y `com.widevine.alpha`)

Widevine server URL

Example: `#KODIPROP:inputstream.adaptive.license_key=https://myserver.com/widevine`

## 🟢 #KODIPROP:inputstream.adaptive.server_certificate=

If the Widevine server requires a separate URL to obtain the encryption certificate it can be configured with this line.

Example: `#KODIPROP:inputstream.adaptive.server_certificate=https://myserver.com/widevine/certificate`

## 🟢 #EXTVLCOPT:http-origin/referrer
For compatibility only. It is preferable to use `#KODIPROP:inputstream.adaptive.stream_headers=`

## 🟢 #EXTINF:-1
Channel information.

### 🔵 tvg-logo
URL of the channel logo to be used in the channel list.

### 🔵 group-title
Name of the channel group.

# 🔴 URL parameter &m3u-order

If the `&m3u-order` parameter is present in the `.m3u` list URL, the channels will be sorted in the following order:

Alphabetically by `group-title` and inside them alphabetically by `channel name`.