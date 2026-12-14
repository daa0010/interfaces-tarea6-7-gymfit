# GymFit Manager

**GymFit Manager** es una aplicación de escritorio desarrollada en JavaFX para la gestión integral de los socios de un
gimnasio.

Este proyecto ha sido diseñado como práctica para el módulo de **Desarrollo de Interfaces**, poniendo un foco especial
en la **usabilidad**, la evaluación heurística y la mejora de la experiencia de usuario (UX) frente a interfaces
deficientes.

## Características principales

- **Gestión completa (CRUD):** Creación, visualización, edición y borrado de socios.
- **Persistencia de datos:** Los datos se guardan de forma local y segura mediante una base de datos **SQLite**
  (`gymfit_socios.db`) que se autogenera en la carpeta del usuario. Transacciones seguras para evitar pérdida de datos.
- **Interfaz mejorada y usable:**
    - Resolución de escritorio adaptada (1280x800).
    - Formularios intuitivos con controles nativos (ComboBox, DatePicker, RadioButtons).
    - Barra de menús estándar con **atajos de teclado**.
    - Barra de herramientas con iconos y **tooltips** descriptivos.
    - **Menú contextual** ágil en la tabla de registros.
- **Gestión de errores amigable:** Implementación de un modal superpuesto (StackPane) que bloquea la interfaz para
  mostrar mensajes de error claros, positivos y con opciones de solución directa (ej. validación avanzada de IBAN).
- **Acciones seguras:** Diálogos de confirmación nativos antes de ejecutar acciones destructivas (borrado).

## Tecnologías utilizadas

- **Lenguaje:** Java
- **Interfaz Gráfica:** JavaFX 21.0.6 (FXML + CSS personalizado)
- **Gestor de dependencias:** Maven
- **Base de datos:** SQLite (driver `sqlite-jdbc` 3.45.2.0)
- **IDE recomendado:** IntelliJ IDEA

## Estructura del Proyecto

El proyecto sigue el estándar de directorios de Maven:

- `src/main/java/.../model/`: Lógica de negocio, objetos y conexión a base de datos (SocioRepository).
- `src/main/java/.../util/`: Herramientas auxiliares de formato y validación.
- `src/main/resources/.../css/`: Hojas de estilo para la interfaz.
- `src/main/resources/.../main.fxml`: Diseño de la vista principal.

## Cómo ejecutar el proyecto

1. Clona o extrae este repositorio en tu equipo.
2. Abre el proyecto utilizando IntelliJ IDEA (u otro IDE compatible con Maven).
3. Asegúrate de recargar los cambios de Maven para que se descarguen las dependencias (especialmente JavaFX y el driver
   de SQLite).
4. Ejecuta la clase principal: `GymFitManager.java` (o `Launcher.java`).

> **Nota:** La base de datos se generará automáticamente en tu directorio de usuario (`user.home`) la primera vez que
> arranques la aplicación, poblándose con datos de ejemplo si es necesario.

## Empaquetado y distribución

La aplicación **GymFit Manager** se distribuye en Windows siguiendo el flujo completo de empaquetado, firma digital,
generación de ejecutable nativo e instalador. Todos los artefactos y ficheros de configuración de distribución se
encuentran en la carpeta `dist/`.

### 1. JAR ejecutable (Maven Shade)

El proyecto se empaqueta como un *fat JAR* ejecutable mediante el plugin `maven-shade-plugin` configurado en `pom.xml`,
de forma que el archivo resultante incluya todas las clases compiladas, los ficheros FXML, los recursos y las
dependencias externas necesarias (JavaFX y el driver de SQLite).

#### Proceso de generación y ejecución

1. **Configuración de la clase principal:** en la configuración de `maven-shade-plugin` se declara la clase
   `es.medac.gymfit.interfacestarea67gymfit.Launcher` (que contiene el método `main` de arranque y evita el bloqueo del
   cargador de módulos de JavaFX) para que Maven la escriba automáticamente como `Main-Class` dentro de
   `META-INF/MANIFEST.MF`.
2. **Compilación y empaquetado:** desde la raíz del proyecto se ejecuta:
   ```bash
   .\mvnw.cmd clean package
   ```
   Maven compila el proyecto, reúne las dependencias en un único JAR autocontenido y genera directamente el artefacto en
   `dist/app.jar`.
3. **Ejecución del JAR:** el paquete generado arranca sin errores mediante doble clic (si el sistema tiene asociado
   `.jar` a Java) o desde terminal con:
   ```bash
   java -jar dist/app.jar
   ```

