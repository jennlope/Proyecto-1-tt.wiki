# Tabla de Contenido
- [1. Objetivo General](#objetivo-general)
- [2. Marco Teórico](#marco-teórico)
- [3. Problema Abordado](#problema-abordado)
- [4. Descripción del Servicio](#descripción-del-servicio)
- [5. Arquitectura del Sistema](#arquitectura-del-sistema)
- [6. Protocolos y APIs](#protocolos-y-apis)
- [7. Algoritmos de Particionamiento y Distribución](#algoritmos-de-particionamiento-y-distribución)
- [8. Entorno de Ejecución](#entorno-de-ejecución)
- [9. Pruebas](#pruebas)
- [10. Análisis de Resultados](#análisis-de-resultados)
- [11. Video](#video)



# Objetivo General
Implementar un Sistema de Archivos Distribuido (DFS) que permita cargar y recuperar archivos desde múltiples nodos. Cada archivo se divide en bloques que se almacenan en diferentes DataNodes, mientras que un NameNode central gestiona la ubicación de dichos bloques y coordina las operaciones de acceso.

# Marco Teórico
Un Sistema de Archivos Distribuido (DFS) es un servicio que posibilita el acceso concurrente a archivos almacenados en distintos nodos como si se tratara de un único sistema centralizado. Para ello, los archivos se dividen en bloques y se distribuyen en servidores llamados DataNodes, mientras un servidor principal, el NameNode, mantiene la metadata sobre la ubicación de los bloques y coordina las solicitudes.

Los sistemas distribuidos se fundamentan en tres conceptos clave:
* **Escalabilidad:** capacidad de aumentar recursos añadiendo nuevos nodos.
* **Disponibilidad:** posibilidad de acceder a los datos incluso ante fallos parciales.
* **Tolerancia a fallos:** mecanismos de recuperación que permiten mantener la operatividad del sistema.

# Problema Abordado
Los sistemas de archivos centralizados presentan limitaciones en cuanto a escalabilidad, tolerancia a fallos y concurrencia. Un DFS busca superar estas restricciones distribuyendo los bloques en múltiples nodos, bajo la coordinación de un NameNode central.

# Descripción del Servicio
El sistema ofrece dos interfaces principales: **CLI** y **Dashboard**:

### Funcionalidades en el CLI:
* **Crear carpetas (mkdir):** Permite organizar archivos en carpetas.
* **Cargar archivos (put):** Permite cargar archivos desde la carpeta Proyecto-1-tt. El usuario puede definir el tamaño de los bloques y asignar el archivo a una carpeta existente o a la carpeta raíz (root), creada automáticamente al iniciar el servidor.
* **Recuperar archivos (get):** Descarga un archivo en la carpeta Proyecto-1-tt a partir de su id y un nombre personalizado. El sistema valida la confiabilidad mediante verificación de hash.
* **Listar contenido (ls):** Muestra el contenido de una carpeta (archivos y subcarpetas).
* **Eliminar archivos (rm):** Borra un archivo a partir de su id.
* **Eliminar carpetas (rmdir):** Elimina una carpeta a partir de su id.

### Funcionalidades en el Dashboard:
* Disponible en *http://localhost:8080*.
* Permite seleccionar carpetas y visualizar sus archivos.
* El usuario puede inspeccionar un archivo con el botón **Ver**, accediendo a la lista de bloques que lo componen y al DataNode correspondiente, con opción de descarga.

# Arquitectura del Sistema
El sistema está compuesto por un NameNode, múltiples DataNodes y un Dashboard, organizados bajo un modelo Cliente-Servidor.
<img width="1083" height="482" alt="Arquitectura del Sistema" src="https://github.com/user-attachments/assets/46bf50f1-f339-4c78-9671-fd44092c4913" />


# Protocolos y APIs
Se utiliza el protocolo HTTP con FastAPI para exponer las APIs de interacción entre el cliente, el NameNode y los DataNodes.

# Algoritmos de Particionamiento y Distribución
Los archivos se dividen en bloques de tamaño configurable y se distribuyen en los DataNodes utilizando el algoritmo Round-Robin, lo que evita concentrar carga en un solo nodo (puntos calientes).

# Entorno de Ejecución
La implementación se realizó con Docker y Docker Compose, lo que facilita el despliegue, la orquestación de contenedores y la escalabilidad del sistema.

# Pruebas
**1. mkdir:**    
<img width="904" height="85" alt="image" src="https://github.com/user-attachments/assets/950f8678-cc6c-44c4-b6bf-f3ebc25f2585" />
  
**2. put:**
* **Tamaño (prueba.txt):** 360 bytes.
* **Tamaño (bloque):** 100 bytes.
* **Resultado:** 4 bloques en diferentes DataNodes.
<img width="902" height="167" alt="image" src="https://github.com/user-attachments/assets/b705d2a8-f8b4-409e-bdc8-f9bdfce6e4ca" />    

**3. get:**    
* **Confiable (hash):** [OK] Trusted file.
<img width="906" height="106" alt="image" src="https://github.com/user-attachments/assets/251b4790-81cb-4a0e-9556-e6a6f6825133" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/083df243-7b4c-4a1d-8724-9fdfc5e3246d" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/38c0a92a-aeed-4f2e-860c-8d3eead4f86e" />

  
**4. ls:**
* **Nota:** El número en corchetes indica el id.
<img width="903" height="146" alt="image" src="https://github.com/user-attachments/assets/c669b115-726c-4761-a298-208d2362abe5" />    

**5. rm:**    
<img width="901" height="63" alt="image" src="https://github.com/user-attachments/assets/ad2016d7-816c-42bf-bebf-2e253a316c9a" />     

**6. rmdir:**    
<img width="900" height="65" alt="image" src="https://github.com/user-attachments/assets/8ba4bdff-3334-439d-9100-9653d36c9d28" />



# Análisis de Resultados
* La distribución Round-Robin balanceó eficientemente la carga entre los DataNodes.
* La verificación de hash aumentó la confiabilidad en la recuperación de archivos.
* La CLI resultó práctica para usuarios técnicos, mientras que el Dashboard mejoró la usabilidad para un público más amplio.
* El uso de Docker Compose simplificó la ejecución y escalabilidad.
* La ausencia de replicación implica que la caída de un DataNode conlleva la pérdida de los bloques allí almacenados.

# Video
[GridDFS](https://www.canva.com/design/DAGzM6hWA3Y/r3bw9rGaBSCZeqNEzOkjhQ/edit?utm_content=DAGzM6hWA3Y&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
