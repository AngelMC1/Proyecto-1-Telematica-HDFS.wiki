# Informe Técnico – GridDFS

## Objetivo y Marco Teórico Breve

### Objetivo
Diseñar e implementar un sistema de archivos distribuido minimalista (**GridDFS**) que permita almacenar y recuperar archivos grandes dividiéndolos en **bloques** distribuidos entre varios nodos de datos (**DataNodes**), bajo la coordinación de un nodo central de metadatos (**NameNode**).

### Marco Teórico
Los **DFS (Distributed File Systems)** permiten manejar archivos de forma transparente aunque estén repartidos en múltiples servidores.

Existen dos enfoques principales:

- **Basado en bloques** (ej: GFS, HDFS): dividen archivos en bloques, distribuidos entre nodos.  
- **Basado en objetos** (ej: S3): manejan archivos completos, típicamente con enfoque **WORM** (Write Once, Read Many) y acceso secuencial.  

**GridDFS** adopta un enfoque **híbrido**: almacenamiento por bloques, pero con las propiedades **WORM** propias de los sistemas de objetos.

---

## Descripción del Servicio y Problema Abordado

### Problema
El almacenamiento de archivos grandes en un solo servidor genera cuellos de botella, problemas de escalabilidad y baja tolerancia a fallos.

### Servicio (GridDFS)
- **Cliente** que ejecuta comandos (`put`, `get`, `ls`, `rm`, `mkdir`, `rmdir`).  
- **NameNode** que mantiene la tabla de metadatos (qué bloques pertenecen a cada archivo y en qué DataNode están).  
- **DataNodes** que almacenan físicamente los bloques.  

### Operaciones principales
- **put**: divide el archivo y distribuye los bloques en DataNodes.  
- **get**: recupera y reconstruye el archivo.  
- **Operaciones de gestión**: listar y eliminar.  

Con este diseño se resuelve la **fragmentación y distribución** de grandes volúmenes de datos, permitiendo almacenamiento escalable y accesible desde múltiples clientes.

---

## Arquitectura

![Arquitectura GridDFS](https://github.com/user-attachments/assets/f8505592-08d0-40c9-9819-9c9f74536edb)

### Explicación del diagrama
El diagrama muestra la arquitectura de **GridDFS**, un sistema de archivos distribuido minimalista inspirado en HDFS:

- **Cliente (CLI / scripts):** punto de entrada del usuario. Ejecuta las operaciones `put`, `get`, `ls`, `rm`, `mkdir`, `rmdir`. Se comunica mediante **HTTP/REST**.  
- **NameNode (C++):** nodo maestro, encargado de autenticación y gestión de metadatos. Registra la ubicación de bloques y expone endpoints (`/files/plan`, `/files/commit`, `/files/{filename}`, `/ls`).  
- **DataNodes (Java):** nodos trabajadores donde se almacenan los bloques. Cada uno expone `/blocks` para subir (PUT), descargar (GET) o eliminar (DELETE).  

### Flujos principales
- **Cliente ↔ NameNode:** autenticación y metadatos (plan de partición, confirmación de subida, listados).  
- **Cliente ↔ DataNodes:** transferencia directa de bloques (subida/descarga).  
- **DataNodes → Cliente:** confirmación con identificadores (`ETag`).  

### Despliegue
Cada componente puede ejecutarse en contenedores **Docker** o en máquinas virtuales distintas. La configuración se maneja por variables de entorno (`BLOCK_SIZE`, `AUTH_SECRET`, `NN_HTTP_PORT`, `DN_HTTP_PORT`, `STORAGE_PATH`).

---

## Estructura del NameNode

![Estructura NameNode](https://github.com/user-attachments/assets/d2246bc1-d7c8-449c-9ec6-102de6746520)

### Explicación del diagrama
El **NameNode** está compuesto por cuatro módulos principales:  
- **Autenticación:** gestiona el login de usuarios mediante `auth_manager.cpp` y genera tokens con `AUTH_SECRET`.  
- **Gestión de metadatos:** mantiene la tabla de archivos, bloques y ubicaciones en DataNodes.  
- **Endpoints REST:** permiten planificar subidas (`/files/plan`), confirmar (`/files/commit`), consultar (`/files/{filename}`, `/ls`) y eliminar.  
- **Configuración:** variables de entorno que definen puertos, tamaño de bloque y DataNodes disponibles.  

En conjunto, el NameNode actúa como cerebro del sistema, coordinando la ubicación de datos pero sin participar en la transferencia real de bloques.

---

## Estructura del DataNode

![Estructura DataNode](https://github.com/user-attachments/assets/64d79ecc-88e0-40f5-b123-61e414d06ad6)

### Explicación del diagrama
El **DataNode** contiene los módulos que permiten almacenar y servir bloques:  
- **Almacenamiento de bloques:** guarda físicamente los bloques en el directorio definido por `STORAGE_PATH`.  
- **Endpoints REST:** exponen operaciones para subir (`POST /blocks`), leer (`GET /blocks/{block_id}`) y borrar (`DELETE /blocks/{block_id}`).  
- **Gestión de espacio:** controla el almacenamiento local y maneja errores de disco.  
- **Configuración:** variables de entorno (`DN_HTTP_PORT`, `STORAGE_PATH`) ajustan el despliegue en Docker o Linux.  

Cada DataNode es un trabajador independiente y escalable que se conecta al sistema a través del NameNode.

---

## Especificación de Protocolos y APIs

### Cliente ↔ NameNode (REST)
- **POST /files/plan** → recibe `{filename, size, block_size}` y devuelve `{block_id, dn_url}` por cada bloque.  
- **POST /files/commit** → confirma bloques subidos.  
- **GET /files/{filename}** → devuelve metadatos para reconstrucción.  
- **GET /ls** → lista archivos.  
- **DELETE /files/{filename}** → elimina archivo.  

### Cliente ↔ DataNode (REST)
- **POST /blocks** → subir bloque (headers `X-Block-Id`, `X-Filename`), responde con `ETag`.  
- **GET /blocks/{block_id}** → devuelve bloque.  
- **DELETE /blocks/{block_id}** → elimina bloque.  

### Autenticación
Autenticación básica con user/pass y generación de token (`AUTH_SECRET`).

---

## Algoritmos de Particionamiento y Distribución

### Particionamiento
- Cada archivo se divide en bloques de tamaño fijo (`BLOCK_SIZE`, configurable, ej: 64 MB).  
- El último bloque puede ser menor si el archivo no es múltiplo exacto.  

### Asignación de DataNodes
- **Round-Robin:** cada bloque se asigna a un DataNode en orden circular.  
- **Alternativa:** hash consistente (más estable si varía el número de nodos).  

### Metadatos guardados por bloque
- `block_id`, `offset`, `size`, `dn_url`, `etag`.  

---

## Descripción del Entorno de Ejecución

### Nativo
- Requiere Linux, JDK (DataNodes en Java), g++/clang (NameNode en C++), Python/bash (cliente y scripts).  
- Variables de entorno:  
  - `BLOCK_SIZE`  
  - `AUTH_SECRET`  
  - `NN_HTTP_PORT`  
  - `DN_HTTP_PORT`  
  - `STORAGE_PATH`  

### Docker / Compose
- Cada componente (NameNode y DataNodes) corre en su propio contenedor.  
- `docker-compose.yaml` levanta un clúster local con 1 NameNode y 2 DataNodes.  
- Es posible un despliegue **multi-host** (ejemplo: NameNode en una cuenta y DataNodes en otras).  