### 2. Firma digital del JAR (`jarsigner`)

El fichero `dist/app.jar` se ha firmado digitalmente con `jarsigner` generando `dist/app_firmada.jar`. Por seguridad,
**ni el keystore ni las contraseñas asociadas se incluyen en este repositorio**.

Conceptos clave de la firma digital en Java:

- **Keystore:** almacén cifrado protegido por contraseña (habitualmente en formato `.jks` o `.p12`) que guarda de forma
  segura las claves privadas y los certificados digitales utilizados para firmar la aplicación.
- **Alias:** nombre identificador único asignado a un par de claves y certificado dentro del keystore. Permite
  distinguir y seleccionar una identidad concreta cuando el almacén contiene varias entradas.
- **Fichero `.SF` (*Signature File*):** archivo generado dentro de `META-INF/` al firmar el JAR. Almacena los resúmenes
  criptográficos (*hashes*) de los ficheros declarados en `MANIFEST.MF`, lo que permite verificar la integridad del
  paquete y detectar si algún archivo ha sido modificado tras la firma.
- **Fichero `.DSA` (*Signature Block File*):** archivo binario ubicado en `META-INF/` que contiene la firma digital del
  fichero `.SF` junto con el certificado público del firmante para validar su autenticidad. *(Nota: dependiendo del
  algoritmo criptográfico utilizado al generar la clave con `keytool`, este archivo lleva extensión `.DSA` o `.RSA`,
  cumpliendo exactamente la misma función).*

#### Verificación de la firma digital

Tras firmar el paquete con `jarsigner`, se verificó su integridad mediante
`jarsigner -verify -verbose -certs dist/app_firmada.jar`, obteniendo el resultado `jar verified.`:

![Verificación de la firma digital del JAR](docs/capturas/jar-verified.png)

### 3. Ejecutable de Windows (`.exe`) con Launch4j

A partir de `dist/app_firmada.jar` se ha generado el ejecutable nativo `dist/GymFit.exe` utilizando **Launch4j 3.50**
(configuración guardada en `dist/launch4j-config.xml`):

- **Header:** modo `GUI` (sin ventana de consola al iniciar).
- **Icono personalizado:** `dist/icono.ico`.
- **JRE mínimo:** configurado en `26.0.0` (compatible con Java 27 y necesario para evitar el error de comparación de
  versiones de Launch4j 3.50 con JDK 27).

### 4. Instalador de Windows con Inno Setup

El instalador final `dist/GymFitManager-Setup-1.0.exe` se ha compilado con **Inno Setup** a partir del script
`dist/GymFitManager.iss` e incluye:

- **Empaquetado completo:** copia el ejecutable `GymFit.exe` junto con el JAR firmado (`app_firmada.jar`) y todas las
  librerías necesarias de JavaFX y SQLite.
- **Identidad y licencia:** datos identificativos de la aplicación (nombre, versión y editor), icono personalizado y
  pantalla obligatoria de aceptación de licencia (`dist/LICENSE.txt`) antes de iniciar la copia.
- **Ruta, progreso y ejecución final:** instalación administrativa por defecto en `Program Files` permitiendo al usuario
  elegir otra carpeta de destino, barra de progreso durante la instalación y casilla final para ejecutar **GymFit
  Manager** directamente al terminar el asistente.
- **Accesos directos y desinstalador:** creación de accesos directos en el menú Inicio y el escritorio, además del
  registro oficial del desinstalador en Windows.
- **Persistencia de datos:** la base de datos SQLite (`gymfit_socios.db`) se genera en la carpeta del usuario
  (`user.home`), evitando conflictos de permisos de escritura dentro de `Program Files`.

### 5. Paquete Linux (`.deb`) con `checkinstall`

Al desarrollar y empaquetar el proyecto en Windows, a continuación se describe el proceso para generar un paquete `.deb`
de **GymFit Manager** en distribuciones basadas en Debian/Ubuntu utilizando `checkinstall`.

#### Proceso de generación del paquete `.deb`

1. **Instalar `checkinstall`:**
   ```bash
   sudo apt-get update
   sudo apt-get install checkinstall
   ```

