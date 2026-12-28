# Serch Mic Client — movido a SerchTube-PC

Este proyecto forma parte ahora de **[SerchTube-PC](https://github.com/blooderscrew1-alt/SerchTube-PC)**, que reúne el servidor/reproductor del PC y la app satélite Android en un solo repositorio.

- Código de la app Android: carpeta [`mic-client/`](https://github.com/blooderscrew1-alt/SerchTube-PC/tree/main/mic-client)
- APK listo para instalar: [`public/SerchMicClient.apk`](https://github.com/blooderscrew1-alt/SerchTube-PC/raw/main/public/SerchMicClient.apk)
- Documentación de instalación y del modo **Micrófono directo**: [README de SerchTube-PC](https://github.com/blooderscrew1-alt/SerchTube-PC#micrófono-directo-desde-el-móvil-satélite-android)

Cambios importantes respecto a este repositorio:

- La app ahora puede funcionar como **micrófono inalámbrico del PC**: al detectar la palabra clave envía audio PCM al PC, que lo publica como un micrófono más mediante VB-Cable (`CABLE Output`).
- Se retiró el **optimizador de voz Gemini AI**; la app ya no usa Firebase ni claves de Gemini.

Este repositorio queda como referencia histórica; las versiones nuevas se publican solo en SerchTube-PC.
