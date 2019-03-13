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


La respuesta es muy sencilla, igual un json.
```json
{
    "result": "ok",
    "version": "1.5.6_20190305_custom"
}
```

**result**: devuelve "ok" si se envió correctamente o "error" en caso de que algo falló.

En caso de error, también aparece un atributo "desc" en el json indicando el origen del mismo, como ejemplo una petición con un error en el formado del json de "datas".

```json
{
    "desc": "error recibiendo datos de archivo [filed] o json [datas], verifique que su json [datas] este bien formado, recuerde que se espera una peticion multipart/form-data",
    "result": "error",
    "version": "1.5.6_20190305_custom"
}
```

Del mismo modo, todas la peticiones con código de respuesta HTTP 200 son un proceso correcto y cualquier otra cosa, 400,403, 404 representan un error que siempre incluirá un json.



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

El ejectutar este método representa 2 cosas.

1. Ya hemos mandado todos los documentos que necesitábamos mandar
2. Estamos listos para que el job sea procesado en la nube

Cuando lo ejecutamos mandamos el job a un pool de procesos que realizan la operación integral utilizando todos los archivos que fueron enviados.

__Respuesta__

Este método igual que el anterior devuelve una respuesta indicando si la petición fue exitosa o no.

El ejecutar este método significa que ya lo mandamos a procesar, sin embargo el resultado lo obtendremos consultando otro método. Esta es una respuesta típica de este método:

```json
{
    "result": "ok",
    "version": "1.5.6_20190305_custom"
}
```

Igual que otras respuestas anteriores el método nos devuelve -"result"_ con un _"ok"_ o un _"error"_ además de que también se utilizan los códigos de respuesta de HTTT, 200 es que todo corrió correctamente, o 400,401,403, 500 en caso de error. En todo caso siempre devolverá un json con el atributo "desc" donde indica mayor detalle del error


_**5. Consultar estatus de job**_

Una vez que terminamos un job y lo mandamos a procesar podemos estar consultando el estatus del mismo para saber si los resultados ya están listos.

Una de las mejoras a corto plazo (finales marzo/2019) es agregarle un _webhook_ como parámetro en el envío a procesar del job, de este modo AfCapture lanzará una petición al _webhook_ que se proporcione cuando el proceso haya terminado. Normalmente un _webhook_ es una url con cierto formato, en este caso se piensa utilizar nada mas como parámetros GET el _"jobremoto"_ y el _"client"_.

Adicional a esto también se agregará un correo electrónico a donde se enviará un mensaje avisando de la terminación del proceso.

El proceso no tarda mas de 1 minuto en terminar.


`/api/v1/af_get_jobestatus/<client>/<job>`

Es de tipo GET y requiere la autentificación mencionada previamente.

En este caso el método requiere que en el URL se conforme la petición, por ejemplo, si queremos solicitar el estatus del job _201903RJ000004_ entonces mandariamos una petición como la siguiente:

`/api/v1/af_get_jobestatus/INMAR/201903RJ000004`

Poniendo el URL completo y tomando como ejemplo el URL ficticio api.winstondata.com

`https://api.winstondata.com/api/v1/af_get_jobestatus/INMAR/201903RJ000004`

Tenemos entonces una solicitud GET, sin olvidar que es necesario enviar los _"header"_ necesarios para la autentifcación con el Bearer y el token.

Ejemplo de solicitud para obtener el estatus de un job en Java:

```java 
OkHttpClient client = new OkHttpClient();

Request request = new Request.Builder()
  .url("https://api.winstondata.com/api/v1/af_get_jobestatus/INMAR/201903RJ000004")
  .get()
  .addHeader("Authorization", "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpbnRlcm5hb")
  .addHeader("cache-control", "no-cache")
  .build();

Response response = client.newCall(request).execute();

```

Obtendremos como respuesta un json, con el estatus del job:

```json
{
    "data": {
        "desc": "TERMINADO",
        "estatus": 6000    
     },
    "result": "ok",
    "version": "1.5.6_20190305_custom"
}
```

**result**: Nuevamente, si este viene con un "ok" significa que existen datos a utilizar en el atributo "data". En caso de error tendremos el ya descrito "desc" con la descripción del error
**data**: _estatus_ Este código es el más importante ya que es el que determina si ya podremos obtener el resultado del proceso o no, _desc_ es la descripción legible del estatus

Estos son los posibles estatus que se pueden recibir.
```
0       RECIBIENDO 

5003    RECIBIDO 

5010    PROCESANDO 

5015    ERROR AL PROCESAR 

6000    TERMINADO
```

Igual que los otros métodos, un resultado HTTP 200 significa que tenemos datos ok y cualquier otro que existió algún error en el proceso.


_**6. Obtener resultado del job**_

