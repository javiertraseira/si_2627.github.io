# UT3.2 Gestión del almacenamiento en los SO

## Unidades de almacenamiento secundario

Al hablar de unidades de almacenamiento nos referimos a la memoria secundaria de almacenamiento permanente de la información.

Todos los sistemas operativos se caracterizan por tener una estructura jerárquica de **almacenamiento** de información en directorios de **unidades lógicas**.

```note
La información se guarda en **unidades de almacenamiento** y se representa en forma de árbol de directorios conteniendo ficheros o archivos. 
```

Para comprender dónde se guardan los archivos, debemos distinguir el dispositivo físico de su organización lógica.

![](media/50429d63a614e72a31bbaecfff2ae094.png)


```note
Una **unidad física** es un dispositivo de almacenamiento de datos o pieza de hardware independiente.
```

```note
Una **unidad lógica** (o volumen) es una parte de un disco que el sistema operativo reconocerá como una unidad de disco independiente.
```

Las unidades lógicas de un sistema, por tanto, pueden ser distintas de sus correspondientes unidades físicas.

Las unidades **lógicas **utilizan una *nomenclatura* específica dependiente del sistema operativo utilizado:

-   Sistemas **Windows**: Letras individuales para las unidades lógicas: ***A,C,D,E***..
-   Sistemas **Linux**: **hd** o **sd** (si es un disco *IDE* o *SATA*) seguido de:
-   Una letra para las unidades físicas: *sda, sdb, sdc*
-   Un número para las lógicas (particiones que veremos más adelante)
    *sda1, sda2, sdb1 \| hda1..*

![](media\unidades_almacenamiento.png)

Listado en un supuesto equipo:

- **F**\| (*hda*): Unidad CD-ROM
- **G**\| (*hdb*): Unidad DVD-ROM
- **H**\| (*sdd*): Lector tarjetas
- **I**\| (*sde*): Memoria USB 3.0
- **C**\| (*sda*): Disco SSD 1
- **D**\| (*sdb*): Disco duro 1
- **E**\| (*sdc*): Disco duro 2

### Nomenclaturas unidades lógicas linux


| Prefijo en Linux | Tipo de dispositivo | Uso habitual |
|---|---|---|
| `sda`, `sdb`, `sdc`, `sda1`, `sdb3`… | Discos SATA, SCSI o USB | Cada letra identifica un disco; los números, sus particiones. Es la nomenclatura estándar en la mayoría de sistemas modernos. |
| `hda`, `hdb`, `hda1`… | Discos IDE (obsoletos) | Usado en equipos antiguos con controladoras IDE. Se mantiene por compatibilidad histórica. |
| `nvme0n1`, `nvme0n1p1` | Unidades NVMe | Discos muy rápidos conectados por PCIe. La nomenclatura incluye controlador (0), namespace (n1) y partición (p1). |
| `vda`, `vdb`, `vda1`… | Discos virtuales Virtio (KVM/QEMU/Proxmox) | Discos paravirtualizados usados en máquinas virtuales. Ofrecen mejor rendimiento que los dispositivos de almacenamiento emulados. |
| `loop0`, `loop1`, `loop0p1` | Dispositivos loopback | Permiten tratar un archivo como si fuera un disco. Común en imágenes ISO y sistemas de archivos montados desde imágenes. |
| `md0`, `md1` | Discos RAID por software (mdadm) | Representan arrays RAID creados con `mdadm`, como RAID 1, 5 o 10. |
| `dm-0`, `dm-1` | Volúmenes gestionados por device-mapper | Se generan dinámicamente para LVM, cifrado LUKS o sistemas multipath. Suelen tener nombres descriptivos accesibles mediante `/dev/mapper/`. |


## Ficheros

```note
💡 Un **fichero** o **archivo** es un mecanismo de abstracción que sirve como unidad lógica de almacenamiento de información en forma de bytes.
```

Un fichero agrupa una colección de datos relacionadas entre sí y definidas por su creado. Su contenido se almacena en forma de bytes. Puede representar un documento, una imagen, un programa u otros datos.

A todo fichero además le corresponde un **nombre y ruta** únicos que lo identifiquen entre los demás ficheros.  

![](media\ficheros.png)

A todo fichero además le corresponde un **nombre** y **ruta** únicos que lo identifiquen entre los demás ficheros.

### Objetos en una unidad

La forma de almacenar información de forma estructurada en las diferentes unidades de almacenamiento puede tener los siguientes objetos lógicos (u elementos):

