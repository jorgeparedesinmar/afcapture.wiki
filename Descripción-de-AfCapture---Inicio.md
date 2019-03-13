# AfCapture Wiki Técnico

Este repositorio describe la utilización del web Api de sel servicio AfCapture.

AfCapture es un proceso asíncrono que recibe al menos tres archivos, los analiza y devuelve una respuesta completamente en formato `json`

## Propósito
El propósito es recibir las fotografías de la credencial INE, por el frente y reverso, así como un video donde aparezca al menos una persona hablando y mencionando el _protocolo_ de _registro_ o traspaso del Afore.

AfCapture realizará las siguientes operaciones en la nube:

1. Realiza la transcripción del audio del protocolo de _registro_ o _traspaso_ a texto, el audio lo toma del video
2. Extrae los elementos de información como el nombre del cliente, teléfono, promotor, etc.
3. Valida el apego al protocolo
4. Estima el género de la voz de la persona que habla utilizando un modelo de Machine Learning
5. Detecta y obtiene el rostro estandarizado de la credencial de elector, de la foto de frente de la misma
6. Obtiene un frame del video donde se pueda apreciar la persona con los ojos abiertos
7. Estima con modelos de Deep learning si el rostro encontrado tiene gorra y/o lentes
8. Estima con modelo de Deep Learning el género del rostro detectado en el video
9. Realiza la comparación del rostro del INE vs rostro de Video, determina si es la misma persona  o no utilizando modelos de Deep Learning
10. Devuelve las fotos estandarizadas del rostro encontrado en INE y en video (URL a archivos `jpg`)


***

Utilizando el SDK Móvil AfCapture hace OCR en vivo sobre la credencial del INE, frente y reverso, obtiene los datos de la credencial y los envia al servicio web de AfCapture en donde ocurre lo siguiente:

1. Se realiza la estimación de la geocodificación de la dirección obtenida del INE (latitud y longitud)
2. Se obtiene el nivel socioeconómico del polígono determinado así como otros datos de índole geoestadística
3. Se genera un código QR con la geoposición obtenida



## Elementos

AfCapture consta de dos elementos que pueden ser utilizados juntos o por separado

* Web Api
* SDK Móvil Android

El Web Api requiere credenciales de acceso, a su vez el SDK Móvil también utiliza las mismas credenciales pues 
para operar utiliza el mismo Web Api.

Usted recibirá un `token` y un `userid` los cuales tendrá que utilizar para realizar todas las peticiones al Web Api y autenticarse como usuario válido.

## Descripción general

### Web Api

AfCapture al ser asíncrono se basa en el concepto de `"trabajos"` o `"jobs"`, cada `"job"` tiene un identificador al cual llamaremos simplemente `"jobid"` en lo sucesivo

* Un job identifica un grupo de archivos que corresponden a la información de una misma persona, es decir, un job tendrá varios documentos, como por ejemplo _INE FRENTE_, _INE REVERSO_, _VIDEO_ o _METADATOS_.

* Un job puede ser de un tipo de trámite _registro_ o _traspaso_

* Un job tiene un estatus de procesamiento y tambien un resultado del proceso


Después de haber aclarado estos conceptos iniciales podemos describir el proceso para genera y procesar un job del siguiente modo:

1. Crear el job
2. Subir archivo INE FRENTE, INE REVERSO y VIDEO 
3. Subir metadatos (solo para SDK Movil)
4. Enviar a procesar el Job
5. Consultar estatus de job
6. Obtener resultado del job

El Web Api proporciona las facilidades para realizar estas operaciones de manera muy sencilla.

### End-points y Métodos del Web Api

**_Información previa_**

Para efectos de poder utilizar estos métodos en un ambiente de pruebas Inmar Winston Data le debe proporcionar tanto los end-points (url) para sus pruebas así como el token y userid que deberá utilizar.