El ultimo método es el que nos permite obtener el json con el resultado del proceso.
Este solo se debe ejecutar una vez que el estatus del job nos de como resultado 6000, de otro modo devolverá un error.

La petición es muy similar a la de consulta de estatus

`/api/v1/af_get_jobestatus/<client>/<job>`

Es un GET y no debemos olvidar el metodo de autentificaión definido previamente con el Bearer y token.

Retomando el ejemplo de consulta de estatus, obtenemos el resultado del job _"201903RJ000004"_:

`/api/v1/af_get_jobresult/INMAR/201903RJ000004`


Ejemplo en Java:

```java
OkHttpClient client = new OkHttpClient();

Request request = new Request.Builder()
  .url("http://spiceml1.azurewebsites.net/api/v1/af_get_jobresult/INMAR/201903RJ000004")
  .get()
  .addHeader("Authorization", "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpbnRlcm5hb")
  .addHeader("cache-control", "no-cache")
  .build();

Response response = client.newCall(request).execute();

```


Obtenemos como respuesta un json:

```json
{
        "result": "ok",
	"version": "1.5.6_20190305_custom",	  
	"process_result": {
		"face_recognition": {
			"confidence": 92.26137438455265,
			"docs": "ine vs video frame",
			"ine_face": "https://afcapture.blob.core.windows.net/jobs/201903RJ000004/INE_FRENTE_0004668042.jpg.face.jpg?se=2019-03-14T22%3A25%3A39Z&sp=r&sv=2018-03-28&sr=b&sig=eQmOTtvtwMtCPxVq3kkp9ZOLzpguCFOneYZ8SdXTRoY%3D",
			"match": true,
			"plugins": [{
					"data": {
						"acc_pred": 80.6567611694336,
						"label_pred": "no cap"
					},
					"name": "cap"
				},
				{
					"data": {
						"pred": true
					},
					"name": "open_eyes"
				},
				{
					"data": {
						"acc_pred": 99.02105331420898,
						"label_pred": "no eyeglasses"
					},
					"name": "eyeglasses"
				},
				{
					"data": {
						"gender": "Female"
					},
					"name": "gender_age"
				}
			],
			"video_face": "https://afcapture.blob.core.windows.net/jobs/201903RJ000004/R_0004668042_20181204_142508.mp4.jpg?se=2019-03-14T22%3A25%3A39Z&sp=r&sv=2018-03-28&sr=b&sig=7Vi0vXCXf7XLn7NuEyscyxif2kpFkkBjnmRoaorWmWg%3D"
		},
		"speech": {
			"gender_audio": "female",
			"meta": {
				"ARCHIVO": "NONE",
				"CLIENTE_APELLIDO_MATERNO": "CASTILLO",
				"CLIENTE_APELLIDO_PATERNO": "TORRES",
				"CLIENTE_NOMBRE": "JOYCE ALEJANDRA",
				"CLIENTE_TELEFONO": "8116607649",
				"CUMPLE_PROTOCOLO": "SI",
				"PROMOTOR_APELLIDO_MATERNO": "",
				"PROMOTOR_APELLIDO_PATERNO": "GUTIÉRREZ",
				"PROMOTOR_NAP": "1234567891",
				"PROMOTOR_NOMBRE": "FERNANDO",
				"SIMILARITY": "0.7954546",
				"VARIABLE": ""
			},
			"transcript": "Joyce Alejandra Torres Castillo con número de teléfono 81 1660 7649 manifiesto Qué es mi voluntad registrar mi cuenta individual en Banorte entrega de la documentación correspondiente al agente promotor Fernando Gutiérrez con número 1234 5678 91 kilo una explicación detallada de las implicaciones del Rey "
		}
	}	
}

```

Este json es muy interesante el analizarlo y aparecen diferentes secciones.

**result**:  Igual que en todos los casos este puede ser "ok" o "error"
**process_result**: Contiene el resultado del proceso, tanto en face recognition como en speech


***

**process_result.face_recognition**: Contiene el resultado específico del face recognition

aquí una subsección:

```json
"face_recognition": {
	"confidence": 92.26137438455265,
	"docs": "ine vs video frame",
	"ine_face": "https://afcapture.blob.core.windows.net/jobs/201903RJ000004/INE_FRENTE_0004668042.jpg.face.jpg?se=2019-03-14T22%3A25%3A39Z&sp=r&sv=2018-03-28&sr=b&sig=eQmOTtvtwMtCPxVq3kkp9ZOLzpguCFOneYZ8SdXTRoY%3D",
	"match": true,
        "video_face": "https://afcapture.blob.core.windows.net/jobs/201903RJ000004/R_0004668042_20181204_142508.mp4.jpg?se=2019-03-14T22%3A25%3A39Z&sp=r&sv=2018-03-28&sr=b&sig=7Vi0vXCXf7XLn7NuEyscyxif2kpFkkBjnmRoaorWmWg%3D",

        "plugins": [{}]
       ........

```
**face_recognition.confidence**: Significa el grado de confianza en el "parecido" de los rostros del INE vs rostro obtenido del video. Si este campo es mayor o igual a 90.00 entonces se toma como un "match".
**docs**: Solo es un indicador de qué fue lo que comparó, para este producto en específico no cambia
**ine_face**: Contiene el URL donde se puede descargar la foto frontal estandarizada del INE que se utilizó para el face recognition.
**video_face**: Contiene el URl donde se puede descargar la foto frontal estandarizada del video que se utilizó para el face recognition
**plugins**: Plugins es un arreglo de objetos json del tipo  `{"name":"", "data":{}}`, este arreglo es especial ya que contiene diversas validaciones que aplica AfCapture a la foto obtenida del video.


