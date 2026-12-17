# UT4.3 Proceso de instalación de SO

## Procedimientos de instalación

💡 Antes de realizar una instalación de cualquier SO hay que tener en cuenta y analizar los siguientes parámetros o procedimientos de instalación que veremos a continuación.

![](media/procesos_instalacion.png)

### Según el lugar

-  **Local**. La instalación se realiza en el mismo ordenador.
-  **Red**. La instalación se realiza desde otro ordenador o servidor a través de la red.

### Según el objetivo de la instalación

-  **Instalación limpia**. Durante el proceso de instalación se responde a una serie de preguntas relacionadas con la configuración del ordenador y los usuarios. Una instalación normal se realiza cuando:
    -   No había ningún SO previo en el ordenador, dispositivo o máquina virtual.
    -   Se instala un SO y se borra todo el anterior.
    -   Se instala un SO junto con otro que ya está instalado previamente en el ordenador y se escoge el SO para arrancar; esto se conoce como sistema de **arranque dual**.
-  **Reinstalación**. Volver a instalar un SO para solucionar problemas o restablecer su funcionamiento. Según el método, puede conservar determinados datos.
-   **Actualización.**(upgrade). Proceso mediante el cual pasamos de una versión de un SO a otra más actual, añadiendo características, manteniendo los datos y los programas que estaban instalados en el ordenador, aunque eso no siempre será posible.
-   **Downgrade**. Consiste en instalar o volver a una versión anterior de un SO. Esta operación se hace, por ejemplo, para que se puedan ejecutar determinadas aplicaciones que en versiones más actuales de un SO no funcionan correctamente.
-   **Migración**. Proceso mediante el cual pasamos de un SO a otro tratando de conservar datos existentes (pueden ser sistemas operativos de la misma familia o no). La migración puede realizarse mediante herramientas específicas, dispositivos de almacenamiento externos, transferencias por red o servicios de almacenamiento en la nube.

### Según el entorno de ejecución

-   **Instalación virtualizada**. El SO se instala en un entorno virtual o en contenedor. La ventaja de virtualizar es que se pueden utilizar dos o más SO de forma simultánea sin necesidad de reiniciar el equipo.
Conlleva muchas ventajas de mantenimiento, almacenamiento y portabilidad, pero un rendimiento inferior como sabemos.

-   **Instalación física (no virtual).**. El sistema operativo se instala en una máquina real propia, con todos los recursos a su disposición.

### Según el método de instalación 

-   **Atendida**: Es necesario estar frente al equipo respondiendo preguntas para configurar la instalación.
-   **Semiautomatizada**: Parte de la configuración está predefinida, pero requiere determinadas intervenciones del técnico.
-   **Desatendida**: No es necesario estar delante del ordenar respondiendo a preguntas, se utiliza un archivo de respuesta que contiene la información que necesita el SO para instalarse correctamente de forma **automatizada**.

### Según el método de instalación 

-  **Mediante instalador**. Un programa de instalación prepara el almacenamiento, instala los componentes del SO y configura el equipo. 

-  **Mediante despliegue de imágenes**. Se aplica una imagen de un sistema previamente preparado sobre el almacenamiento del equipo de destino.

-  **Mediante clonación** Se reproduce el contenido de un disco o partición sobre otro almacenamiento, directamente o mediante una imagen intermedia.


### Según el medio de instalación

- **Mediante dispositivos físicos**. Tales como USB, DVD, Discos duros..
- **Mediante carpetas compartidas**. Este forma de instalación es típica de una red, un ordenador que ya tiene un SO previamente cargado y que comparte un recurso en red.
- **Mediante PXE** (*Prebot eXecution Enviroment*). Este entorno se basa en la comunicación cliente-servidor a través también de una red. El cliente se descarga el programa de instalación del servidor que a su vez proporciona los ficheros necesarios para proceder usando el protocolo de transferencia *TFTP*.
- **Partición de recuperación**. Permite reinstalar o restaurar el SO desde recursos almacenados en el propio equipo.

## Pasos de la instalación

Antes de llevar a cabo la instalación de cualquier SO es necesario seguir los siguientes **pasos**:

1. Plantificación de la instalación

2. Preparar la instalación

3. Ejecutar la instalación

4. Configuración posterior de la instalación

5. Documentación durante la instalación

### Planificación de la instalación

**Planificar** la instalación de cualquier SO es algo fundamental y necesario para que esta sea exitosa. Los pasos necesario para planificar una instalación son:

-   **Analizar los requisitos de hardware necesarios** y el entorno donde se instalará (real o virtual)
    -   Definir el **modo** y **forma** de instalación: en caso de hacerse directamente sobre una unidad de disco, partición donde se va a instalar el SO.
    -   **Compatibilidad** de las aplicaciones que se instalarán o necesarias en un futuro.
    -   **Número de ordenadores** a instalar y **licencias** disponibles (si fueran necesarias)
    -   Existencia de un SO previo: **tipo** de instalación: normal, actualización.

Los **requisitos de hardware** del sistema para poder soportar el SO a veces necesitan un estudio más detenido:

### Preparar la instalación

Durante este apartado se **prepara** el ordenador para iniciar la instalación, desde el arranque, dónde se carga el sistema, cuáles son los parámetros para realizar la instalación, y en qué disco y partición se va a instalar el sistema.

**Arranque:** Cuando un ordenador se enciende el procesador busca la BIOS y la ejecuta tal y como ya hemos visto. Una vez que se han comprobado los dispositivos hardware, intenta localizar un dispositivo con el que arrancar (desde **MBR** o **GPT**) y cargar el Boot Manager del sistema operativo.

Por defecto los ordenadores suelen arrancar desde el disco duro. Cuando vamos a instalar un sistema operativo a veces es necesario arrancar desde la unidad de DVD, USB, PXE, etc. Para arrancar desde un dispositivo concreto es necesario configurarlo desde el *BIOS SETUP UTILITY* o presionando una tecla predefinida en el equipo para cargar el **menú de arranque**.

**GParted** es un editor para entorno gráfico de **particionamiento** Open Source (software libre) presente en múltiples distribuciones de Linux y utilizado durante su proceso de instalación que sirve para para crear, reorganizar y eliminar particiones de un disco para diversos sistemas de archivos (*FAT32, NTFS, ext3, ext4, extFAT..)*

Para descargar una versión Live CD de dicho software será necesario entrar en la página <http://gparted.sourceforge.net/download.php>

La versión Live de Gparted se carga previamente antes del arranque del SO presente en el PC y provee de un pequeño escritorio Linux además del programa de particionamiento presente para dichas distribuciones Linux.

Durante la instalación de distribuciones Linux también se carga dicha herramienta. Windows tiene también su propio particionador durante su proceso de instalación.

![](media/a223c9b1d25c97c482ef7e25bb804dcd.png)

**Parámetros de instalación**: Recoger y anotar los siguientes parámetros de instalación para tenerlos a mano cuando se requieran durante cualquier proceso de instalación:

-   Zona horaria y hora (generalmente automáticos)
    -   Idioma de la instalación y distribución de teclado (generalmente automáticos)
        -   **Nombre del equipo:**

            Generalmente de longitud máxima de *15 caracteres.*

            El nombre debería incluir año de instalación y/o la ubicación física donde se va a situar.

        -   **Nombre del administrador y su contraseña.**
        -   Los parámetros de red:
            -   Dirección IP, máscara y puerta de enlace
            -   DNS o dirección WINS


### Ejecución de la instalación

Una vez elegido el dispositivo, tipo, entorno, atención, forma y modo de instalación podremos comenzar con la **ejecución de la instalación** en si misma. Si la instalación es desatendida el proceso será totalmente automático.

![](media/8498654377133e0ccade2f50514d86cc.jpeg)

![](media/99b327758dfa0f62203bb2d7e3c1e0ee.jpeg)


### Configuración posterior


Una vez finalizada la ejecución de la instalación normal se hace necesario una **configuración posterior** de diversos parámetros como el gestor de arranque, drivers, paquetería, elementos de virtualización, red y actualizaciones de seguridad.

**Configurar el gestor de arranque**: 

En sistemas **Windows**:

-   **BOOTMGR** (BCD: *Boot Configuration Data*, datos de configuración de arranque). Desde la versión Windows Vista y Server 2008.

En sistemas **Linux**:

-   **GRUB** (GRand Unified Bootloader, Gran gestor de arranque unificado). Es el gestor que actualmente viene por defecto en la mayoría de distribuciones Linux.

**Red:**

Generalmente el equipo formará parte de una red con lo que será necesario configurarlo como cliente o como servidor; para ello será necesario agregarlo a un grupo de trabajo o a un Dominio.

**Configuración de actualizaciones de seguridad:**

Si durante la instalación no hemos procedido aplicar las actualizaciones de seguridad (lo cual no es recomendable) ahora será el momento de hacerlo o actualizar la base de datos de aplicaciones de paquetería en Linux.

**Drivers:**

Cabe la posibilidad de que al instalarse el SO no se instalen los drivers más recientes o para todos los dispositivos disponibles. En caso de utilizarse máquinas virtuales necesitarán drivers especiales.

