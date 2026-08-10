<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/W13HRdGS/logo.jpg' border='0' alt='logo'></a>






# Manual de Instalación y Transferencia a la Impresora 3D
**Proyecto:** Prótesis Mecánica Impresa en 3D (`protesis de pie` / Brazo y Muñeca)  
**Entorno de Trabajo:** Autodesk Fusion 360 → Software Laminador (Slicer) → Memoria USB → Impresora 3D  

---

## 1. Introducción
Este manual describe el procedimiento paso a paso para transferir los modelos tridimensionales diseñados en **Autodesk Fusion 360** hacia la impresora 3D utilizando una **memoria USB**. El objetivo es garantizar que las piezas se preparen, procesen e instalen correctamente en la máquina de fabricación aditiva sin errores mecánicos ni de lectura.

---

## 2. Requisitos Previos e Insumos

Antes de comenzar el proceso de transferencia e instalación, asegúrese de contar con los siguientes elementos:

* **Archivos CAD:** Proyecto máster abierto en Autodesk Fusion 360.
* **Software Laminador (Slicer):** UltiMaker Cura, PrusaSlicer o similar instalado en la computadora.
* **Unidad de Almacenamiento:** Memoria USB (formateada preferiblemente en sistema de archivos **FAT32**).
* **Equipo de Fabricación:** Impresora 3D FDM lista para operar.
* **Material:** Rollo de filamento (PLA+ / PETG) colocado en el soporte de la máquina.

---

## 3. Procedimiento Paso a Paso: Del CAD a la Memoria USB

### Paso 1: Exportar el Modelo desde Autodesk Fusion 360
1. Abra el proyecto en Fusion 360 (`protesis de pie` o modelo de brazo).
2. En el **Navegador de Diseño** (panel izquierdo), despliegue la carpeta **Cuerpos (Bodies)**.
3. Identifique la pieza específica que desea imprimir (ejemplo: `Cuerpo1`, `Cuerpo2`, etc.).
4. Haga clic derecho sobre el cuerpo seleccionado y elija la opción **Guardar como malla (Save as Mesh)**.
5. En la ventana emergente, configure los siguientes valores:
   * **Formato:** `STL (Binario)` o `3MF`.
   * **Estructura de Red:** Malla única.
   * **Refinamiento:** `Alto (High)` para no perder detalles de la curvatura.
6. Haga clic en **Aceptar** y guarde el archivo en una carpeta de su computadora con un nombre claro (ejemplo: `Pie_Base_Cuerpo1.stl`).

---

### Paso 2: Importar y Preparar la Pieza en el Software Laminador (Slicer)
1. Abra su programa laminador (por ejemplo, **UltiMaker Cura** o **PrusaSlicer**).
2. Arrastre el archivo `.stl` exportado desde su computadora hacia la mesa virtual del programa.
3. **Orientar la pieza:** Utilice la herramienta de rotación para colocar la superficie más plana o ancha pegada a la base. Esto evita el uso excesivo de soportes y mejora la adherencia.
4. **Configurar parámetros de corte:**
   * **Altura de Capa:** `0.2 mm`.
   * **Relleno (Infill):** `30%` a `50%` (Patrón Giroide o Cúbico para dar resistencia mecánica a la prótesis).
   * **Grosor de Paredes:** `4` a `5` líneas de pared.
   * **Temperatura:** Boquilla a `210°C - 235°C` y Cama a `60°C` (según el tipo de filamento).
5. Haga clic en el botón **Segmentar (Slice)**. El programa calculará el tiempo de impresión, la cantidad de material y la trayectoria que seguirá la máquina.

---

### Paso 3: Exportar el Archivo `.gcode` a la Memoria USB
1. Conecte la **Memoria USB** en un puerto disponible de su computadora.
2. En el software laminador, una vez completada la segmentación, presione el botón **Guardar en unidad extraíble (Save to Removable Drive)** o seleccione **Exportar G-Code**.
3. Seleccione la raíz de la memoria USB como destino.
4. Verifique que el archivo generado tenga la extensión **`.gcode`** (este es el archivo ejecutable que contiene todas las coordenadas numéricas que la impresora 3D puede leer).
5. Expulse la memoria USB de la computadora de forma segura desde el sistema operativo para evitar la corrupción de datos.

---

## 4. Instalación del Archivo en la Impresora 3D y Puesta en Marcha

### Paso 4: Carga y Selección del Archivo en la Máquina
1. Asegúrese de que la impresora 3D esté encendida.
2. Inserte la **memoria USB** en el puerto USB ubicado en la parte frontal o lateral de la impresora 3D.
3. En la pantalla LCD o táctil de la máquina, navegue hasta el menú principal y seleccione la opción **Imprimir (Print)** o **Imprimir desde USB (Print from USB)**.
4. Busque en la lista de archivos el nombre de su pieza (ejemplo: `Pie_Base_Cuerpo1.gcode`) y selecciónelo.

---

### Paso 5: Inicio y Supervisión de la Impresión
1. Presione **Confirmar / Iniciar**. La impresora comenzará automáticamente la fase de precalentamiento (Boquilla y Cama Caliente).
2. Cuando la máquina alcance las temperaturas configuradas, el cabezal se moverá al punto de origen (Home) y comenzará a extruir la primera capa de plástico.
3. **Supervisión de la Primera Capa (Crucial):** Permanezca junto a la máquina durante los primeros 5 minutos para verificar que la primera capa se adhiera perfectamente a la cama y no existan desprendimientos.
4. Una vez finalizada la impresión, espere a que la cama caliente se enfríe antes de retirar la pieza con ayuda de una espátula.

---

## 5. Cuadro de Diagnóstico y Errores de Transferencia

| Problema | Causa Posible | Solución |
| :--- | :--- | :--- |
| **La impresora no lee la memoria USB.** | La memoria USB tiene un formato no compatible (ej. NTFS/exFAT) o tiene más de 32 GB. | Formatee la memoria USB en formato **FAT32** o use una memoria de menor capacidad (8 GB - 16 GB). |
| **El archivo no aparece en la pantalla.** | El archivo se guardó como `.stl` en lugar de `.gcode`, o el nombre tiene caracteres especiales/símbolos. | Asegúrese de haber presionado "Segmentar (Slice)" y guardado el archivo `.gcode`. Renombre el archivo usando solo letras simples sin acentos. |
| **La impresión se detiene a la mitad.** | Corrupción de datos al retirar la USB de la computadora sin expulsarla. | Vuelva a segmentar en el Slicer, expulse la memoria USB de forma segura e intente imprimir nuevamente. |

---

## 6. Registro de Control de Instalación

* **Software CAD Utilizado:** Autodesk Fusion 360
* **Software Laminador:** UltiMaker Cura / PrusaSlicer
* **Formato de Transferencia:** Memoria USB (FAT32) / Archivo `.gcode`
* **Responsable del Proceso:** _[Todo el equipo es responsable de poyecto]_