La autentificación del Web Api de AfCapture se basa en utilizar el `header` de todas las peticiones HTTP con un `bearer` el cual contendrá el `token` que se le proporcionará.

Este es un ejemplo de una petición HTTP con el esquema de autentificación Bearer y Token

```
POST /api/v1/af_create_job HTTP/1.1
Host: <url del host>
Content-Type: application/json
Authorization: Bearer <token jwt>
```


Supongamos que Inmar Winston Data nos proporciona el siguiente URL y token

URL: `api.winstondata.com`

Token: `eyJpbnRlcm5hbF90b2tlbiI6IjVaUkZLQVpLeGdMS3d5ZEdRaWNVR29BV2J1clFLcXR`


Entonces en todas las peticiones HTTP al Web Api tendrían enviar lo siguiente:


```
POST /api/v1/af_create_job HTTP/1.1
Host: api.winstondata.com
Content-Type: application/json
Authorization: Bearer eyJpbnRlcm5hbF90b2tlbiI6IjVaUkZLQVpLeGdMS3d5ZEdRaWNVR29BV2J1clFLcXR
```

**_Métodos_**

Habiendo visto el cómo nos vamos a autenticar en cada petición ahora regresaremos al tema principal que es llamar a los métodos que permitirán crear un job, enviar archivos, procesarlos y obtener el resultado final del proceso.

_**1. Crear un Job**_

El primer paso será crear un Job, pedirle al Web Api que nos genere un identificador para un nuevo trabajo que enviaremos.

`/api/v1/af_create_job`

Es de tipo POST y requiere la autentificación mencionada previamente.

Se envía JSON en el body y se esperan los siguientes parámetros:

```json
{
	"client":"INMAR",
	"userid":"surademo",
	"joblocal":"F00001",
	"jobtype":"TRASPASO"
}
```


**client**: A menos que se indique lo contrario deberá ser siempre `"INMAR"`

**userid**: Este dato lo compartirá Inmar Winston Data

**joblocal**: Un número identificador "local" que le permita relacionar el jobid que devuelva AfCapture con el trámite en si mismo, puede ser un folio de trámite, un CURP, etc.

**jobtype**: Solo puede ser `TRASPASO` o `REGISTRO` dependiendo del tipo de proceso que estemos iniciando

__Respuesta__

El Método devuelve JSON. Estar atento de los códigos de retorno HTTP, un 200 estándar es que el proceso se ejecutó bien y que existe una respuesta, puede exitir otros códios de error como 400, 403, 404 o 500. Todos estos indican que ocurrió un error al procesar la petición.

En todo caso siempre tendremos una respuesta el detalle del proceso o error:

Ejemplo de respuesta:

```json
{
    "job": "201903RJ000004",
    "result": "ok",
    "version": "1.5.6_20190305_custom"
}
```

Todas las respuestas siempre tienen un atributo "result" que nos indica una de dos cosas: "ok" o "error"

En este caso un "ok" nos indica que existirá un atributo "job" el cual AfCapture nos está devolviendo. Este "job" se debe guardar porque se utilizará para enviar los archivos y para terminar el proceso. Es nuestra guía e identificador para toda petición posterior junto con "client".

Un ejemplo de un error:

Una petición del siguiente modo:

```json
{
	"client":"INMAR",
	"userid":"surademo",
	"joblocal":"F00001",
	"jobtype":"DATO INVALIDO"
}
```

nos regresará un json parecido al siguiente:


```json
{
    "desc": "[jobtype] incorrecto",
    "result": "error",
    "version": "1.5.6_20190305_custom"
}
```


__Ejemplo de petición en java__

Naturalmente esta petición y todas las posteriores pueden ser realizadas desde cualquier lenguaje de programación, en el repositorio iremos publicando ejemplos desde diversas plataformas.

Utilizando el popular OkHttp 