_Descripcion de Plugins de Face Recognition_

Cada plugin tiene un "name", actualmente existen 3 plugins

* Detección de gorra "name"="cap"
* Detección de lentes "name"="eyeglasses"
* Detección de ojos abiertos "name"="open_eyes"
* Estimación del género de la persona "name"="gender_age"

_Plugin "cap"_

Este plugin tiene en "data" el resultado del analisis:

**"label_pred"**: Determina el resultado del análisis de la gorra, puede ser "cap" o "no cap"

**"acc_pred"**: Determina la probabilidad  de que la estimación de "label_pred" sea cierta

_Plugin "open_eyes"_

Este plugin solo determina si los ojos están o no abiertos

"data" solo contiene un resultado "pred" y este es solo `true` o `false`

_Plugin "eyeglasses"_

Este plugin determina si la persona tiene o no lentes en la foto

**"label_pred"**: Determina el resultado del análisis de los lentes, puede ser "eyeglasses" o "no eyeglasses"

**"acc_pred"**: Determina la probabilidad de que la estimación de "label_pred" sea cierta

_Plugin "gender_age"_

Este plugin estima el género de la persona que aparece en la foto, "data" por el momento solo tiene "gender" que puede ser "Female" o "Male".


```json
                             "plugins": [{
					"data": {
						"acc_pred": 80.6567611694336,
						"label_pred": "no cap"
					},
					"name": "cap"
				},
				{
					"data": {
						"pred": true
					},
					"name": "open_eyes"
				},
				{
					"data": {
						"acc_pred": 99.02105331420898,
						"label_pred": "no eyeglasses"
					},
					"name": "eyeglasses"
				},
				{
					"data": {
						"gender": "Female"
					},
					"name": "gender_age"
				}
			]

```

Con esto describimos el face recognition y los plugins que incluye, que conforme vaya evolucionando la herramienta se irán agregando más.

**process_result.speech**: Contiene el resultado específico del speech tambien con varios campos de resultado


**gender_audio**: Contiene la estimación del género detectado en el audio de la persona que habla

**meta**: contiene varios campos relativos a la extracción de datos conforme al protocolo de registro o traspaso.
Además el campo "SIMILARITY" dentro de "meta" informa de la probabilidad de apego al protocolo y el campo 
"CUMPLE_PROTOCOLO" indica si la persona cumplió con decir el protocolo o no.
El resto de campos dentro de "meta" es muy claro el significado.

**transcript**: La transcripción completa del audio

```json

              "speech": {
			"gender_audio": "female",
			"meta": {
				"ARCHIVO": "NONE",
				"CLIENTE_APELLIDO_MATERNO": "CASTILLO",
				"CLIENTE_APELLIDO_PATERNO": "TORRES",
				"CLIENTE_NOMBRE": "JOYCE ALEJANDRA",
				"CLIENTE_TELEFONO": "8116607649",
				"CUMPLE_PROTOCOLO": "SI",
				"PROMOTOR_APELLIDO_MATERNO": "",
				"PROMOTOR_APELLIDO_PATERNO": "GUTIÉRREZ",
				"PROMOTOR_NAP": "1234567891",
				"PROMOTOR_NOMBRE": "FERNANDO",
				"SIMILARITY": "0.7954546",
				"VARIABLE": ""
			},
			"transcript": "Joyce Alejandra Torres Castillo con número de teléfono 81 1660 7649 manifiesto Qué es mi voluntad registrar mi cuenta individual en Banorte entrega de la documentación correspondiente al agente promotor Fernando Gutiérrez con número 1234 5678 91 kilo una explicación detallada de las implicaciones del Rey "
		}

```

Esta petición también es susceptible a devolver algún error, se debe vigilar el HTTP 200 el cual significará siempre que se ha devuelto un resultado o 400, 401, 403, 500 un error. Siempre tendremos tambien "desc" que en caso de un error nos informará del problema.

# Importante

No olvidar que toda petición requiere autenfiticación con Bearer
Se proporcionará el URL en donde se podrán hacer pruebas por otro medio