- **Ficheros Regulares**: son los ficheros ‘normales’ que contienen datos, es decir almacenan de información de cualquier tipo (Ej. un archivo creado con Word, otro archivo creado con el editor de notas, etc)
    
- **Directorio** (o carpeta): son otro tipo de fichero especial ficheros que sirven únicamente para almacenar archivos regulares u otros directorios.
    
    En sistemas Linux también existen los denominados **ficheros de dispositivo,** debido a que en ese sistema existen dispositivos cuya *E/S* se realiza como si fuesen ficheros y por lo tanto se les asocia ficheros especiales para simplificar y hacer más transparente el intercambio de información con dichos dispositivos.

### Características metadatos

Además de su contenido, el sistema de archivos guarda información que permite organizar y proteger cada archivo.

Esta información se denomina **metadatos**.

| Información | Qué indica |
|---|---|
| **Tamaño** | Cuántos bytes contiene el archivo |
| **Fechas** | Cuándo se creó, modificó o consultó, según el sistema |
| **Propietario** | A qué usuario pertenece |
| **Permisos** | Qué operaciones pueden realizar los usuarios y grupos |
| **Atributos específicos** | Características como oculto, sistema o solo lectura en Windows |

> ℹ️Los metadatos y las funciones disponibles dependen del sistema operativo y del sistema de archivos, que veremos posteriormente.


### Tipos de ficheros

-   **Ejecutables**: Pertenecen a los programas o apps instalados y están creados para ejecutar las instrucciones que contienen. Específicos para cada SO o arquitectura.
    
-   **No ejecutables**: Almacenan información y deben de ser utilizados con ayuda de algún programa o aplicación para poder consultar o modificar su información. Existen diferentes categorías de ficheros no ejecutables:
    
    -   Sistema: Los programas encargados del sistema operativo. No es recomendable moverlos, editarlos o borrarlos (*ini, inf,msi,…,dll,..sh…)*
    -   Audio (*mp3, wma, cda,…)*
    -   Video (*mp4, avi, mpg, mkv…)*
    -   Comprimidos *(rar, zip, arj, tar, gz,…)*
    -   Imágenes *(jpg, png, gif, raw, tif,…)*
    -   Imágenes cd-dvd *(iso, img, cue, dmg,…)*
    -   Formatos propietarios *(doc, xls, pps, psd, odt,…)*

## Organización del espacio en disco

```note
Se puede definir el disco duro (*HDD*) de cualquier dispositivo como el soporte **electromagnético** que almacena permanentemente la información.
```

```note
Los discos SSD y las memorias usb utilizan **memoria flash** y los DVDs y CDs son un de tipo de **almacenamiento óptico** .
```

Al ser dispositivos de almacenamiento <u>no volátil</u>, no pierden la información si se les deja de suministrar corriente eléctrica.

Cualquier tipo de **disco de almacenamiento** *(HDD, SSD, DVD..)* consta de una estructura física y otra lógica como ya hemos intuido:

- La **estructura física** se crea cuando se construye el disco en la fábrica y es el fabricante quien indica sus características según el dispositivo que se trate (como número de caras, sectores del disco…)
- La **estructura lógica** se crea cuando un usuario procede a **formatear** o dar formato al disco.


###  Estructura física HDD

La **estructura física** de un disco duro tiente: platos, caras, cabezas, pistas y sectores:

- **Platos**: discos que contienen las superficies de almacenamiento.
- **Caras**: superficies de los platos utilizadas para almacenar datos.
- **Cabezas** de lectura y escritura: leen y modifican la información de las superficies.
- **Pistas**: zonas circulares concéntricas en las que se organiza cada superficie.
- **Sectores**: divisiones de almacenamiento dentro de las pistas.

<img src="media\cara_pistas_sectores.png" style="zoom: 67%;" />  <img src="media\estructura_hdd.jpg" style="zoom:50%;" />

El dispositivo y el sistema de archivos organizan el espacio en niveles diferentes.

- **Sector lógico**: unidad de almacenamiento que el dispositivo presenta al sistema operativo. Son habituales los tamaños de 512 bytes y 4096 bytes.
- **Sector físico**: unidad de organización física del dispositivo. Su tamaño puede diferir del sector lógico presentado.
- **Clúster**: unidad de asignación utilizada por sistemas de archivos como FAT y NTFS. Agrupa uno o varios sectores lógicos.

> Pueden almacenar una cantidad fija de bytes, generalmente suele ser de 0,5 KB hasta 64 KB, pasando por todas las potencias de 2. Esto se puede configurar al formatear una unidad de almacenamiento, en la opción de tamaño de unidad de asignación.

