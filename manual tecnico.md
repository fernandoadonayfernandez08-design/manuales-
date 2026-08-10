<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/W13HRdGS/logo.jpg' border='0' alt='logo'></a>




# Manual Técnico de Arquitectura de Ensamblaje y Fabricación 3D
**Proyecto:** Prótesis Mecánica Impresa en 3D (`protesis de pie`)  
**Entorno de Modelado CAD:** Autodesk Fusion 360  
**Flujo de Manufactura:** CAD → Mesh (.STL/.3MF) → Software Laminador (Slicer) → Código G (.gcode) → Memoria USB  

---

## 1. Arquitectura de Componentes y Cuerpos en Fusion 360

El modelo tridimensional se estructuró dentro del archivo maestro `protesis de pie` en Autodesk Fusion 360 mediante el uso de **múltiples cuerpos independientes (Bodies)** situados en el Navegador de Diseño. Esta metodología modular permite trabajar, modificar y exportar cada pieza de forma individualizada antes del ensamblaje físico.

## 2. Descripción Mecánica del Ensamblaje

Basado en la jerarquía del diseño, el ensamblaje consta de tres módulos clave alineados para resistir cargas verticales:

1. **Base Inferior de Apoyo (Cuerpo 1):** Bloque rígido con alojamiento interno trapezoidal y pines/cilindros superiores diseñados para la distribución de peso.
2. **Estructura Flexible en "C" / Ballesta (Cuerpo 2):** Pieza principal de flexión anatómica fabricada con curvatura ergonómica para absorción de impactos en el paso.
3. **Módulo Superior de Acople (Cuerpo 3 y 6):** Placa de cierre que incorpora pernos de alineación e interfaz de conexión cónica/trapezoidal para el tubo o encaje.

---

## 3. Flujo de Trabajo Técnico: Del Modelo 3D a la Impresora (Paso a Paso)

A continuación se detalla el proceso técnico ejecutado para transferir la arquitectura virtual desde Autodesk Fusion 360 hasta la fabricación física mediante la memoria USB en la impresora 3D.

### Paso 1: Exportación desde Autodesk Fusion 360
1. En el **Navegador** de Fusion 360, desplegamos la carpeta **Cuerpos**.
2. Hacemos clic derecho sobre el cuerpo a fabricar (por ejemplo, `Cuerpo2`) y seleccionamos **Guardar como malla / Save as Mesh**.
3. Configuración de exportación:
   * **Formato:** `.STL` (Binary) o `.3MF`.
   * **Refinamiento:** Alto (High) para asegurar contornos suaves en las curvas de la prótesis.
4. Guardamos el archivo con un nombre descriptivo en nuestra computadora (ejemplo: `Pie_Ballesta_Cuerpo2.stl`).

---

### Paso 2: Procesamiento y Laminado en el Software Slicer (UltiMaker Cura / PrusaSlicer)
Una vez obtenido el archivo `.STL`, abrimos nuestro software laminador (por ejemplo, **UltiMaker Cura** o **PrusaSlicer**) para traducir la geometría en coordenadas de impresión:

1. **Importación:** Arrastramos el archivo `.STL` al lienzo del programa.
2. **Orientación de la Pieza:** Giramos la pieza para posicionar la superficie más plana sobre la cama de impresión, asegurando máxima adherencia y reduciendo el uso de soportes.
3. **Ajuste de Parámetros de Impresión:**
   * **Altura de Capa (Layer Height):** `0.2 mm` (equilibrio entre velocidad y resistencia).
   * **Relleno (Infill):** `30%` a `50%` con patrón *Giroide* o *Cúbico* para mayor resistencia estructural.
   * **Paredes / Perímetros:** `4 a 5 líneas` (crucial para piezas que soportarán carga mecánica).
   * **Material:** PETG o PLA+ (temperatura de boquilla entre 210°C y 240°C según el filamento).
4. **Laminado (Slice):** Presionamos el botón **Segmentar / Slice**. El programa procesará el objeto y generará las rutas que seguirá el cabezal de la impresora 3D.

---

### Paso 3: Generación e Importación del Archivo `.gcode` a la Memoria USB
1. Insertamos la **Memoria USB** (o tarjeta SD) en el puerto de la computadora.
2. En el software laminador, tras completar el proceso de segmentación, hacemos clic en el botón **Guardar en unidad extraíble / Save to Removable Drive**.
3. El programa guardará automáticamente un archivo con extensión **`.gcode`** (el cual contiene todas las instrucciones de temperatura, velocidad, coordenadas X-Y-Z y extrusión que entiende la máquina).
4. Expulsamos la memoria USB de forma segura desde el sistema operativo.

---

### Paso 4: Carga y Fabricación en la Impresora 3D
1. Conectamos la **memoria USB** en el puerto frontal o lateral de la impresora 3D.
2. Encendemos la máquina y nos desplazamos por la pantalla LCD/Táctil hasta la opción **Print from USB / Imprimir desde USB**.
3. Seleccionamos el archivo `.gcode` correspondiente a la pieza (ejemplo: `Pie_Ballesta_Cuerpo2.gcode`).
4. Verificamos que la impresora comience el calentamiento de la boquilla (Hotend) y de la cama caliente (Heatbed), iniciando la fabricación capa por capa de la pieza.

---

## 4. Control de Versiones y Responsables

* **Software de Diseño CAD:** Autodesk Fusion 360 (Licencia Educativa)
* **Software de Laminado:** UltiMaker Cura / PrusaSlicer / Bambu Studio
* **Formatos de Archivo Manejados:** `.f3d` (Master CAD), `.stl` (Malla 3D), `.gcode` (Instrucciones de Máquina)
* **Equipo Responsable:** _[Nombre de los integrantes del proyecto]_