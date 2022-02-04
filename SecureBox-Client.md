# Índice
- [Introducción](#introducci-n)
- [Desarrollo técnico](#desarrollo-t-cnico)
  * [Estructura](#estructura)
  * [Uso del programa](#uso-del-programa)
  * [Implementación y funcionalidad](#implementaci-n-y-funcionalidad)
    + [Archivo de configuración](#archivo-de-configuraci-n)
    + [Gestión de usuarios e identidades](#gesti-n-de-usuarios-e-identidades)
    + [Cifrado y firma de ficheros local](#cifrado-y-firma-de-ficheros-local)
    + [Subida y descarga de ficheros](#subida-y-descarga-de-ficheros)
    + [Información y gestión de errores](#informaci-n-y-gesti-n-de-errores)
- [Conclusiones](#conclusiones)

# Introducción
Esta wiki documenta la implementación de un Cliente SecureBox que ha sido desarrollado en este repositorio.  En concreto, se exponen características importantes como la estructura, decisiones de diseño, descripción funcional o cuestiones técnicas de la implementación. Esta documentación sirve la función de manual para el desarrollador.

El objetivo de este cliente SecureBox es crear un programa que permita interactuar con el usuario por la terminal haciendo uso de los servicios que SecureBox ofrece, que son accesibles mediante una API REST para el envío, almacen de archivos y uso de un repositiorio de identidades. Además de ello, se desarrolla localmente la capacidad de cifrar/descifrar y firmar/verificar un fichero.

En líneas generales, el servicio SecureBox aporta dos grandes funcionalidades:
-   **Repositorio de identidades**, al estilo de un  [servidor](https://pgp.mit.edu/)  de claves PGP. En este almacén los usuarios pueden registrar su identidad (clave pública y datos de identificación), de forma que otros usuarios puedan buscarles, recuperar su clave pública y enviarles archivos.
-   **Almacén de archivos**. Los archivos anteriores no se envían directamente al usuario destinatario, sino que son almacenados en el servidor, para que éste pueda recogerlos posteriormente.

Por su parte, el cliente será capaz de:
-   Gestionar la identidad (crear, exportar, buscar y borrar) de un usuario, realizando las llamadas adecuadas al API de  _SecureBox_.
-   Cifrar y firmar archivos de forma local. 
-   Enviar un archivo al servicio SecureBox, previamente cifrado y firmado.
-   Recibir un archivo almacenado en SecureBox, comprobando tras su descarga su firma digital.

# Desarrollo técnico
## Estructura
La implementación se ha organizado por módulos. En concreto hay 4 modulos, implementando y agrupando cada uno un tipo de funcionalidad:
-  Gestión de usuarios e identidades: Implementado en el **módulo *user.py***
-  Subida y descarga de ficheros: Implementado en el **módulo *file.py***
- Cifrado y firma de ficheros local: Implementado enel **módulo *cipher.py***
- Procesado de parámetros y flujo del programa: Implementado en el **módulo *securebox_cliente.py***

Además de ello se tiene:
- **Fichero de configuración**: Guarda parámetros importantes para la ejecución del programa. Implementado en *config.py*
- **Subdirectorio de ficheros**: Este subdirectorio se usará para almacenar los ficheros que se quieran enviar o los que se van a recibir.
- **Subdirectorio de claves**: En este subdirectorio se almacenarán las clave públicas y privadas del usuario.

Todos los elementos nombrados se sitúan en la raíz del directorio. Para esta estructura se han seguido principios de modularidad y reducir al mínimo posible el hardcodeo.

## Uso del programa
El programa se maneja con la terminal de la siguiente manera:

> $ python3 securebox_client.py (parametros . . . )

El módulo securebox_client.py es el encargado de procesar parámetros y controlar el flujo del programa, llamando a las funciones necesarias según lo que el usuario solicite por terminal. 

Para procesar los parámtros se ha usado la potente librería [argparse](https://docs.python.org/3/library/argparse.html). A continuación se muestran los posibles parámetros que se pueden usar:

![Opciones de la línea de comandos que soporta el cliente.](https://i.imgur.com/6EdlZwa.png)

También es posible obtener esta información ejecutando:

> python3 securebox_client.py -h

El parseador está configurado para no aceptar parámetros incompatibles.

## Implementación y funcionalidad
Para saber de qué parámetros de entrada y salida dispone un endpoint ver la página wiki [Endpoints](https://git.eps.uam.es/redes2/1920/2361/10/practica2/-/wikis/Endpoints)
### Archivo de configuración
El archivo de configuración *config.py* almacena valores importantes para la ejecución:
- **USER_ID**: ID del usuario con el que vamos a interactuar con el sistema. La implementación no hace uso de este dato.
- **TOKEN**: token asociado a USER_ID. El sistema SecureBox implementa un sistema de tokens para identificar a un usuario.
- **KEYS_DIR**: nombre del subdirectorio de la clave pública y privada.
- **FILES_DIR**: nombre del subdirectorio de ficheros.
- **SIGNED_PREFIX**: prefijo que se asigna en el nombre cuando se firma un fichero.
- **ENC_PREFIX**: prefijo que se asigna en el nombre cuando se cifra un fichero.
- **API_URL**: URL de la API.
- **ENDPOINT**: diccionario con los endpoints disponibles de la API.

Este fichero se puede importar como módulo python.
### Gestión de usuarios e identidades
Para la realización de peticiones HTTP al API REST se usa la librería [requests](https://requests.readthedocs.io/en/master/).
- **create_id**: Función que registra un usuario en el sistema. 
Uno de los datos que necesita el API es la clave pública, y para obtenerla llamamos a la función definida en el módulo *cipher.py* que nos devolverá esta clave, además de generar una identidad nueva si no hay una existente (par de claves). Hay que tener en cuenta que la API no permite tener más de un usuario asociado a un token, y en caso que reciba nueva info, la sobreescribirá.
- **get_public_key**: Función que consulta al servidor la clave pública del user_id recibido por parámetros.
- **search_id**: Función que busca y muestra la lista de los usuarios con el nombre o email recibido por parámetro. Muestra su nombre, email e ID.
- **delete_id**: Función que borra una identidad existente en el sistema. Solo podrá ser borrada por el usuario que la creó.
### Cifrado y firma de ficheros local
Para el realizado de operaciones criptográficas se usa la librería [PyCryptodome](http://pycryptodome.readthedocs.io/en/latest/index.html). Se han usado los siguientes algoritmos de cifrado:
- **AES** con modo de encadenamiento **CBC**, **IV** de **16 bytes** y clave de **256 bits** para un cifrado simétrico.
- **SHA256** para la función hash.
- **RSA** con clave de **2048 bits** para cifrado asimétrico. De la libería [PyCryptodome](http://pycryptodome.readthedocs.io/en/latest/index.html) se usa **PKCS 1.5** para firmar ficheros y  **PKCS1_OAEP** para cifrar contenido.

**Esquema**:
Para implementar el cliente y comunicarse con otros se ha usado un esquema híbrido, con los algoritmos especificados arriba. 

**Funciones**:
- **gen_id**: Crea una nueva identidad si no existe, es decir un par de claves RSA. Las almacena en el subdirectorio *keys* como *private.pem* y *public.pem*
- **sign**: Firma un fichero. Para que la función pueda encontrar el fichero a firmar debe estar en el subdirectorio *files*. Se firma el fichero con la clave privada, y lo almacena con el mismo nombre el y el prefijo especificado en el archivo de configuración.
- **encrypt**: Cifra un fichero con AES, con una clave simétrica de 256 bits generada aleatoriamente, y con un IV de 16 bytes aleatorio también. Aunque no se haya especificado un IV explícitamente, la función de encriptado creará un IV aleatorio por nosotros.
Se usara padeado en los datos antes cifrado para seguir el modelo de cifrado por bloques CBC: `pad(data, AES.block_size)`
El fichero cifrado se almacenará con el mismo nombre con el prefijo especificado en el archivo de configuración, con el siguiente esquema para que sea compatible con otros clientes de SecureBox:

![Esquema mensaje cifrado.](https://i.imgur.com/0LggFP2.png)
- **decrypt_s_key**: Descifra la clave simétrica cifrada con RSA y la retorna descrifrada. Se usa la clave privada para descifrar.
- **decrypt_msg**: Descifra el mensaje codificado con AES con la clave simétrica recibida por parámetro. Ya que hacemos pad al cifrar, aquí hacemos unpad.
- **verify_sign**: Verifica la firma de un mensaje. Para ello extrae del mensaje la firma (primeros 256B), pasa el mensaje por una función hash y verifica que el hash se corresponde con la firma usando invocando a la función *verify* de PKCS 1.5. Para verificar se usa la clave pública del emisor del mensaje.
### Subida y descarga de ficheros
Para la realización de peticiones HTTP al API REST se usa la librería [requests](https://requests.readthedocs.io/en/master/).
Para el envío del ficheros entre clientes de SecureBox se usa un esquema híbrido, por lo que es importante respetar el flujo que este sigue para que no haya errores.
- **upload**: Envía un fichero a otro usuario, con previa firma y cifrado de este, en ese orden.
- **download**: Recupera un fichero de SecureBox, que le ha al usuario solicitante. Tras la descarga la función descifrará el mensaje y comprobará su firma, avisando al usuario si no es válida. Si esta es válida, guardará el fichero descifrado en el subdirectorio de ficheros.
- **list_files**: Lista los ficheros del usuario solicitante.
- **delete_file**: Borra fichero con el file_id especificado.
### Información y gestión de errores 
El programa irá informando al usuario por mensajes en la terminal del flujo del programa y de información relevante devuelta por la API.

En caso de que ocurriera algún error en la ejecución como por ejemplo que no se encuentra un fichero o una clave pública/privada, se informará al usuario mediante mensaje en la terminal. Para los errores producidos por la API, se muestra la descripción del error y el código HTTP directamente al usuario, ya que esta información es relevante y fácil de entender para el usuario de por qué se ha producido, y no muestra información sensible.

# Conclusiones
La implementación de este proyecto gira entorno al conocimiento del esquema híbrido, el conocimiento de una arquitectura REST, y el uso de las librerías argparse, pycryptodome y requests, lo cual es bastante enriquecedor en conocimientos aprenderlo y ponerlo en práctica ya que son de uso muy común, pues es importante no descuidar este aspecto, ya que es tan importante (o más) como saber cómo funcionan los algoritmos por dentro.

La implementación requiere un tiempo de documentarse y entender los conceptos que se usan. Tras ello, no se antoja demasiado complicada como pueden ser otras de nivel más bajo (pero se gana bastante en conocimiento en nuestra opinión), aunque si que hemos tenido algún bug complejo de encontrar con el tema del manejo de bytes, escritura de ficheros y verificación de firma, pero usando un debugger potente se soluciona.