### Documentación

Durante el proceso de instalación hay que **documentar** los pasos que se van realizando y señalar incidencias que surjan. Documentar es una buena práctica, y ayuda a otras personas y a nosotros a saber los pasos y configuración utilizada.

-   Fecha de la instalación
-   Nombre o id de la persona que ha realizado la instalación.
-   Identificación del equipo (nombre, emplazamiento físico, etc.).
-   Tipo de instalación (normal, actualización, migración) y entorno (virtual, no virtual).
-   Forma de la instalación (mediante dispositivos, carpetas compartidas, PXE, etc.).
-   Hardware del equipo (procesador, disco duro, RAM, etc.) e impresoras.
-   Discos o particiones de las que consta la unidad de disco usada.
-   Identificador de red y configuración (dominio, etc.)
-   Usuarios del equipo a configurar.
-   Software adicional
-   **Incidencias** que surjan durante la instalación.

![](media/a04d28a3ab03885be38d7c08b37df042.png)


## Proceso de araranque

![](media/boot_process.png)

### Suministro de corriente

Al pulsar el botón de encendido, los circuitos de control del equipo activan su alimentación principal. La **fuente de alimentación** y los reguladores proporcionan las tensiones necesarias para la placa base, el procesador, la memoria y los demás componentes internos.

Cuando la alimentación se estabiliza y se cumplen las condiciones de inicio, la CPU sale del estado de reinicio y comienza a ejecutar las primeras instrucciones del firmware BIOS o UEFI.

En los portátiles, la energía puede proceder del adaptador de corriente o de la batería.


![](media/11931d80e1c4917c9728e45d73266e3f.jpeg)
![](media/0b165176f45a120b82551a5b19a51d6b.png)
![](media/9dc9fbeb385952d9aff066578516b328.png)

### Ejecución del firmware (BIOS/UEFI)

Cuando se cumplen las condiciones de inicio, la CPU comienza a ejecutar el firmware de la placa base, almacenado normalmente en memoria flash.

El firmware dirige las primeras operaciones del arranque:

1.  Inicializa y comprueba el **hardware esencial**, mediante las comprobaciones del **POST**.
2.  Consulta la **configuración de arranque** o atiende la selección realizada por el usuario.
3. Localiza e inicia el software de arranque:
    - En el arranque clásico *BIOS/MBR*, ejecuta el código inicial del disco seleccionado.
    - En modo *UEFI*, inicia una aplicación EFI, normalmente almacenada en la partición ESP.
4.  La cadena de arranque continúa hasta que el cargador prepara el **kernel** en memoria y le entrega el control al SO.

> El proceso completo de arranque es lo que comúnmente se conoce como arranque en frio.  Si se lleva a cabo obviando pasos (como al reiniciar mediante Ctrl+Alt+Supr en ciertos SO) se realiza un arranque en caliente, que partirá desde el punto 3 anterior.

### Chequeo POST

El **POST** (*Power On Self Test*) es el conjunto de comprobaciones iniciales que realiza el firmware BIOS/UEFI para detectar problemas básicos que puedan impedir el arranque.

Durante la inicialización se realizan operaciones como:
- Detectar e inicializar la memoria RAM.
- Inicializar el sistema gráfico, cuando corresponda.
- Detectar y comprobar otros componentes esenciales.

Las comprobaciones concretas dependen del equipo y de su configuración. El POST no sustituye a un diagnóstico completo del hardware.

⚠️ Durante este proceso puede aparecer información técnica, el logotipo del fabricante o ningún mensaje visible.

Si se detecta un problema, el equipo puede comunicarlo mediante mensajes, pitidos, indicadores luminosos o códigos de diagnóstico. Tras completar las comprobaciones necesarias, el firmware continúa con la selección de la opción de arranque.

![](media/e22b21a76ec57cd30e60d26685939941.png)

Si el equipo detecta un problema durante las comprobaciones iniciales, puede comunicarlo de diferentes formas:

| Tipo de aviso | Información que debemos registrar |
|---|---|
| Pitidos | Número, duración, pausas y repetición del patrón. |
| Indicadores luminosos | Color, secuencia de parpadeos o indicador que permanece encendido. |
| Códigos de diagnóstico | Código mostrado en el indicador de la placa o del equipo. |
| Mensajes en pantalla | Texto completo del aviso o error. |

Los códigos **no son universales**: su significado depende del fabricante, del modelo y del firmware. Para interpretarlos:
- Identificar el modelo exacto del equipo o de la placa base.
- Registrar el aviso observado.
- Consultar su significado y las comprobaciones recomendadas en el manual adecuado.


