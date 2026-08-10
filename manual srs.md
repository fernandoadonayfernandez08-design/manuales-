<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/W13HRdGS/logo.jpg' border='0' alt='logo'></a>




---

# Especificación de Requisitos del Sistema (SRS)
**Proyecto:** Prótesis Mecánica Impresa en 3D (`protesis de pie` / Brazo y Muñeca)  
**Estándar:** Basado en IEEE 830 / ISO/IEC/IEEE 29148  
**Herramientas:** Autodesk Fusion 360, Laminador Slicer, Impresora 3D  

---

## 1. Introducción

### 1.1 Propósito del Documento
El propósito de este documento de Especificación de Requisitos del Sistema (SRS) es definir formalmente las especificaciones mecánicas, arquitectónicas, de software CAD/CAM y de fabricación física para los prototipos de prótesis desarrollados en Autodesk Fusion 360 y procesados para impresión 3D.

### 1.2 Alcance del Sistema
El sistema abarca la cadena completa de desarrollo de una prótesis mecánica articulada:
* **Diseño Digital (CAD):** Modelado paramétrico de componentes independientes en Autodesk Fusion 360.
* **Procesamiento CAM/Laminado:** Mapeo de malla `.STL` a código de control numérico `.gcode` mediante software laminador.
* **Manufactura Física:** Fabricación aditiva capa por capa en impresora 3D mediante memoria USB.
* **Operación Final:** Ensamble mecánico manual para soporte y asistencia en actividades básicas del usuario.

### 1.3 Referencias
* Estándar IEEE 830-1998 para Especificación de Requisitos de Software/Sistemas.
* Documentación oficial de Autodesk Fusion 360 API & Parametric Modeling.
* Manuales de operación de laminado en UltiMaker Cura / PrusaSlicer.

---

## 2. Descripción General del Sistema

### 2.1 Perspectiva del Producto
El sistema es una solución mecatrónica/mecánica modular no invasiva. No depende de sistemas complejos de procesamiento en la nube para su funcionamiento, sino de un flujo de diseño paramétrico que permite adaptar las dimensiones físicas del modelo 3D antes de la impresión.

### 2.2 Funciones Principales del Sistema
* **Soporte Estructural y Distribución de Carga:** Absorción de impactos mecánicos mediante geometría en ballesta/Cuerpos articulados.
* **Flexibilidad Paramétrica:** Modificación de diámetros, tolerancias y longitudes directamente desde el árbol de diseño de Fusion 360.
* **Intercambiabilidad de Módulos:** Posibilidad de reimprimir partes individuales (Cuerpo 1, Cuerpo 2, etc.) en caso de desgaste sin rehacer todo el ensamble.

### 2.3 Características de los Usuarios
* **Diseñadores/Técnicos CAD:** Encargados de ajustar variables en Fusion 360 y exportar las mallas `.STL`.
* **Operadores de Impresión:** Responsables de configurar el laminador, transferir el archivo `.gcode` a la memoria USB y calibrar la impresora 3D.
* **Usuario Final / Paciente:** Persona que utilizará el dispositivo para asistencia biomecánica.

---

## 3. Requisitos Específicos del Sistema

### 3.1 Requisitos Funcionales (RF)

| Código | Descripción del Requisito | Criterio de Aceptación |
| :--- | :--- | :--- |
| **RF-01** | **Modelado Modular Separado** | El archivo máster en Fusion 360 debe contener la estructura dividida en cuerpos independientes (`Cuerpo1`, `Cuerpo2`, `Cuerpo3`, etc.). |
| **RF-02** | **Exportación Individual a Malla** | El entorno CAD debe permitir exportar cada cuerpo individualmente en formato `.STL` con densidad de malla alta. |
| **RF-03** | **Compatibilidad con Laminador** | El archivo `.STL` debe cargarse correctamente en el software Slicer sin errores de topología no-manifold. |
| **RF-04** | **Generación de Código de Máquina** | El laminador debe traducir el modelo 3D a un archivo `.gcode` funcional listo para ser guardado en una memoria USB. |
| **RF-05** | **Ensamblaje Mecánico por Encaje** | Los elementos de fijación y conectores trapezoidales deben acoplarse con holguras mecánicas de $0.25\text{ mm}$ a $0.30\text{ mm}$. |

---

### 3.2 Requisitos No Funcionales (RNF)

#### RNF-01: Rendimiento y Resistencia Mecánica
* La estructura debe soportar cargas dinámicas livianas y estáticas sin deformación permanente del material termoplástico.
* El porcentaje de relleno (*Infill*) en el laminador debe ser configurado entre **30% y 50%** con patrones tridimensionales (Giroide o Cúbico).

#### RNF-02: Usabilidad y Confort
* Las partes en contacto directo con la piel deben incluir bordes redondeados (operación *Fillet* en Fusion 360) y compatibilidad con interfaces acolchadas.

#### RNF-03: Portabilidad del Código y Archivos
* Los archivos de impresión `.gcode` deben ser autónomos y ejecutables desde cualquier memoria USB formateada en FAT32 sin requerir conexión continua a una computadora.

#### RNF-04: Mantenibilidad (Proyecto Maker / Social)
* El diseño debe permitir el reemplazo individual de piezas desgastadas en un tiempo de ensamblaje manual no mayor a 15 minutos.

---

## 4. Requisitos de Interfaz y Hardware

### 4.1 Interfaz de Software
* **Software CAD:** Autodesk Fusion 360 (Licencia Educativa / Personal).
* **Software CAM / Slicer:** UltiMaker Cura / PrusaSlicer / Bambu Studio.
* **Sistema Operativo Compatible:** Windows 10/11 o macOS para procesamiento del laminado.

### 4.2 Interfaz de Hardware y Fabricación
* **Medio de Transferencia:** Memoria USB / Tarjeta SD.
* **Máquina de Fabricación:** Impresora 3D FDM (Modelado por Deposición Fundida) con volumen de impresión mínimo de $200 \times 200 \times 200\text{ mm}$.
* **Materiales de Extrusión:** Filamentos PLA+, PETG o TPU de $1.75\text{ mm}$.

---

## 5. Matriz de Trazabilidad del Flujo de Trabajo