![](media\estructura_hdd1.jpg)

### Estructura física de un SSD

Las **unidades de estado sólido (SSD)** almacenan la información en chips de memoria flash NAND, formados por numerosas celdas que conservan los datos mediante estados de carga eléctrica, incluso cuando el dispositivo está apagado.

A diferencia de los discos duros HDD, **no tienen partes móviles**, lo que permite acceder a los datos con mayor rapidez y reduce el ruido y la sensibilidad a golpes.

La memoria de un SSD se organiza en:
- **Celdas**: almacenan uno o varios bits de información.
- **Páginas**: conjuntos de celdas que constituyen la unidad habitual de lectura y escritura.
- **Bloques**: conjuntos de páginas que constituyen la unidad de borrado.

Además, los SSD incorporan una controladora que gestiona las operaciones de lectura y escritura, distribuye el desgaste de las celdas y organiza internamente el almacenamiento.


![](media\discos_ssd.png)


### Estructura lógica de disco

La **organización lógica** permite distribuir el espacio de almacenamiento y utilizarlo para guardar archivos.

En una organización habitual distinguimos:
- **Esquema de particionado**: establece cómo se describen las particiones del disco. Los más conocidos son MBR y GPT.
- **Particiones**: delimitan regiones del dispositivo.
- **Sistemas de archivos**: organizan los archivos y directorios dentro de los volúmenes, mediante formatos como NTFS, exFAT o ext4.

**Particionar** distribuye el espacio. 

**Formatear** crea un sistema de archivos.

![](media\est_logica.png)

#### Esquemas de particionado

**MBR y GPT son dos esquemas de particionado**

| Característica | MBR | GPT |
|---|---|---|
| Organización | Permite un máximo de 4 primarias.  | Permite más particiones, sin necesitar particiones extendidas |
| Capacidad | Límite habitual de unos 2 TiB con sectores lógicos de 512 bytes | Permite superar ese límite |
| Información de particionado | Tabla principal al inicio del disco | Mantiene estructuras principales y de respaldo |
| Uso habitual | Equipos e instalaciones con organización heredada | Equipos e instalaciones actuales |

En Windows, la implementación habitual de GPT admite **hasta 128 particiones**.

#### Estructuras relacionadas con el arranque

Cuando encendemos el equipo, el firmware inicia un proceso que permite localizar y ejecutar el software encargado de cargar el sistema operativo.

En el arranque tradicional mediante BIOS y MBR, la BIOS carga el código de arranque del MBR. Este inicia una cadena de ejecución que permite llegar al cargador del SO.

En el arranque habitual mediante UEFI y GPT, el firmware ejecuta un archivo de arranque situado en la partición del sistema EFI, normalmente formateada en FAT32.

![](media\sistema_arranque.png)


El **sector de arranque** es el encargado de ceder el control del arranque al SO que tengamos instalado. Si no existiese partición activa o el disco o estuviera dañado mostraría el error de *Operating System not found.*

No debemos confundir el MBR del disco con el sector de arranque de un volumen, que contiene información sobre su sistema de archivos y puede incluir código de arranque.

> Cuando se borra un archivo no se está borrando como tal (a menos que se formatee). En su lugar lo que se hace es borrar su entrada del índice de la tabla de asignación de archivos (lo que viene a ser lo mismo, al final). Al no aparecer en el índice no se podrá encontrar, pero existen herramientas para intentar recuperar dicho archivo que todavía existe físicamente grabado, siempre y cuando no se sobrescriba el sitio en el que estaba grabado (y que ahora figura como vacío en la tabla).


![](media\tabla_fat.png)


💡 *Nota*: En la actualidad en vez de FAT se utilizan los sistemas *NTFS* en Windows o *Ext* en Linux como veremos más adelante.


### Particionado

```note
Las **particiones** de disco sirven para delimitar el espacio del disco que estemos utilizando de forma lógica.
```

Las operaciones de organización del espacio lógico de disco se llevan a cabo mediante herramientas de **particionado** y de **formateo** del SO o con herramientas específicas:
- MS-DOS y versiones de Windows antiguas: se particionaban con el comando fdisk y se formateaban con format.
- Windows modernos (NT, XP, Vista, 7, 8, 10 y 11): incluyen herramientas propias para formatear y particionar los discos como el administrador de discos.
- Unix/Linux y sus distribuciones: utilizan herramientas como fdisk, parted o del entorno gráfico como Gparted.
- Otras utilidades: como Partition Wizard, Partition Magic, Partition Comander, la utilidad de discos en sistemas Mac y muchas más.