> Nota: El URL api.winstondata.com y Token son ficticios
```java
OkHttpClient client = new OkHttpClient();

MediaType mediaType = MediaType.parse("application/json");

RequestBody body = RequestBody.create(mediaType, "\n{\n\t\"client\":\"INMAR\",\n\t\"userid\":\"surademo\",\n\t\"joblocal\":\"F00001\",\n\t\"jobtype\":\"TRASPASO\"\n}");

Request request = new Request.Builder()
  .url("https://api.winstondata.com/api/v1/af_create_job")

  .post(body)

  .addHeader("Content-Type", "application/json")

  .addHeader("Authorization", "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpbnRlcm5hb")

  .addHeader("cache-control", "no-cache")
  .build();

Response response = client.newCall(request).execute();

```

_**2. Subir INE FRENTE, INE REVERSO y VIDEO**_

Una vez que tenemos creado un job podemos empezar ya a subir las imagenes utilizando el siguiente método, el cual nos va a permitir subir todos los archivos.

Lo único que hay que cuidar es el Nombre del Archivo y el Tipo de Documento que estamos mandando.

Este método es una petición form multi-part, es un post que lleva dos keys en el multipart, una corresponde al json que identifica plenamente al archivo y la otra es el contenido del archivo.


`/api/v1/af_send_file`

**filed**: El contenido del archivo identificado con este key

**datas**: Un json codificado en un string que debe llevar siempre los siguientes atributos

Estos datos se envían como cualquier otra petición multi-part. Aquí un ejemplo de la petición en HTTP

```
POST /api/v1/af_send_file HTTP/1.1
Host: api.winstondata.com
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpbnRlcm5hb
cache-control: no-cache
 
----WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="filed"; filename="/home/jparedes/temp/201812RJ000003/INE_REVERSO_0004668042.jpg

<bytes del archivo>
----WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="datas"

{
	"client": "INMAR",
	"jobremoto": "201903RJ000004",
	"joblocal": "F00001",
	"archivo": "INE_REVERSO_0004668042.jpg",
	"rutalocal": "",
	"tipoDocumento": "INE REVERSO",
	"creado": 1508484583267,
	"jsonmax": ""
}

----WebKitFormBoundary7MA4YWxkTrZu0gW--

```

Analizando el conjunto de datos json que se manda como `datas` y que tienen un signficado específico:


```json
{
	"client": "INMAR",
	"jobremoto": "201903RJ000004",
	"joblocal": "F00001",
	"archivo": "INE_FRENTE_0004668042.jpg",
	"rutalocal": "",
	"tipoDocumento": "INE FRENTE",
	"creado": 1508484583267,
	"jsonmax": ""
}
```

**client**: A menos que se indique otra cosa debe ser siempre `"INMAR"`

**joblocal**: El identificar local, igual que el que se utiliza en la creación del job

**archivo**: El Nombre del archivo que se está mandando

**rutalocal**: Este puede ir en blanco

**tipoDocumento**: Este parámetro es de los más importantes, nos indica el tipo de documento que estamo subiendo, puede ser _INE FRENTE_, _INE REVERSO_, _VIDEO_

**creado**: Fecha y hora de creación, el formato es muy sencillo, es un `long` el cual cuenta los milisegundos desde el epoch `1970-01-01T00:00:00Z`. En java es muy sencillo obtener este dato: `Calendar.getInstance().getTimeInMillis()`

Como se comentó este método permite subir los 3 tipos de archivo que necesitamos para procesar en AfCapture, cada uno debe ir debidamente especificado, es decir, si subimos la fotografía con el INE de frente debemos especificar el tipo de documento "INE FRENTE".

Un ejemplo en Java, utilizando OkHttp, el json puede ser construido por medio de Gson u otra herramienta de java, el ejemplo siguiente muestra una cadena "final" tal cual se envía por HTTP.

