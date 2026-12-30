# Fenix-TV
Pagina Oficial: https://dish-labs.online/fenix-tv/
<br>
<img width="100" height="100" alt="LOGO_FENIX_TV" src="https://github.com/user-attachments/assets/417c9553-2b9e-4436-a78d-7742a112adea" /> FENIX - TV
<br>
Fenix-TV es un cliente alternativo para servidores Jellyfin. Combina una interfaz minimalista y de estética limpia con nuevas funciones enfocadas en la comodidad y el rendimiento del usuario, desarrollado desde cero para ofrecer una experiencia fluida
<img width="1080" height="565" alt="Fenix-Dishadow" src="https://github.com/user-attachments/assets/09d0bfc1-9b1d-48fe-9c3a-e5b30f2254b1" />

> Necesitas acceso a un servidor Jellyfin y una cuenta. FENIX-TV no incluye contenido ni suscripciones.

## Plataformas compatibles
<img width="auto" height="400" alt="Fenix-TV-Android" src="https://github.com/user-attachments/assets/77c163e4-104e-4db6-8265-b2da362a64dd" />
<img width="auto" height="400" alt="Fenix-TV-Android_2" src="https://github.com/user-attachments/assets/a8e541c6-54d5-4114-9986-0ad932a9a305" />
<img width="auto" height="400" alt="Fenix-TV-Android_3" src="https://github.com/user-attachments/assets/a9125f6c-1112-4723-bd3a-00866d292ec8" />
<img width="auto" height="400" alt="Fenix-TV-Android_4" src="https://github.com/user-attachments/assets/a5fdcccb-fe31-48d4-ab92-20ca322103bb" />
<img width="auto" height="400" alt="Fenix-TV-Android_5" src="https://github.com/user-attachments/assets/f0aee237-62cd-4d4d-9763-ec57be94a8cc" />
<img width="auto" height="400" alt="Fenix-TV-Android_6" src="https://github.com/user-attachments/assets/f5eae316-b368-4b92-b88b-6af3cf0a449b" />


| Plataforma | Dispositivos | Instalador |
| --- | --- | --- |
| Android | Teléfonos y tabletas ARM de 32 y 64 bits | APK |
| Android TV | Televisores y TV Box ARM de 32 y 64 bits | APK para TV |
| Windows | Equipos x64 | ZIP |
| Linux | Equipos x64 | ZIP |

## Requisitos para que Fenix-TV funcione perfectamente con tu servidor jellyfin
### Complementos en jellyfin

- AniDB
- AniList
- InPlayerEpisodePreview
- Intro Skipper
- OMDb
- TMDb
### Estructura dentro de Jellyfin

- Carpeta de Peliculas
- Carpeta de Series
- Carpeta de Animes

## Funciones principales

### Biblioteca y búsqueda

- Explora películas, series y anime de tu servidor Jellyfin.
- Busca títulos y filtra por género o año de estreno.
- Ordena por nombre, duración, calificación, estreno o fecha de incorporación.
- Consulta sinopsis, reparto, temporadas, episodios y títulos similares.
- Accede a tus favoritos y retoma una película o serie desde **Continuar viendo**.

### Reproducción

- Elige entre las pistas de audio y subtítulos disponibles.
- Ajusta la velocidad de reproducción y activa la reproducción automática del siguiente episodio.
- Salta la introducción cuando Jellyfin proporciona las marcas de inicio y fin.
- Usa el minirreproductor flotante en Windows y Linux o la ventana flotante en dispositivos Android compatibles.
- En escritorio, usa el reproductor integrado con MPV, navega por capítulos y avanza fotograma a fotograma. Pulsa **F1** para consultar los atajos.

### Descargas y modo sin conexión

- Descarga películas y episodios en calidad original o elige una resolución máxima de 360p, 480p, 720p o 1080p.
- Pausa, reanuda y administra las descargas de cada perfil.
- Limita el espacio destinado a videos, imágenes y datos del catálogo.
- En Android y Android TV, descarga en segundo plano y consulta el progreso desde las notificaciones.
- Reproduce tus descargas sin Internet con una sesión vigente. Al recuperar la conexión, la app sincroniza tu progreso con Jellyfin.

El servidor debe permitir las descargas para tu perfil. La conversión de video depende del servidor y de las herramientas disponibles en el dispositivo.

### Transmisión y control remoto

- Envía videos en línea o descargados desde Android a un televisor compatible con Google Cast, DLNA o el receptor de FENIX-TV.
- Detecta televisores en la red local o introduce la dirección IP del receptor de FENIX-TV y confirma su PIN de seis cifras.
- Usa el celular como mando de FENIX-TV en Android TV y navega con gestos o con una cruceta virtual.

### Perfiles y avisos

- Cambia de perfil o de servidor Jellyfin.
- Inicia sesión con un código de seis cifras autorizado desde otro dispositivo.
- Recibe avisos de nuevos episodios de series favoritas, vistas o en seguimiento mientras la app está activa.

### Actualizaciones

- Busca nuevas versiones desde **Perfil → Ajustes → Actualizaciones** o activa las actualizaciones automáticas.
- La app verifica la firma Ed25519 del manifiesto y comprueba el tamaño y la suma SHA-256 del paquete antes de instalarlo.