### Selección de la opción de arranque

El firmware selecciona una opción de arranque siguiendo el orden establecido en su configuración. El **software de arranque** puede encontrarse en un disco interno, una memoria USB, un medio óptico o un servidor de red.

Podemos elegir cómo arrancar de dos formas:
- **Configuración BIOS/UEFI**: permite cambiar el orden de arranque que se utilizará en los siguientes inicios.
- **Menú de arranque**: permite seleccionar una opción para ese inicio, normalmente sin modificar el orden guardado.

ℹ️ La tecla de acceso depende del fabricante y del modelo.

![](media/fffdf353f1fd98b2f1e7f4a4dd00ce20.jpeg)

### Gestor y cargador de arranque (Boot Manager)

El **gestor de arranque (Boot Manager)** selecciona la opción que se iniciará. Puede utilizar una entrada predeterminada o mostrar un menú para que el usuario elija.

Según su configuración, ese menú puede ofrecer:
- Diferentes sistemas operativos.
- Distintas versiones de un kernel.
- Herramientas o entornos de recuperación.

El **cargador de arranque (Boot Loader)** prepara en memoria el kernel y los componentes necesarios para iniciarlo. Después entrega el control al kernel.

![](media/f2b7ce3a2a8194e4c4bc919f9d1f166b.png)
![](media/b1143efecda4319d9589635e85a5722e.jpeg)
![](media/9e18777110bea4b6dadc61ebad9ed83c.jpeg)

Existen múltiples programas Boot Manager dependiendo del SO que hayamos instalado en la unidad:

| Entorno | Componentes habituales | Función |
|---|---|---|
| **Linux con BIOS o UEFI** | *GRUB 2* | Selecciona una entrada y puede cargar el kernel de Linux. |
| **Windows con BIOS** | *BOOTMGR → winload.exe* | El gestor inicia el cargador de Windows. |
| **Windows con UEFI** | *bootmgfw.efi → winload.efi* | El gestor inicia el cargador de Windows. |
| **macOS en Mac con Intel** | *boot.efi* | Cargador que continúa el arranque de macOS. |

➡️ Un gestor puede iniciar otro gestor o cargador. Por ejemplo, GRUB puede ofrecer una entrada para Windows y transferir el control a Windows Boot Manager.

**Esquemas de particionado: MBR y GPT**

El formato de la tabla de particiones es fundamental en un sistema. Las tablas MBR limitan el tamaño máximo de cada unidad a 2TB y a 4 particiones primarias.

En los ordenadores que utilizan UEFI (actualmente todos) aparte del **MBR** también se puede cargar el nuevo sistema de tablas de partición llamado **GPT** *(Guid Partition Table).*

💡 En la actualidad las tablas **MBR** han sido sustituidas por el nuevo sistema **GPT**.

La fiabilidad de los discos con tablas **GPT** es mucho mayor que la de **MBR**. En MBR la tabla de particiones se almacena solo en los primeros sectores del disco, pudiendo tener problemas en caso de que se borre, corrompa o sobrescriba.

En cambio, GPT crea varias copias redundantes a lo largo del disco de manera que, en caso de fallo, problema o error, la tabla de particiones se recupera automáticamente desde cualquiera de dichas copias.

-   Si se utiliza un sistema **BIOS** y una unidad con tablas **MBR** se intentará cargar el **Boot Manager** desde ahí:

![](media/1035a69088bc3f7571a54bce70c1a189.png)

-   Si se utiliza un sistema **UEFI** se leerá un archivo de cargador de arranque que se encuentra en una partición especial llamada **ESP.** Este sistema es compatible con el sustituto de MBR, las tablas **GPT**

![](media/af3d29979ff5ac46aa57542340bff575.png)

![](media/5cbcfa6142affb48f0466f8e8743c3f7.png)

![](media/7bc9841b3b6f99048a9df0805e5a058b.png)

Desde el administrador de particiones del SO se verá asi:

![](media/18ce2a4c4835e8a27422f9146c58686a.png)

![](media/ecfa6d0551a82905855e33657923cd92.png)

### Inicialización del sistema operativo

Una vez recibido el control, el kernel comienza a inicializar el sistema preparando sus subsistemas, como la gestión de memoria y de procesos e inicializando controladores y dispositivos necesarios para continuar.


![](media/ad369d7f009f37293943cf8c3c96577d.jpeg)
![](media/952ead77cdb0f68300b6a683ca1538be.png)
![](media/2b766a181b1fe95a070eaf3a83b955f4.jpeg)
![](media/d14e8c13906095f7224bc094d7a611b4.jpeg)