```java
OkHttpClient client = new OkHttpClient();

MediaType mediaType = MediaType.parse("multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW");
RequestBody body = RequestBody.create(mediaType, "------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"filed\"; filename=\"INE_REVERSO_0004668042.jpg\"\r\nContent-Type: image/jpeg\r\n\r\n\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW\r\nContent-Disposition: form-data; name=\"datas\"\r\n\r\n{\"client\":\"INMAR\",\"jobremoto\":\"201903RJ000004\",\"joblocal\":\"F00001\",\"archivo\":\"INE_REVERSO_0004668042.jpg\",\"rutalocal\":\"\",\"tipoDocumento\":\"INE REVERSO\",\"creado\":1508484583267,\"jsonmax\":\"\"}\r\n------WebKitFormBoundary7MA4YWxkTrZu0gW--");
Request request = new Request.Builder()
  .url("https://api.winstondata.com/api/v1/af_send_file")
  .post(body)
  .addHeader("content-type", "multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW")
  .addHeader("Content-Type", "application/x-www-form-urlencoded")
  .addHeader("Authorization", "Bearer  eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpbnRlcm5hb")
  .addHeader("cache-control", "no-cache")
  
  .build();

Response response = client.newCall(request).execute();

```

Para mayor claridad, la misma peticiṕn pero utilizando la herramienta `cURL`:
```
curl -X POST \
  http://api.winstondata.com/api/v1/af_send_file \
  -H 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpbnRlcm5hb' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -H 'cache-control: no-cache' \
  -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  -F filed=@/home/jparedes/temp/201812RJ000004/INE_REVERSO_0004668042.jpg \
  -F 'datas={"client":"INMAR","jobremoto":"201903RJ000004","joblocal":"F00001","archivo":"INE_REVERSO_0004668042.jpg","rutalocal":"","tipoDocumento":"INE REVERSO","creado":1508484583267,"jsonmax":""}'


```

Esta misma petición se utiliza para enviar la información de _INE REVERSO_ y _VIDEO_, cambiando solamente el nombre del archivo a enviar (_archivo_ y el tipo de documento _tipoDocumento_).

Para las fotos se sugiere enviar siempre archivos `.jpg` y para el video `.mp4`, sin embargo AfCapture revisará el formato de video y si no es un video estándar  `.mp4` con codec `h264` lo convertirá previo a procesarlo de manera automática.

Es muy importante conservar el jobid ("jobremoto") en todas peticiones. 

Asi pues para enviar los 3 archivos debemos llamar a este método una para cada archivo.


__Respuesta__

Este método igual que el anterior devuelve una respuesta indicando si la petición fue exitosa o no


_**3. Subir Metadatos**_

Este es un metodo que utiliza el SDK Movil para subir los datos leidos por el Live OCR al servicio de AfCapture.

La funcionalidad de Live OCR del SDK Movil realiza la lectura de los datos del INE de Frente y del Reverso, los pone en un json y los devuelve al usuario. Este metodo sube este json a AfCapture para realizar el geo posicionamiento y lleva un json muy específico.

Se documentará una vez liberado el SDK Móvil sin embargo no es necesario utilizarlo para obtener resultados del face y speech recognition, sin embargo si es importante saber que se tiene que invocar antes de cerrar el ciculo con el punto 4, Enviar a Procesar el Job


_**4. Enviar a procesar el Job**_

Cuando terminamos de enviar tanto los archivos como metadatos (en caso de aplicar) lo unico que hay que hacer para finalmente indicarle al Web Api que ya puede procesar el job es invocar al siguiente método:

`/api/v1/af_process_job`

Es de tipo POST y requiere la autentificación mencionada previamente.

Como ya hemos enviado toda la información necesaria para el proceso este método solo requiere dos parámetros en forma de json

```json
{
	
	"client":"INMAR",
	"jobremoto":"201903RJ000004"
	
}
```
**client**: Igual que las peticiones anteriores debe ser `"INMAR"` a menos que se indique otra cosa
**jobremoto**: Es el número de job que queremos mandar a procesamiento y del cual ya hemos enviado toda la información y archivos