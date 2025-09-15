**Arquitectura**

<img width="1004" height="521" alt="image" src="https://github.com/user-attachments/assets/f8505592-08d0-40c9-9819-9c9f74536edb" />

Explicación del diagrama de arquitectura GridDFS

El diagrama muestra la arquitectura de GridDFS, un sistema de archivos distribuido minimalista inspirado en HDFS.

Cliente (CLI / scripts): es el punto de entrada del usuario. Desde aquí se ejecutan las operaciones put, get, ls, rm, mkdir y rmdir. El cliente se comunica con los demás componentes usando HTTP/REST.

NameNode (C++): funciona como nodo maestro, encargado de la autenticación y de gestionar los metadatos. Registra para cada archivo su lista de bloques y en qué DataNodes se encuentra cada uno. Expone endpoints como /files/plan, /files/commit, /files/{filename} y /ls.

DataNodes (Java): son los nodos trabajadores donde realmente se almacenan los bloques. Cada uno expone endpoints /blocks para subir (PUT), descargar (GET) o eliminar (DELETE) bloques.

Flujos principales:

El Cliente ↔ NameNode maneja la autenticación y metadatos (plan de partición de archivos, confirmación de subida, listados).

El Cliente ↔ DataNodes maneja la transferencia de bloques (subida y descarga directa).

Los DataNodes confirman cada bloque con un identificador (ETag).

Despliegue: cada componente puede ejecutarse en contenedores Docker o en máquinas virtuales distintas. La configuración se maneja por variables de entorno (BLOCK_SIZE, AUTH_SECRET, NN_HTTP_PORT, DN_HTTP_PORT, STORAGE_PATH).

**Estructura del NameNode**
<img width="1030" height="428" alt="image" src="https://github.com/user-attachments/assets/d2246bc1-d7c8-449c-9ec6-102de6746520" />

**Estructura del DataNode**
![Imagen de WhatsApp 2025-09-14 a las 22 01 15_e37f5516](https://github.com/user-attachments/assets/64d79ecc-88e0-40f5-b123-61e414d06ad6)