#### Particionado MBR

Sistema clásico de organización del disco que permite crear tres tipos diferentes de particiones:
- Partición **primaria**. Solo en ellas se pueden instalar un SO.
- Partición **extendida**.
    - Partición **lógica** (dentro de la extendida)

Máximo de **4 particiones primarias** y tamaño de 2TB por partición o disco.

Las particiones pueden ser **primarias** o **lógicas**. Las particiones **lógicas** se definen dentro de una partición primaria especial denominada partición extendida. 

De esta forma podríamos compartimentar un disco duro de la siguiente forma:

![](media\particionado_mbr.png)

#### Particionado GPT

El sistema llamado **GPT** (o tabla de particiones GUID) es más moderno que MBR y  es el que usan la mayoría de equipos actuales.
- Permite discos de más de **2 TB** y muchas más particiones (128 o más)
- Los datos críticos para el funcionamiento del sistema se almacenan en particiones en lugar de hacerlo en sectores ocultos o no particionados.
- Los discos GPT incluyen tablas de partición principales redundantes y de copia de seguridad a fin de mejorar la integridad de la estructura de datos de la partición.

![](media\particionado_gpt.png)

### Formateo de un disco

```note
La operación de dar formato a una unidad consiste en aplicar un proceso por el que se prepara la superficie o elementos físicos de un disco para recibir datos por primera vez, o en caso de ya haber datos, borrarlos para partir de cero.
```
Es un proceso que se hace de fábrica en los dispositivos nuevos. Habitualmente, cuando hablamos de formatear una unidad nos referimos al **formateo lógico**, mediante el cual se crean las estructuras de un sistema de archivos.

Al formatear una unidad que ya contiene archivos, se pierde el acceso normal a la información anterior. En determinadas circunstancias, los datos pueden recuperarse mediante herramientas especializadas.


⚠️ Para asegurarse que esta información no pueda recuperarse por ningún método, se debe aplicar un borrado seguro o un formateo a bajo nivel repetido varias veces.


Tipos de formateo:

- **Formateo físico o de bajo nivel**: establece la organización física del soporte. En los sistemas actuales, esta preparación se realiza normalmente durante su fabricación. No equivale a un formato completo ni a una sobrescritura con ceros.

- **Formateo lógico o de alto nivel**: crea las estructuras de un sistema de archivos, como NTFS, exFAT o ext4. Sus opciones dependen del sistema operativo y de la herramienta utilizada:  
    - **Formateo rápido**: no realiza una comprobación completo del volumen ni sobreescribe el contenido con lo que tarda poco. Los datos podrían recuperarse, dependiendo del dispositivo y de las operaciones posteriores.
    - **Formateo completo**: crea las estructuras del sistema de archivos y realiza operaciones adicionales de comprobación del volumen. Algunas herramientas escriben ceros. Por tanto, tarda más que el formateo rápido.
- **Borrado seguro o sanitización**: Su objetivo es impedir que la información almacenada pueda recuperarse. Se utiliza, por ejemplo, antes de reutilizar, entregar o retirar un dispositivo que contenga datos confidenciales.


### Formateo lógico de partición

Una vez se crea una partición se debe de aplicar un **formateo lógico** a ésta, con la cual se elige el sistema de archivos (idioma) en el que guardarán los ficheros. 

El formateo lógico establece las estructuras necesarias para:

- Registrar información sobre archivos y directorios.
- Localizar los datos almacenados y organizar los nombres mediante directorios.
- Controlar qué espacio está ocupado y cuál está disponible.

Por ejemplo, la estructura lógica de cada partición si se usa **MBR** es la siguiente:

- **Tabla de archivos (índice)** de la partición/sistema
- El **directorio raíz**
- El **área de datos** (definido por el sistema de archivos)

![](media\estructura_logica.png)

Cada sistema de archivos utiliza sus propias estructuras para organizar los archivos y localizar sus datos dentro de una unidad de almacenamiento.
- **FAT** (File Allocation Table): tabla maestra de archivos utilizada en sistemas como FAT32. 
- **MFT** (Master File Table): tabla maestra de archivos utilizada en NTFS. Contiene registros con información sobre los archivos y directorios, metadatos y la localización de sus datos.
- **Inodos**: estructuras utilizadas en sistemas como ext4. Almacenan los metadatos de los archivos, como su tamaño, propietario y permisos