2. **Preparar la estructura y el script de instalación (`install.sh`):**
   Se crea un script encargado de copiar el JAR firmado (`app_firmada.jar`), el icono y el lanzador ejecutable en
   `/usr/local/bin/gymfit` dentro de las rutas estándar de Linux:
   ```bash
   #!/bin/bash
   mkdir -p /opt/gymfit
   cp dist/app_firmada.jar /opt/gymfit/gymfit.jar
   cp dist/icono.ico /opt/gymfit/icono.ico

   cat << 'EOF' > /usr/local/bin/gymfit
   #!/bin/bash
   exec java -jar /opt/gymfit/gymfit.jar "$@"
   EOF
   chmod +x /usr/local/bin/gymfit
   ```
   Se otorgan permisos de ejecución al script con `chmod +x install.sh`.

3. **Construir el paquete `.deb` con `checkinstall`:**
   `checkinstall` monitoriza todos los ficheros que copia `install.sh` y los empaqueta automáticamente en un `.deb`
   instalable:
   ```bash
   sudo checkinstall \
     --pkgname=gymfit-manager \
     --pkgversion=1.0 \
     --pkgrelease=1 \
     --pkglicense="MIT" \
     --nodoc \
     ./install.sh
   ```
   Durante el asistente interactivo se confirman los metadatos del paquete (resumen, mantenedor y dependencias de JRE).
   Al finalizar, se genera el fichero `gymfit-manager_1.0-1_amd64.deb` en el directorio actual.

#### Gestión del paquete en Debian/Ubuntu

| Acción          | Comando                                       | Descripción                                                                                                                       |
|:----------------|:----------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------|
| **Instalar**    | `sudo dpkg -i gymfit-manager_1.0-1_amd64.deb` | Instala el paquete `.deb` local en el sistema. Si faltan dependencias, se resuelven a continuación con `sudo apt-get install -f`. |
| **Desinstalar** | `sudo apt-get remove gymfit-manager`          | Elimina los binarios y archivos del programa, conservando los ficheros de configuración del paquete.                              |
| **Limpiar**     | `sudo apt-get clean`                          | Vacía la caché local de APT (`/var/cache/apt/archives/`), eliminando los paquetes `.deb` descargados que ya no son necesarios.    |
| **Purgar**      | `sudo apt-get purge gymfit-manager`           | Desinstala el programa por completo, borrando tanto los binarios como sus archivos de configuración del sistema.                  |

### 6. Distribución y pruebas de instalación

El instalador final de **GymFit Manager** está publicado para su descarga en **GitHub Releases**:

- **Enlace de
  descarga:** [GymFit Manager v1.0.0 — GitHub Releases](https://github.com/daa0010/interfaces-tarea6-7-gymfit/releases/tag/v1.0.0)
- **Archivo instalador:** `GymFitManager-Setup-1.0.exe`

#### Evidencias de instalación, ejecución y desinstalación

1. **Asistente de instalación — Acuerdo de licencia:**
   El instalador muestra la licencia (`dist/LICENSE.txt`) y bloquea el avance hasta que el usuario acepta las
   condiciones.

   ![Pantalla de acuerdo de licencia del instalador](docs/capturas/00a-instalador-licencia.png)

2. **Asistente de instalación — Selección de ruta en `Program Files`:**
   Permite instalar en `C:\Program Files\GymFit Manager` o examinar y elegir una carpeta alternativa antes de mostrar el
   progreso de copia.

   ![Selección de ruta de destino en el instalador](docs/capturas/00b-instalador-ruta.png)

3. **Asistente de instalación — Finalización y opción de ejecución:**
   Al completar la instalación, el asistente ofrece la casilla para lanzar directamente **GymFit Manager**.

   ![Pantalla final del instalador con opción de ejecutar](docs/capturas/00c-instalador-finalizado.png)

4. **Ejecución de la aplicación instalada:**
   Tras descargar e instalar desde la Release en un entorno sin instalación previa, **GymFit Manager** arranca desde el
   menú Inicio con su icono personalizado y carga los socios registrados desde `gymfit_socios.db`.

   ![GymFit Manager en ejecución tras la instalación](docs/capturas/01-app-arrancada.png)

5. **Desinstalación desde Aplicaciones instaladas de Windows:**
   **GymFit Manager 1.0** aparece registrado en el sistema con su versión y autor, permitiendo lanzar el desinstalador
   generado con Inno Setup.

   ![Diálogo de confirmación de desinstalación de GymFit Manager](docs/capturas/02-desinstalacion.png)

6. **Confirmación de desinstalación completada:**
   El proceso elimina los accesos directos y la carpeta de instalación en `Program Files` de forma limpia.

   ![GymFit Manager desinstalado satisfactoriamente](docs/capturas/03-desinstalacion-completa.png)

## Autor

Desarrollado por **David Alonso Aguilar** para la Tarea 6-7 de Desarrollo de Interfaces.