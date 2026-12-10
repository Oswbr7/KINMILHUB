# KINMIL HUB

**KINMIL HUB** es una plataforma de escritorio para Windows desarrollada en **C# y .NET 8 (WPF)** que centraliza, organiza y lanza tus videojuegos desde una interfaz moderna inspirada en el dashboard de Xbox Game Pass. 

El sistema escanea directorios locales en busca de accesos directos de juegos (`.lnk` y `.url`), obtiene automáticamente sus portadas mediante la API de Google Custom Search, las almacena en la nube con **Amazon Web Services (AWS S3)** y las muestra en una cuadrícula dinámica desde la cual puedes iniciar cualquier juego con un doble clic.

---

## Tabla de contenidos

- [Características principales](#características-principales)
- [Tecnologías y dependencias](#tecnologías-y-dependencias)
- [Requisitos previos](#requisitos-previos)
- [Instalación y compilación](#instalación-y-compilación)
- [Configuración](#configuración)
- [Guía de uso](#guía-de-uso)
- [Estructura de archivos locales](#estructura-de-archivos-locales)
- [Notas técnicas y consideraciones](#notas-técnicas-y-consideraciones)
- [Autor y licencia](#autor-y-licencia)

---

## Características principales

- **Interfaz moderna estilo Game Pass:** Diseño oscuro, tarjetas con bordes redondeados y cuadrícula adaptable que se ajusta al tamaño de la ventana.
- **Escaneo de accesos directos (`.lnk` y `.url`):** Lee accesos directos de Windows mediante `IWshRuntimeLibrary` (Windows Script Host) y archivos de enlace de Internet `.url`.
- **Búsqueda en tiempo real:** Filtra instantáneamente los juegos por nombre a medida que escribes en la barra de búsqueda.
- **Monitorización en vivo:** Utiliza `FileSystemWatcher` para detectar automáticamente cuando se crean, eliminan o renombran accesos directos en la carpeta seleccionada y actualizar la biblioteca al instante.
- **Portadas automáticas con Google Custom Search API:** Busca en la web la carátula de cada juego (`<nombre del juego> game cover`), descarga la primera imagen encontrada y la redimensiona a `1024x1024` en formato JPEG de alta calidad.
- **Integración con AWS S3:** Sube automáticamente las portadas procesadas a un bucket de Amazon S3 y carga las imágenes desde su URL pública para optimizar el rendimiento y la persistencia en la nube.
- **Carga manual de imágenes:** Permite seleccionar una imagen local (`.png`, `.jpg`, `.jpeg`, `.bmp`, `.webp`) para personalizar la portada del juego seleccionado, redimensionándola automáticamente a `1024x1024`.
- **Lanzamiento directo de juegos:** Inicia ejecutables locales (`.exe`) o enlaces de protocolo (como `steam://` o `com.epicgames.launcher://`) directamente desde el hub.
- **Persistencia de sesión:** Recuerda la última carpeta de juegos utilizada y la carga automáticamente al volver a abrir la aplicación.

---

## Tecnologías y dependencias

| Tecnología / Paquete | Versión | Uso |
| :--- | :--- | :--- |
| **.NET / C#** | `net8.0-windows` | Framework principal de la aplicación. |
| **WPF (Windows Presentation Foundation)** | Integrado en .NET 8 | Interfaz gráfica de usuario (XAML). |
| **AWSSDK.Core** | `4.0.1.1` | Núcleo del SDK de Amazon Web Services. |
| **AWSSDK.S3** | `4.0.7.12` | Subida y gestión de imágenes en buckets de Amazon S3. |
| **Ookii.Dialogs.Wpf** | `5.0.1` | Selector de carpetas nativo estilo Windows Vista/10/11. |
| **System.Drawing.Common** | `9.0.9` | Procesamiento, redimensionado y conversión de imágenes a JPEG. |
| **IWshRuntimeLibrary** | COM (Windows) | Lectura de la ruta de destino de accesos directos `.lnk`. |
| **System.Text.Json** | Integrado en .NET 8 | Serialización y lectura del archivo de configuración `config.json`. |

---

## Requisitos previos

Antes de compilar o ejecutar el proyecto, asegúrate de contar con lo siguiente:

1. **Sistema operativo:** Windows 10 u 11 (la aplicación depende de APIs COM de Windows y WPF).
2. **Entorno de desarrollo:** 
   - [Visual Studio 2022](https://visualstudio.microsoft.com/) (versión 17.0 o superior) con la carga de trabajo **Desarrollo de escritorio de .NET**.
   - O bien, el [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) y un editor como VS Code.
3. **Credenciales de Google Cloud:**
   - Un proyecto en [Google Cloud Console](https://console.cloud.google.com/) con la **Custom Search API** habilitada.
   - Una **API Key** (clave de API) válida.
   - Un **Search Engine ID** (motor de búsqueda programable) configurado para buscar en toda la web y con la **búsqueda de imágenes habilitada**.
4. **Credenciales de Amazon Web Services (AWS):**
   - Un bucket de **Amazon S3** creado en la región de tu preferencia.
   - Un usuario de **IAM** con permisos de escritura (`s3:PutObject`) sobre dicho bucket, junto con su **Access Key ID** y **Secret Access Key**.

---

## Instalación y compilación

### Opción A: Visual Studio 2022 (Recomendado)

1. Clona el repositorio en tu equipo:
   ```bash
   git clone https://github.com/Oswbr7/KINMILHUB.git
2. Abre la solución GAMEHUB_V3.sln con Visual Studio 2022.
3. Visual Studio restaurará automáticamente los paquetes NuGet necesarios (si no lo hace, haz clic derecho en la solución y selecciona Restaurar paquetes NuGet).
4. Compila la solución en modo Debug o Release (Ctrl + Shift + B).
5. Ejecuta la aplicación presionando F5 o desde Depurar > Iniciar depuración.
Opción B: Línea de comandos (.NET CLI)
1. Clona el repositorio y accede a la carpeta raíz:
git clone https://github.com/Oswbr7/KINMILHUB.git
cd KINMILHUB
2. Restaura las dependencias y compila el proyecto:
dotnet restore
dotnet build
3. Ejecuta la aplicación:
dotnet run --project GAMEHUB_V3
Configuración
Al iniciar KINMIL HUB por primera vez, la aplicación crea automáticamente el directorio de datos locales y un archivo de configuración vacío en la siguiente ruta:
%LOCALAPPDATA%\GAMEHUB_V3\config.json
1. Abre el archivo config.json con cualquier editor de texto (puedes pegar %LOCALAPPDATA%\GAMEHUB_V3\ en la barra de direcciones del Explorador de Windows para acceder rápidamente).
2. Completa los campos con tus credenciales de Google Cloud y AWS. Por ejemplo:
{
  "GoogleApiKey": "AIzaSyA...tu_clave_de_google",
  "SearchEngineId": "0123456789abcdef0",
  "AwsAccessKey": "AKIAIOSFODNN7EXAMPLE",
  "AwsSecretKey": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
  "AwsBucketName": "nombre-de-tu-bucket",
  "AwsRegion": "us-east-1"
}
Descripción de los campos
Campo	Descripción
GoogleApiKey	Clave de API de Google Cloud con acceso a Custom Search API.
SearchEngineId	Identificador (cx) de tu motor de búsqueda programable de Google.
AwsAccessKey	Access Key ID del usuario de IAM de AWS.
AwsSecretKey	Secret Access Key del usuario de IAM de AWS.
AwsBucketName	Nombre exacto del bucket de S3 donde se guardarán las portadas.
AwsRegion	Región del bucket en formato de endpoint del sistema (ej. us-east-1, eu-west-1).
3. Guarda el archivo y reinicia la aplicación para que los cambios surtan efecto.
Guía de uso
1. Seleccionar carpeta: Haz clic en el botón "Seleccionar Carpeta" en la barra superior y elige el directorio donde tengas guardados los accesos directos (.lnk o .url) de tus videojuegos. La aplicación recordará esta carpeta en futuros inicios.
2. Buscar juegos: Escribe el nombre del juego en el cuadro de búsqueda. El filtrado se aplica en tiempo real mientras escribes (también puedes hacer clic en "Buscar").
3. Lanzar un juego: Haz doble clic sobre la portada o el nombre de cualquier juego para ejecutarlo. Si la ruta del acceso directo apunta a un archivo inexistente o está vacía, el sistema te mostrará una notificación de error.
4. Actualizar la biblioteca: Si añades, borras o renombras accesos directos dentro de la carpeta seleccionada, la cuadrícula se refrescará automáticamente.
5. Personalizar una portada: Selecciona un juego con un clic y pulsa el botón "Subir Imagen". Elige una imagen de tu equipo; esta se redimensionará a 1024x1024, se guardará en la caché local con el nombre del juego y se mostrará como su nueva portada.
Estructura de archivos locales
Todos los datos generados por la aplicación se almacenan en %LOCALAPPDATA%\GAMEHUB_V3\, evitando modificar los archivos de instalación del programa:
%LOCALAPPDATA%\GAMEHUB_V3\
├── config.json       # Credenciales y ajustes de Google / AWS
├── cache.txt         # Ruta de la última carpeta de juegos seleccionada
└── cache_images\     # Portadas personalizadas subidas manualmente (.jpg)
Estructura del repositorio
KINMILHUB/
├── GAMEHUB_V3.sln                      # Archivo de solución de Visual Studio
├── GAMEHUB_V3/
│   ├── GAMEHUB_V3.csproj               # Configuración del proyecto, paquetes NuGet y referencias COM
│   ├── App.xaml / App.xaml.cs          # Punto de entrada y recursos globales de WPF
│   ├── MainWindow.xaml                 # Interfaz gráfica (barra de herramientas y cuadrícula)
│   ├── MainWindow.xaml.cs              # Lógica de escaneo, búsqueda, AWS S3, Google API y ejecución
│   ├── HighlightBehavior.cs            # Comportamiento auxiliar para resaltar texto de búsqueda
│   └── *.ico                           # Iconos de la aplicación
├── .gitignore
├── .gitattributes
└── README.md
Notas técnicas y consideraciones
- Seguridad de credenciales: El archivo config.json guarda las claves de API de Google y AWS en texto plano. Se recomienda usar este archivo únicamente en equipos de uso personal y nunca subirlo al repositorio ni compartirlo públicamente. Asegúrate de que las credenciales de AWS tengan permisos de mínimo privilegio (limitados únicamente al bucket de portadas).
- Visibilidad de imágenes en S3: Las portadas descargadas automáticamente se suben al bucket de S3 con el permiso PublicRead, lo que significa que cualquier persona con la URL de la imagen podrá verla. Las imágenes cargadas manualmente con "Subir Imagen" se guardan solo de forma local.
- Fallback de portadas: Si la búsqueda en Google falla o no hay conexión, la aplicación intenta usar una imagen default.jpg. Si deseas personalizarla, coloca tu propio archivo default.jpg en la carpeta de ejecución junto al ejecutable.
- Resaltado de búsqueda: El archivo HighlightBehavior.cs contiene una propiedad adjunta para resaltar en naranja las coincidencias de búsqueda en la interfaz. Actualmente se encuentra excluido de la compilación en el archivo .csproj.
Autor y licencia
Desarrollado por Oswbr7 (https://github.com/Oswbr7).