![](media\formateo_logico.png)

## Sistemas de archivos

```note
Un sistema de archivos establece las reglas y estructuras que permiten organizar archivos y directorios, localizar sus datos y gestionar el espacio de almacenamiento.
```

Los **sistemas de archivos** (*file systems*) estructuran la información guardada en las unidades de almacenamiento. Para que sea posible trabajar en una partición es necesario asignarle previamente un sistema de archivos, que como sabemos se denomina **formateo**.

Existen diversos sistemas de archivos diseñados para un sistema operativo o medio de almacenamiento en concreto:

| Sistema Operativo | Sistema de archivos                         |
| ------------------------- | ----------------------------------- |
| MS-DOS y unidades extraíbles | FAT32, exFAT                    |
| Windows XP, 7, 8, 10, 11     | NTFS, ReFS                       |
| Linux                        | ext2, ext3, ext4, Btrfs, swap    |
| MacOS                        | HFS, HFS+, APFS                  |
| Discos ópticos               | UDF                              |

> Para utilizar un formato, el sistema operativo necesita soporte para leerlo o escribirlo. Pueden admitir varios formatos

Principales **funciones** del sistema de archivos:

- **Organizar**: crear, nombrar y eliminar archivos y directorios.
- **Localizar**: relacionar los archivos con los lugares donde se almacenan sus datos.
- **Gestionar el espacio**: registrar qué zonas están ocupadas y cuáles están disponibles.
- **Mantener metadatos**: guardar información como tamaños, fechas y otros atributos.
- **Controlar el acceso**: aplicar permisos cuando el formato los admite.
- **Facilitar la recuperación y coherencia de datos**: utilizando mecanismos como el journaling.

### Journaling

```note
💡 El **journaling** es un mecanismo que permite mantener la integridad de los datos de un disco ante un evento imprevisto que los pudiera corromper o perder.
```

Cuando guardamos, movemos o eliminamos un archivo, el sistema debe actualizar información sobre sus carpetas y el espacio que ocupa. 
Si el equipo se apaga de repente, algunos cambios pueden quedar incompletos y provocar errores en la organización de los archivos.
El **journaling** utiliza un diario en el que registra información sobre esos cambios. Al volver a arrancar, el sistema consulta ese registro para recuperar una organización correcta.

Ejemplo: si se corta la luz mientras se crea un archivo, el diario ayuda a evitar que queden referencias incorrectas entre el archivo, su carpeta y el espacio asignado.

![](media\journaling.png)

### Sistemas de archivos conocidos 

-  **Sistemas de archivos locales de disco:** 

|         |   |
|---------------------|----------------------------|
| Unix/Linux          | ext2, ext3, ext4, Btrfs    |
| Sistemas Windows    | FAT32, NTFS, ReFS          |
| Mac                 | HFS, HFS+, APFS            |
| Unidades extraíbles | exFAT                     |


-   **Sistemas de archivos de acceso a la red:**

|     |     |
|--------------------------------------|-------|
| Sistemas de archivos distribuidos    | NFS   |
| Sistemas de archivos de compartición | Samba |
| Sistemas de archivos de big Data     | HDFS  |


-   **Sistemas de archivos de propósito especial:**

|                |   |
|--------------------------|---------|
| Discos CD                | ISO9660 |
| Discos DVD               | UDF     |
| Partición de intercambio | Swap    |
| Android                  | F2FS    |

### FAT y exFAT

#### FAT y FAT32 

**FAT** (*File Allocation Table*) es el sistema de archivos más sencillo compatible con prácticamente todos los SO. El sistema **FAT32** es probablemente el más veterano de todos. Su limitación es que **sólo permite guardar archivos de hasta 4 GB** y particiones de hasta 2TB. Es compatible con Windows, MacOS, Linux, y memorias USB.

Las tablas de FAT y el directorio raíz deben almacenarse en una ubicación fija para que se puedan encontrar correctamente los archivos de inicio del sistema.

#### exFAT

Su sustituto o mejora es el sistema **exFAT** utilizado especialmente para unidades de almacenamiento externos ya que permite ficheros de más de 4GB a diferencia del FAT antiguo.

### NTFS

**NTFS** (*New Technology File System*) a diferencia de FAT no tiene ninguna dependencia del hardware subyacente ni ninguna ubicación especial en el disco, como las tablas de FAT. Es utilizado en la actualidad por los sistemas Windows con tamaño de ficheros de hasta 16TB.

Entre sus funciones destacan:

- Permisos: permiten decidir qué usuarios y grupos pueden acceder a archivos y carpetas y qué operaciones pueden realizar.
- Journaling: ayuda a recuperar la organización del sistema de archivos después de una interrupción.
- Compresión: permite reducir el espacio ocupado por determinados archivos.
- Cuotas: permiten limitar el espacio que puede utilizar cada usuario.

### Ext4

En SO **Linux** y la mayoría de móviles **Android**, **ext4** es el sistema de archivos generalmente usado, siendo uno de los más rápidos y eficientes. El sistema de archivos ext4 es capaz de trabajar con volúmenes de gran tamaño, hasta 1 ExaByte y ficheros de tamaño de hasta 16 TB. También permite encriptación.

```warning
Los sistemas previos denominados ext2 y ext3 actualmente están en desuso debido a que son más lentos y pueden producir pérdida de datos al apagar el equipo bajo ciertas condiciones (no tienen *journaling*)
```

![](media\linux_ext4.png)

### APFS

El sistema **APFS** (*Apple File System*) es el sistema de ficheros que supone una mejora importante respecto al veterano **HFS+** hasta 2008 para sistemas operativos basados en MacOS e iOS. Dicho sistema de ficheros está optimizado para unidades flash y estado sólido, con un enfoque principal en la **encriptación**. Los sistemas que utilizan APFS, como los iPhone, son muy difíciles de desencriptar.

![](media\apple_apfs.png)

### ReFS

El sistema de archivos **ReFS** (Resistent File System) es el nuevo sistema de archivos más reciente de Microsoft. Diseñado para sistemas **servidores** con la idea de optimizar la disponibilidad de grandes cantidades de datos y garantizar la integridad de datos mediante “resistencia” a la corrupción de archivos. ReFS fue diseñado para hacer frente a los escenarios de servidores de datos modernos y está adaptado al uso de SSDs en vez de discos duros tradicionales.

ReFS se introdujo con Windows Server 2012 y las últimas versiones de Windows 10 y 11. Incluye tecnologías como Integrity stream y corrección de errores proactiva y mejoras específicas para cargas de trabajo virtualizadas y sensibles al rendimiento.

### Btrfs

**Btrfs** (*B-tree File System*) es el nuevo sistema de archivos para Linux diseñado para ofrecer una gestión avanzada de almacenamiento. 

Introduce características como la toma de instantáneas (snapshots), la compresión transparente de datos, la verificación de integridad mediante sumas de comprobación y el soporte nativo de volúmenes múltiples y subvolúmenes, todo bajo un enfoque de Copy-on-Write (CoW) que mejora la fiabilidad ante fallos


### Resumen

El sistema **FAT32** es el más veterano de todos. Su importante limitación es que sólo permite guardar archivos de hasta 4 GB, por lo que si se quiere guardar un único archivo mayor habrá que formatear con otro sistema de archivos. Su punto positivo es que es compatible con Windows, MacOS, Linux, y viejos USB.

El sistema **extAT** nació posteriormente para cubrir dichas limitaciones para memorias flash y tarjetas SD siendo aún utilizado en la actualidad.

El sistema **NTFS** (New Type File System) es el usado en sistemas Windows (ficheros de hasta 16TB) y permite operaciones de permisos y seguridad avanzadas.

En SO Linux y la mayoría de móviles Android, ext4 es el sistema de archivos generalmente usado, siendo de los más rápidos y eficientes. 

MacOS por otra parte usa su propio sistema denominado *HFS+* que ha evolucionado a **APFS** y tiene su propio sistema de permisos.


## Rutas del sistema de archivos

Existen distintas formas de hacer referencia a un fichero o directorio dentro de la estructura jerárquica del sistema de archivos, dependiendo de en qué parte de la estructura jerárquica se encuentre el archivo o directorio y dónde estemos ubicados nosotros en el sistema de archivos.

En los sistemas de archivos jerárquicos se declara la ubicación de cualquier fichero usando una cadena de texto llamada **ruta** (*path en inglés*)

`C:\\Princip\\Docs\\Word\\practica4.docx`


```tip
Se llama **unidad activa** a la letra que indica la unidad lógica (partición) que corresponde a la unidad física sobre la que el sistema operativo tiene el control o está situado en ese momento.
```

Para poder acceder a un fichero o directorio concreto hay que saber en qué unidad lógica o partición en la que estamos situados; es decir, necesitamos conocer la unidad activa.

