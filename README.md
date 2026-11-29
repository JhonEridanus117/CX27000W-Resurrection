# CX27000W Resurrection

### Windows ARM64 installation guide — Snapdragon 7c Gen 1 (SC7180)

---

## So... ¿querés formatear la CX27000W y te estás volviendo loco?

Acompañame a ver esta feliz historia de cómo, haciendo un quilombo bien estructurado, vas a poder formatear esa cagada. xD

Esta guía documenta el procedimiento que conseguimos hacer funcionar para instalar Windows ARM64 en la CX27000W, incluyendo la preparación de las imágenes de instalación y la inyección de los drivers necesarios.

El objetivo es ahorrarte las semanas de experimentación que nos costó encontrar una combinación funcional.

## 1. Antes de empezar

### ¿Qué versión de Windows instalar?

Para este dispositivo recomendamos únicamente dos alternativas:

**Opción 1 — Windows 11 ARM oficial**

Es la alternativa oficial de Microsoft. Sin embargo, debido a los recursos limitados de la CX27000W, no es nuestra opción recomendada.

**Opción 2 — Tiny11 ARM**

Es nuestra opción recomendada. Ofrece una instalación más liviana y permite aprovechar mejor los recursos disponibles del dispositivo.

Tiny11 ARM cuenta con una única ISO de esta versión que utilizamos como referencia para esta guía.

**Importante:** existe una herramienta de los desarrolladores de Tiny11 que permite modificar otras imágenes de Windows, pero no la incluimos en este procedimiento. No hemos probado su funcionamiento ni verificado los resultados de las imágenes generadas.

Para evitar instalaciones defectuosas, recomendamos utilizar una de las dos alternativas anteriores.

### Después de instalar Windows

Independientemente de cuál de las dos alternativas elijas, recomendamos utilizar:

[Win11Debloat — GitHub](https://github.com/raphire/win11debloat)

Esta herramienta permite realizar ajustes adicionales y eliminar componentes innecesarios después de la instalación.

---

## 2. Preparación

### ¡ATENCIÓN!

Esta guía utiliza una estructura de carpetas específica.

La carpeta `Fix` debe estar ubicada directamente en `C:\`.

Si descargaste el paquete de esta guía, extraé su contenido directamente en la raíz del disco C.

La estructura esperada es:

```text
C:\
└── Fix\
    ├── WinPE\
    ├── driversb\
    ├── driversw\
    └── mount\
```

**NO CONTINÚES SI LA CARPETA FIX NO ESTÁ EN C:\**

### Identificación de los drivers

Esta guía utiliza dos paquetes de controladores diferentes. No son intercambiables.

| Carpeta | Procedencia | Utilización |
|---|---|---|
| `driversb` | Qualcomm Reference Drivers (WOA Project) | boot.wim |
| `driversw` | Paquete oficial proporcionado por el fabricante | install.wim y Windows instalado |

**IMPORTANTE:** si ya tenés Windows instalado y solamente necesitás los drivers, utilizá los que están en:

`C:\Fix\driversw`

NO UTILICES LOS DE `C:\Fix\driversb` PARA WINDOWS YA INSTALADO.

### 2.1. Descargar y preparar Windows

Descargá la ISO de Windows ARM64 que quieras instalar.

Prepará un pendrive utilizando Rufus con la siguiente configuración:

| Configuración | Valor |
|---|---|
| Esquema de partición | GPT |
| Sistema de archivos | NTFS |
| Arquitectura | ARM64 |

**¡MUY IMPORTANTE! El sistema de archivos debe ser NTFS.**

### 2.2. Preparar los archivos de instalación

Una vez preparado el pendrive, dirigite a la carpeta `Sources`.

Cortá los siguientes archivos:

- `boot.wim`
- `install.wim`

Pegalos dentro de:

`C:\Fix\WinPE`

**Nota:** si no encontrás `install.wim`, pero sí `install.esd`, copiá ese archivo a `C:\Fix\WinPE`. Más adelante vamos a convertirlo.

### 2.3. Abrir CMD como administrador

Presioná:

`Windows + R`

Escribí:

```cmd
cmd
```

Y presioná:

`Ctrl + Shift + Enter`

Esto abrirá una consola CMD con permisos de administrador.

A partir de acá vamos a trabajar con DISM para modificar las imágenes de Windows.

---

## 3. Modificar BOOT.WIM

### Créditos

Esta parte de la guía no habría sido posible sin los drivers de referencia proporcionados por:

[WOA Project — Qualcomm Reference Drivers](https://github.com/WOA-Project/Qualcomm-Reference-Drivers)

¡Muchísimas gracias!

Sin estos drivers no habríamos podido iniciar correctamente el instalador de Windows.

Los drivers proporcionados por el fabricante provocaban BSOD durante el inicio del instalador. Después de numerosas pruebas, encontramos que la solución era utilizar los drivers Qualcomm de referencia en `boot.wim` y reservar los del fabricante para `install.wim`.

### 3.1. Consultar los índices de boot.wim

Ejecutá:

```cmd
dism /Get-WimInfo /WimFile:C:\Fix\WinPE\boot.wim
```

Esto mostrará los índices disponibles dentro de la imagen.

### 3.2. Montar boot.wim

Vamos a montar el primer índice:

```cmd
dism /Mount-Wim /WimFile:C:\Fix\WinPE\boot.wim /index:1 /MountDir:C:\Fix\mount
```

### 3.3. Inyectar los drivers

Ahora incorporamos los drivers Qualcomm de referencia:

```cmd
dism /Image:C:\Fix\mount /Add-Driver /Driver:C:\Fix\driversb /Recurse
```

### 3.4. Desmontar y guardar los cambios

Ejecutá:

```cmd
dism /Unmount-Wim /MountDir:C:\Fix\mount /Commit
```

### 3.5. Repetir para todos los índices

**¡ATENCIÓN!** Si `boot.wim` contiene más de un índice, es necesario repetir el procedimiento para TODOS ellos.

Por ejemplo:

- Primer índice: `/index:1`
- Segundo índice: `/index:2`

Para cada índice hay que realizar la secuencia completa:

1. Montar la imagen.
2. Inyectar los drivers.
3. Desmontar y guardar los cambios.

**IMPORTANTE:** trabajá con los índices de manera secuencial. No montes otro índice hasta haber terminado de procesar el anterior.

---

## 4. Modificar INSTALL.WIM

Ahora vamos a trabajar con la imagen que contiene el propio sistema operativo.

A diferencia de `boot.wim`, acá utilizaremos los drivers proporcionados por el fabricante.

### 4.1. Consultar los índices de install.wim

Ejecutá:

```cmd
dism /Get-WimInfo /WimFile:C:\Fix\WinPE\install.wim
```

Si tu archivo todavía tiene extensión `.esd`, reemplazá `install.wim` por `install.esd` en el comando.

**Nota sobre los índices:**

Normalmente `install.wim` contiene un único índice.

Sin embargo, si descargaste una ISO multipack que incluye distintas ediciones de Windows, puede contener varios.

En ese caso, no hace falta trabajar con todos los índices como hicimos con `boot.wim`. Solamente necesitamos seleccionar el índice correspondiente a la edición de Windows que queremos instalar.

### 4.2. ¿Tenés install.esd? Vamos a convertirlo.

Si tu ISO contiene `install.esd` en lugar de `install.wim`, primero tenemos que convertirlo.

Ejecutá:

```cmd
dism /Export-Image /SourceImageFile:C:\Fix\WinPE\install.esd /SourceIndex:1 /DestinationImageFile:C:\Fix\WinPE\install.wim /Compress:max /CheckIntegrity
```

**IMPORTANTE:** si `install.esd` contiene varios índices, reemplazá `/SourceIndex:1` por el índice correspondiente a la versión de Windows que vas a instalar.

Al exportar solamente el índice elegido, el nuevo `install.wim` contendrá esa imagen seleccionada. Para los pasos siguientes utilizaremos `/index:1`.

### 4.3. Montar install.wim

Montamos la imagen:

```cmd
dism /Mount-Wim /WimFile:C:\Fix\WinPE\install.wim /index:1 /MountDir:C:\Fix\mount
```

### 4.4. Inyectar los drivers

Ahora incorporamos los drivers oficiales del fabricante:

```cmd
dism /Image:C:\Fix\mount /Add-Driver /Driver:C:\Fix\driversw /Recurse
```

**¡ATENCIÓN!** En esta etapa utilizamos `driversw`, NO `driversb`.

### 4.5. Desmontar y guardar los cambios

Ejecutá:

```cmd
dism /Unmount-Wim /MountDir:C:\Fix\mount /Commit
```

¡Listo! Ya tenemos los drivers del fabricante incorporados a la imagen de Windows.

---

## 5. Actualizar los archivos del pendrive

Después de completar todos los pasos anteriores, dentro de:

`C:\Fix\WinPE`

Deberíamos tener los siguientes archivos:

- `boot.wim`
- `install.wim`

Ambos contienen ahora los drivers necesarios para realizar la instalación.

Solamente queda actualizar el pendrive.

**IMPORTANTE: ESTA VEZ TENÉS QUE COPIAR LOS ARCHIVOS, NO CORTARLOS.**

Copiá ambos archivos y pegálos dentro de la carpeta `Sources` del pendrive, reemplazando los originales.

Una vez finalizado el proceso, ya tenemos nuestro instalador de Windows preparado para la CX27000W.

---

## 6. Iniciar el pendrive (Boot USB)

Llegó el momento de la verdad.

Conectá el pendrive a la CX27000W.

### Procedimiento

1. Encendé la notebook.
2. Mantené presionada la tecla `FN`.
3. Mientras mantenés `FN`, presioná repetidamente `F2`.
4. Esto abrirá el menú `BDS Menu`.

Una vez dentro del menú:

1. Utilizá las flechas del teclado para seleccionar `Disable Secure Boot`.
2. Presioná `Enter`.
3. Presioná la flecha hacia arriba y confirmá con `Enter`.
4. Bajá hasta `Boot USB First`.
5. Presioná `Enter`.
6. Presioná la flecha hacia arriba y confirmá con `Enter`.
7. Finalmente, seleccioná `Reboot` y presioná `Enter`.

**Nota:** las opciones `Disable Secure Boot` y `Boot USB First` funcionan como interruptores (ON/OFF). El procedimiento anterior parte de la configuración de fábrica del dispositivo.

La CX27000W se reiniciará y debería iniciar desde el pendrive USB.

¡Ahora sí! Ya podés comenzar con la instalación de Windows.

---

## 7. Adaptación del procedimiento a otros dispositivos ARM64

Aunque esta guía fue desarrollada y probada específicamente para la CX27000W (Qualcomm Snapdragon 7c Gen 1 / SC7180), el método de preparación e inyección de controladores puede adaptarse a otras notebooks ARM64 que presenten problemas similares durante la instalación de Windows.

Para hacerlo, es necesario conseguir los controladores compatibles con el hardware del nuevo dispositivo y mantener la misma separación utilizada en esta guía.

### 7.1. Identificar y conseguir los controladores

1. **Identificar el procesador (SoC):** determinar el modelo exacto de plataforma ARM utilizada por la notebook.

2. **Obtener los controladores de referencia (`driversb`):** para plataformas Qualcomm compatibles, consultar el repositorio [WOA-Project / Qualcomm Reference Drivers](https://github.com/WOA-Project/Qualcomm-Reference-Drivers) y localizar los controladores correspondientes al SoC del dispositivo. Estos se utilizarán para preparar el entorno de instalación mediante su inyección en `boot.wim`.

3. **Obtener los controladores oficiales del fabricante (`driversw`):** contactar al fabricante de la notebook y solicitar el paquete de controladores para Windows ARM64 correspondiente al modelo exacto. Estos se utilizarán para preparar la imagen de Windows mediante su inyección en `install.wim` y para instalar los controladores en un sistema Windows ya instalado.

**Importante:** el repositorio de WOA-Project contiene controladores de plataformas Qualcomm seleccionadas. No todos los procesadores ARM están contemplados y la compatibilidad debe verificarse para cada dispositivo. En plataformas que no sean Qualcomm será necesario encontrar una fuente alternativa de controladores de referencia compatibles.

### 7.2. Preparar y extraer los controladores

Los paquetes obtenidos para otros dispositivos pueden distribuirse en distintos formatos. Antes de utilizarlos, es necesario extraerlos para que los archivos de controlador queden disponibles para DISM.

- **`driversb` (WOA-Project):** los paquetes Qualcomm Reference Drivers se distribuyen en formato `.cab`. Es necesario extraer su contenido.
- **`driversw` (fabricante):** los controladores oficiales pueden venir en formato `.cab`, `.zip` o directamente como carpetas descomprimidas. En los dos primeros casos, será necesario extraerlos.

#### Extracción automática de archivos CAB

Para extraer automáticamente los archivos CAB de una carpeta y sus subcarpetas, se puede utilizar PowerShell.

Abrí PowerShell dentro de la carpeta donde descargaste los paquetes y ejecutá:

```powershell
$dest = "C:\Drivers_Extraidos"
New-Item -ItemType Directory -Force $dest | Out-Null

$i = 0
Get-ChildItem -Path . -Filter *.cab -File -Recurse | ForEach-Object {
    $i++
    $out = Join-Path $dest ("{0:D3}_{1}" -f $i, $_.BaseName)
    New-Item -ItemType Directory -Force $out | Out-Null
    expand.exe -F:* $_.FullName $out
}
```

El comando busca todos los archivos `.cab`, incluso dentro de subcarpetas, y crea una carpeta independiente para cada paquete extraído dentro de `C:\Drivers_Extraidos`.

Los archivos `.zip` pueden extraerse utilizando el explorador de Windows o una herramienta compatible. Si el fabricante ya proporciona los controladores descomprimidos, no es necesario realizar ninguna extracción adicional.

### 7.3. Organizar los controladores

Una vez extraídos los paquetes, copiar los archivos y carpetas correspondientes a las ubicaciones de trabajo:

- **`driversb`:** controladores de referencia destinados a `boot.wim`.
- **`driversw`:** controladores oficiales del fabricante destinados a `install.wim` y al sistema Windows ya instalado.

Mantener esta separación es fundamental. Los dos paquetes cumplen funciones diferentes y no deben intercambiarse.

### 7.4. Aplicar el procedimiento de instalación

Una vez preparados los controladores, se puede reutilizar el procedimiento de esta guía:

- Sección 3: modificar `boot.wim` utilizando `driversb`.
- Sección 4: modificar `install.wim` utilizando `driversw`.
- Sección 5: actualizar los archivos del pendrive.

**Nota:** los controladores incluidos en este repositorio para la CX27000W ya se encuentran descomprimidos y organizados. Los procedimientos de extracción y adaptación anteriores son una referencia para quienes quieran aplicar este método a otros dispositivos. Si partimos de un windows funcional, se pueden utilizar herramientas como Double Driver para crear un backup de TODOS los drivers y evitar contactar al fabricante.

El objetivo es que esta guía pueda servir como punto de partida para otros técnicos y usuarios que necesiten preparar una instalación de Windows ARM64 en dispositivos cuyos controladores no estén incluidos en las imágenes ISO disponibles.

---

## 8. Créditos y agradecimientos

Esta guía es el resultado de numerosas pruebas, errores y experimentación con la CX27000W.

Agradecimientos especiales a:

- [WOA Project — Qualcomm Reference Drivers](https://github.com/WOA-Project/Qualcomm-Reference-Drivers), por los drivers de referencia que permitieron iniciar el instalador.
- El fabricante de la CX27000W, por proporcionar finalmente el paquete oficial de drivers.
- [raphire — Win11Debloat](https://github.com/raphire/win11debloat), por la herramienta de optimización posterior a la instalación.

Si esta guía te ahorró horas de dolores de cabeza, misión cumplida.

**Good luck, Commander.**

*WE WILL HOLD THE LINE.*
