<p align="center"><img src="imagenes/logo.png" width="160" alt="Logo de HE Convertir"></p>

<h1 align="center">HE Convertir — Manual de uso</h1>

<p align="center">Conversión y compresión por lotes de video, audio e imágenes · Windows · versión 0.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/heconvertir/raw/main/descargas/HE-Convertir-0.1.zip"><b>⬇ Descargar HE Convertir 0.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Convertir cambia el **formato** de tus archivos y los **hace más livianos**, muchos a la vez: videos para Moodle o WhatsApp, audios en MP3, fotos en JPG o WebP, y varias imágenes en un solo PDF. **Los originales nunca se modifican**: el resultado se guarda como un archivo nuevo. Es una alternativa libre a conversores en línea (que suben tus archivos a internet) y a programas como HandBrake o Format Factory.

![Interfaz de HE Convertir](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Convertir en 3 pasos](#2-convertir-en-3-pasos)
3. [Formatos disponibles](#3-formatos-disponibles)
4. [Opciones](#4-opciones)
5. [Destino y nombres](#5-destino-y-nombres)
6. [Recetas útiles](#6-recetas-útiles)
7. [Atajos de teclado](#7-atajos-de-teclado)
8. [Solución de problemas](#8-solución-de-problemas)
9. [Historial de versiones](#9-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Convertir en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- **FFmpeg** (lo instala `instalar.bat` automáticamente; también sirve si ya existe en `C:\ffmpeg`).
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Convertir-0.1.zip](https://github.com/hectorescamillamath/heconvertir/raw/main/descargas/HE-Convertir-0.1.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` (no lo dejes dentro del .zip). Queda la carpeta **`HEConvertir`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Instala lo que necesita el programa, revisa FFmpeg y crea el acceso directo **HE Convertir** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Actualizar a una versión nueva:** descarga el .zip nuevo, descomprímelo **encima** de la carpeta anterior reemplazando los archivos y vuelve a ejecutar `instalar.bat`. Tus datos no se pierden.

> Si borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.


## 2. Convertir en 3 pasos

1. **Agrega los archivos**: arrástralos (también carpetas enteras) o usa *➕ Agregar archivos* / *📁 Agregar carpeta*. La lista muestra el tipo, el tamaño y la duración o las medidas de cada uno.
2. En **Convertir a** elige el formato y ajusta las **opciones**.
3. Pulsa **▶ Convertir**. La barra muestra el avance; al terminar, la columna *Resultado* muestra el tamaño nuevo y abajo se ve cuánto pesaban antes y cuánto pesan ahora. **Doble clic** en un archivo abre el resultado.

Si en la lista hay archivos de otro tipo (por ejemplo, imágenes cuando conviertes a MP3), se marcan como *Omitido* y no pasa nada.

## 3. Formatos disponibles

| Grupo | Formato | Para qué |
|---|---|---|
| **Video** | **MP4 (H.264)** | El más compatible: web, Moodle, celulares, WhatsApp. |
| | **MP4 con tamaño máximo** | Indicas los MB (por ejemplo 50 MB para Moodle) y HE Convertir calcula la calidad para no pasarse (codificación en dos pasadas). |
| | **WebM** | Video para páginas web. |
| | **GIF animado** | Un fragmento corto para presentaciones o mensajes. |
| | **Quitar el sonido** | El mismo video, mudo, sin perder calidad. |
| **Audio** | **MP3, M4A, OGG** | Audio liviano. Sirve también para **sacar el audio de un video**. |
| | **WAV, FLAC** | Sin pérdida de calidad (para editar). |
| | **Normalizar volumen** | Deja el volumen parejo a −16 LUFS (el nivel de los pódcast); conserva el formato del archivo. |
| **Imagen** | **JPG, PNG, WebP** | Cambia el formato o reduce el tamaño de las fotos. Respeta la orientación de las fotos del celular. |
| | **ICO** | Íconos para Windows. |
| | **Un solo PDF** | Une todas las imágenes de la lista en un PDF (una por página), por ejemplo hojas de un taller fotografiadas. |

## 4. Opciones

Solo aparecen las que aplican al formato elegido:

- **Calidad:** *Alta*, *Media* (recomendada) o *Liviana* (el archivo más pequeño).
- **Resolución máxima** (video): 1080p, 720p, 480p o 360p. Nunca agranda un video pequeño. 720p es suficiente para la mayoría de las clases.
- **Tamaño máximo** (MP4 con tamaño máximo): el peso final en MB.
- **Recortar tramo:** convierte solo una parte. Escribe el inicio y/o el final como `mm:ss` (por ejemplo `01:30`) o `h:mm:ss`. Deja vacío para usar todo.
- **Velocidad:** de 0,5× a 2× (video y audio), con la voz en su tono normal.
- **Lado mayor de la imagen:** reduce fotos grandes (por ejemplo a 1600 px) para que pesen mucho menos.

## 5. Destino y nombres

- **Guardar en:** la misma carpeta de cada archivo, o una carpeta que elijas.
- **Agregar al nombre:** texto que se agrega al nombre (por defecto `_convertido`). Si el archivo ya existe, se agrega «(2)», «(3)»… nunca se sobrescribe nada.
- *📂 Abrir carpeta del resultado* abre la carpeta donde quedaron.
- *🧹 Quitar los terminados* limpia la lista; clic derecho en un archivo para *Volver a convertir*, *Abrir la carpeta* o *Quitar de la lista*.

## 6. Recetas útiles

| Quiero… | Elige |
|---|---|
| Subir una clase grabada a Moodle (límite 50 MB) | *MP4 con tamaño máximo*, 50 MB |
| Enviar un video por WhatsApp | *MP4*, resolución 720p, calidad *Liviana* |
| Sacar el audio de una clase para escucharla | *MP3* |
| Que el pódcast suene parejo | *Normalizar volumen* |
| Achicar las fotos del celular para un informe | *JPG*, lado mayor 1600 px, calidad *Media* |
| Un fragmento animado para una diapositiva | *GIF*, recortar tramo |
| Pasar las fotos de un taller a un PDF | *Un solo PDF* |

## 7. Atajos de teclado

| Tecla | Acción |
|---|---|
| Ctrl+O | Agregar archivos |
| Ctrl+Shift+O | Agregar carpeta |
| F1 | Este manual |

## 8. Solución de problemas

- **«Falta FFmpeg»:** ejecuta `instalar.bat` otra vez. Sin FFmpeg solo se pueden convertir imágenes.
- **Un archivo quedó en «⚠ Error»:** pasa el ratón sobre él para ver el motivo. Lo más común es un archivo dañado o un tramo con un tiempo mayor que la duración.
- **«Tiempo no válido»:** escribe los tiempos como `01:30` o `1:02:15`.
- **El MP4 con tamaño máximo se ve borroso:** el tamaño pedido es muy pequeño para la duración; súbelo o recorta el video.

## 9. Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 11/12/2026 | Primera versión: conversión por lotes de video (MP4, MP4 con tamaño máximo, WebM, GIF, sin sonido), audio (MP3, M4A, WAV, OGG, FLAC, normalizar volumen) e imágenes (JPG, PNG, WebP, ICO, un solo PDF); calidad, resolución, recorte de tramo y velocidad. |

---

Parte de la familia de herramientas HE: [HE Video](https://github.com/hectorescamillamath/hevideo) · [HE Imagen](https://github.com/hectorescamillamath/heimagen) · [HE Animate](https://github.com/hectorescamillamath/heanimate) · [HE Rec](https://github.com/hectorescamillamath/herec) · [HE Transcribe](https://github.com/hectorescamillamath/hetranscribe) · [HE Convertir](https://github.com/hectorescamillamath/heconvertir) · [HE Biblio](https://github.com/hectorescamillamath/hebiblio)