Para poder movernos por la estructura de directorios y subdirectorios de la misma unidad o de otra, es necesario saber en qué subdirectorio nos encontramos, es necesario conocer el **directorio activo**.

Existen además dos caracteres comodín que podremos usar:

-   El punto **.** Se refiere al directorio activo sobre el que estemos situados.
-   El doble punto **..** Se referirá al directorio anterior al activo en el árbol de directorios de la unidad activa actual.

En Windows y UNIX/Linux en modo comando (interfaz texto) existen varios tipos de **rutas** (o trayectorias) para referenciar los ficheros y directorios que se encuentran dentro de la estructura del sistema de archivos. Para explicar las rutas, partimos que estamos en siempre en determinada unidad/directorio activo:

1.  **Rutas absolutas.** Con este tipo de trayectorias se pueden identificar ficheros y directorios sin tener en cuenta ni la unidad ni el directorio activo.
    
2.  **Rutas relativas.** Para utilizar estas trayectorias es importante tener en cuenta tanto el directorio activo como la unidad activa.
    
3.  **Rutas semiabsolutas o completas**. Son una combinación de las dos anteriores ya que contienen siempre la unidad lógica a la que referencian, y además contienen referencias a los directorios **.** y **..** dentro de ellas.

### Rutas en sistemas Windows

Partamos de la siguiente ruta de ejemplo para un SO Windows:

    C:\\Users\\Javier\\Documents\\cancion.mp3

En donde:

-   **C:** indica la unidad lógica de almacenamiento en la que se encuentra el archivo.
-   **\\Users\\Javier\\Documents\\** es la ruta del archivo.
-   **cancion** es el nombre del archivo.
-   **.mp3** es la extensión del archivo

```tap
El símbolo **\\** es el utilizado en sistemas **Windows** para separar los nombres de directorios y subdirectorios.
```

`C:\\Users\\Javier\\Desktop`

`C:\\Users\\Javier\\Documents\\archivo.html`

-   Una **ruta semiabsoluta** o completa comenzará siempre con la letra de unidad seguida de dos puntos, por ejemplo C: o D:

`C:\\..\\fichero.txt`

-   Una **ruta relativa** hará referencia a una ubicación que es relativa al
    directorio activo actual.

`..\\Documentos\\archive.html`

### Rutas en sistemas Linux

```tip
>   El símbolo **/ **es el utilizado en sistemas **Unix/Linux **para separar los nombres de directorios y subdirectorios.
```

En Linux el manejo de trayectorias es similar al de Windows.

La importante diferencia es que en Linux <u>no existe la referencia de la letra de unidad</u> como ocurre en Windows.

```tip
Una **ruta** en sistemas Linux es una lista de nombres de directorio separados por el símbolo **/**, seguida por un nombre de directorio o por el nombre de un archivo.
```

`/home/javier/desktop`

`/home/javier/documentos/archivo.txt`

-   Una **ruta relativa** hará referencia a una ubicación que es relativa al directorio activo actual.

`../documentos/file.html`

### Rutas en entornos gráficos

El manejo de rutas en entornos gráficos es más sencilla que en modo comando ya que los exploradores de archivos de los distintos sistemas operativos facilitan la navegación y la operativa general sobre el árbol de directorios de forma abstracta.

### Rutas web (URL)

Las rutas web, conocidas también como URL son diferentes a las que podamos usar localmente dentro del sistema de archivos de nuestro ordenador, aunque guardan ciertas similitudes y conviene conocerlas.

Una **URL** típica puede ser del tipo:

http://es.wikipedia.org:80/wiki/Special:Search?search=tren&go=Go

En donde

-   http es el protocolo.
-   es.wikipedia.org es el anfitrión.
-   80 es el número de puerto de red en el servidor (*puerto por defecto*).
-   /wiki/Special:Search es la ruta de recurso.
-   ?search=tren&go=Go es la cadena de búsqueda (opcional).

## Cifrado de datos

El cifrado de datos en discos es una técnica de seguridad empleada por los sistemas operativos modernos para proteger la información almacenada en dispositivos de almacenamiento, como discos duros, unidades de estado sólido (SSD) o incluso unidades extraíbles (USB).

Esta técnica convierte los datos legibles en un formato codificado, denominado texto cifrado, utilizando algoritmos criptográficos, de modo que solo las personas o sistemas con la clave adecuada puedan descifrar y acceder a los datos originales.

Los sistemas operativos, como Windows, macOS o distribuciones de Linux, implementan cifrado de discos de forma nativa para asegurar la privacidad de los datos. Entre las herramientas más comunes están:

- BitLocker (Windows)
- FileVault (macOS)
- LUKS (Linux)
- File-Based Encryption (Android)

### Cifrado en móviles Android e iOS

Los teléfonos móviles actuales incorporan mecanismos de cifrado que protegen fotografías, mensajes, documentos y otros datos personales:
- **Android**: utiliza cifrado basado en archivos, FBE. El PIN, patrón o contraseña participa en la protección del acceso a los datos.
- **iPhone (iOS)**: utiliza Data Protection, que combina claves protegidas por el dispositivo con el código de desbloqueo.

En ambos casos, la huella dactilar y el reconocimiento facial facilitan el acceso, pero no sustituyen completamente al PIN o la contraseña.

![](media\cifrado_android_ios.png)

Aunque el cifrado proporciona una importante protección, tiene algunas limitaciones:

- **No protege frente a todos los ataques**: si un equipo está desbloqueado y un atacante consigue acceder a él, podría consultar los archivos.
- No sustituye a las **copias de seguridad**: si se avería el disco o se pierden los datos, el cifrado no permite recuperarlos.
- Es necesario conservar las claves de recuperación: si se pierde la contraseña y no se dispone de un método de recuperación válido, los archivos cifrados pueden resultar inaccesibles incluso para su propietario.
Por tanto, el cifrado es especialmente útil para proteger la información almacenada en dispositivos perdidos o robados, pero debe combinarse con otras medidas de seguridad.

En casos de delitos informáticos, si un dispositivo se quiere utilizar como prueba, está apagado o bloqueado, y utiliza un sistema de cifrado robusto, los investigadores pueden encontrar dificultades para acceder a su contenido, incluso utilizando herramientas especializadas de informática forense.

## Almacenamiento en red local

```note
El **almacenamiento en red local** busca habilitar uno o múltiples discos duros en una red de forma que los datos que allí se almacenen permanezcan accesibles a todos los dispositivos autorizados que quieran utilizarlos.
```

Veremos los siguientes tipos de almacenamiento en red local:

-  **NAS** (Network Attached Storage)
-  **SAN** (Storage Area Network)

### NAS

En redes locales se suele utilizar como un tipo de almacenamiento el sistema **NAS**, de las siglas en inglés de *Network Attached Storage* o almacenamiento conectado en red, suele ser el elegido por las pequeñas empresas y por los usuarios para centralizar sus archivos y copias de seguridad.

Los sistemas de almacenamiento NAS se conectan directamente al router o punto de acceso de la red y cuentan con entidad propia dentro de ella.

Su configuración y gestión se realiza a través del protocolo TCP/IP por lo que es posible acceder a los datos que contiene desde cualquier lugar y desde cualquier navegador de internet.

Usado sobre todo para hogares y pequeñas y medianas empresas.

![esquema NAS](media/1d730f43094a578fda8444268a8d5668.jpeg)

![esquema NAS](media/b56101107cf9e90cb672e9e814e4426e.jpeg)

### SAN

El sistema de almacenamiento en red tipo **SAN** o *Storage Area Network*, es el sistema de almacenamiento en red más complejo. Es el más utilizado entre las grandes empresas y menos entre particulares.

Este tipo de almacenamiento consiste en conectar una serie de **discos duros** a una controladora que suma sus capacidades formando un espacio de almacenamiento global. Después, este sistema se conecta a uno o varios **servidores** que se encarga de gestionar los datos que se almacenan en el espacio común a través de **switches**.

Se pueden configurar centros de datos que virtualmente forman una sola unidad, en distintas localizaciones geográficas, por lo que se reduce el riesgo de pérdida de datos por incendios o desastres naturales. Esto lo convierte en el sistema de almacenamiento ideal para los servicios que ofrecen **almacenamiento en la nube** que estudiaremos más adelante.

![esquema SAN](media/f2cff391d12580b8756dcb0966cb5f8d.jpeg)

### Comparativa entre NAS y SAN

|                      | **NAS**                      | **SAN**                    |
|----------------------|------------------------------|----------------------------|
| Tipo de datos        | Archivos compartidos         | Datos a nivel de bloque    |
| Cableado utilizado   | LAN                          | Fibra                      |
| Clientes principales | Usuarios finales             | Servidores de aplicaciones |
| Acceso a disco       | A través del dispositivo NAS | Acceso directo             |
| Uso                  | Hogares y pymes              | Grandes empresas           |


![esquema comparativa NAS y SAN](media/7422676a81d0667a44bc7bcaa0210332.png)