# Proyecto Académico: Implementación de un Árbol Binario de Búsqueda (BST) para Gestión de Organigrama Empresarial

## Información Académica
- **Asignatura:** Estructura de Datos
- **Tema:** Árboles en C++
- **Autor:** [Escribe aquí tu Nombre y Apellido]
- **Modalidad:** Trabajo Individual

---

## 1. Objetivo del Proyecto
Implementar una estructura de datos basada en un Árbol Binario de Búsqueda (BST) utilizando el lenguaje de programación C++. El propósito principal es gestionar y organizar el registro de los empleados de una entidad corporativa mediante un esquema jerárquico, empleando códigos numéricos únicos como claves de indexación para garantizar la eficiencia en las operaciones de búsqueda e inserción.

---

## 2. Fundamentos Teóricos
Para el correcto entendimiento de la estructura topológica implementada, se definen los siguientes conceptos clave inherentes a la teoría de grafos y árboles binarios:

* **Raíz (Root):** Es el nodo principal y superior del árbol. No posee un nodo padre y sirve como el punto de acceso único a toda la estructura jerárquica (en este caso, representa a la cima del organigrama).
* **Nodo Interno:** Se define como todo nodo que posee al menos un subárbol no vacío (hijo izquierdo o derecho). Representan los mandos medios o dependencias intermedias en la empresa.
* **Hoja (Leaf):** Nodo terminal de grado cero; es decir, carece de nodos descendientes. Representan a los empleados ubicados en la base operativa de la jerarquía organizacional.
* **Nivel:** Refiere a la profundidad de un nodo específico respecto a la raíz. La raíz se sitúa en el nivel 0, y el nivel se incrementa en uno por cada arista descendente.
* **Altura (Height):** Es la métrica que define la longitud del camino más largo desde la raíz hasta la hoja más profunda. Determina la cantidad máxima de niveles operativos en el árbol.

---

## 3. Funcionalidades del Sistema
El aplicativo desarrollado por consola permite ejecutar de manera funcional las siguientes operaciones algorítmicas:

* **Inserción de elementos:** Registro de nuevos empleados (código, nombre y cargo) manteniendo estrictamente la propiedad de ordenamiento del BST (valores menores al subárbol izquierdo, mayores al derecho).
* **Búsqueda secuencial:** Localización determinista de registros mediante el código identificador del empleado.
* **Inspección de la raíz:** Identificación y visualización del nodo principal del organigrama empresarial.
* **Recorridos sistemáticos del árbol:** Impresión de los nodos empleando diferentes lógicas de visita:
  * *Inorden* (Genera una lista ascendente basada en el código).
  * *Preorden* (Útil para replicar o clonar la estructura).
  * *Postorden* (Aplicable en procesos de eliminación desde las hojas hacia la raíz).
* **Cálculo de profundidad:** Determinación matemática de la altura total de la estructura arbórea.
* **Extracción de hojas:** Identificación y visualización exclusiva de los nodos terminales del sistema.

---

## 4. Evidencias de Ejecución (Capturas)
A continuación, se documentan las pruebas de validación y el correcto funcionamiento del algoritmo:

### 4.1. Menú Principal
![Menú Principal del Sistema](capturas/MenuInicio.png)

### 4.2. Inserción de Empleados (Datos de Prueba)
![Inserción de Registros](capturas/CreacionUsuariosPrueba.png)

### 4.3. Búsqueda de un Empleado
![Búsqueda Operativa](capturas/Busqueda.png)

### 4.4. Recorridos Algorítmicos (Inorden, Preorden, Postorden)
![Recorridos del Árbol](capturas/RecorridoInOrden.png)

### 4.5. Altura del Árbol, Nodo Raíz y Nodos Hoja
#### Altura Del Arbol
![Métricas y Nodos Destacados](capturas/MostrarAltura.png)
#### Nodo Raiz
![Métricas y Nodos Destacados](capturas/MostrarRaiz.png)
#### Nodos Hojas
![Métricas y Nodos Destacados](capturas/MostrarHoja.png)

*(Nota: Asegúrese de que las imágenes se encuentren en el directorio `/capturas` con los nombres correspondientes para su correcta visualización).*

---

## 5. Conclusiones
La implementación de un Árbol Binario de Búsqueda demuestra ser una solución computacional óptima y altamente escalable para el modelado de información jerárquica. La utilización de esta estructura de datos no solo mejora el rendimiento de las operaciones de búsqueda con una complejidad temporal esperada de O(log n), sino que también proporciona una representación semántica coherente para organigramas institucionales. Esto permite clasificar claramente las dependencias estructurales a través de la categorización de sus vértices en raíz, nodos internos y hojas.