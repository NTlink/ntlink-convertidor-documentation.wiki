# Instalación 🛠️ 

Solicite la instalación a alguno de nuestros expertos o solicite los archivos de instalación  [aquí](https://ntl1nk.3cx.com.mx:5001/LiveChat81806).

Ejecute el archivo instalador 

![Carpetas](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/instala.gif)

Coloque las contraseñas de administrador del equipo. ¡Listo el servicio Convertidor NTLink ha sido instalado en su equipo!

![Carpetas](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/instala2.gif)

# Configuraciones.


El Convertidor Ntlink sfunciona mediante carpetas en donde se depositarán los txt correspondientes para la generación de los comprobantes deseados. 

Cada una de las carpetas generadas tiene una función específica en el Convertidor Ntlink, las carpetas se pueden vincular o “mapear” de la forma que deseemos en el las dentro de las configuraciones del aplicativo. Por lo que será necesario crear las carpetas siguientes carpetas en la ubicación que se desee. 

## Carpetas

* Entrada: En esta se depositarán los txt que se deseen convertir y timbrar
* Error: En esta carpeta se depositarán los txt que tengan errores de estructura y/o de validación en el llenado 
* Respaldo: en esta carpeta una vez timbrados los txt se quedarán guardados para futuras referencias
* Salida: una vez procesados los archivos txt dentro de esta carpeta encontraremos los archivos XML y PDF de los comprobantes.
* Cancela: En esta carpeta se depositan los txt de cancelación que se deseen procesar. *


![Carpetas](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/carpetillas.gif)

## Agrega RFC Emisores

Abra el icono "Configuración del Servicio" creado en el escritorio para configurar los RFC de los emisores. Para esto hay que dar clic en el botón Agregar Emisor.

Agregue los siguientes datos:

### Pestaña Archivos:
* RFCEMISOR: RFC de la razón social que emitirá los CFDI
* Tipo De Entrada: Plantilla defecto con la que funcionará el convertidor deberá seleccionar Layout NTLink
* Archivo CER: Certificado correspondiente al Sello Digital
* Archivo KEY: Llave correspondiente al sello digital.
* Contraseña: Contraseña correspondiente al Sello Digital.
* Entrada: Ruta de la carpeta de donde se tomarán los archivos layout
* Salida: Ruta de la carpeta de donde se depositarán los XML y PDF timbrados
* Respaldo: Ruta de la carpeta de donde se guardara el archivo layout (Txt) de los documentos timbrados
* Error: Ruta de la carpeta donde se colocarán los archivos que contengan un error, ya sea de llenado o estructura
* RutaLogo: Selecciona la ruta donde se encuentre el LOGO de la razon social que aparecerá en el PDF
* Segundos: Colocar 5 
* UsuarioNTLink: Correo de usuario de registro en el servicio NTLink
* ContraseñaNTlink: Contraseña correspondiente al usuario registrado en el servicio NTLink
* GeneraPDF: Marcar la casilla para que se generen los archivos PDF.
* SalidaAdicional: Se puede configurar opcionalmente una Carpeta ADICIONAL donde se colocaran los archivos PDF y XML 


![Carpetas](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/config.gif)


### Pestaña Cancela

En esta sección se configuran las carpetas que el Convertidor NTLink usará para realizar cancelaciones 

* Entrada: Ruta de la carpeta de donde se tomarán los archivos layout
* Salida: Ruta de la carpeta de donde se depositarán los XML y PDF timbrados
* Error: Ruta de la carpeta donde se colocarán los archivos que contengan un error, ya sea de llenado o estructura

### Configuración de envío de email

El Convertidor NTLink tambien permite realizar el envio de los comprobantes timbrdos via email, para ello hay que realizar las configuraciones correspondientes en la pestaña EMAIL

![email](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/correo.gif)



## Activación 

Para poder iniciar el servicio Convertidor NTLink es necesario cuente con una licencia de uso. Cada instalación incluye una licencia única. Puedes solicitar licencias para el ambiente de pruebas 💬 [Aquí](https://ntl1nk.3cx.com.mx:5001/LiveChat81806)

![Carpetas](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/licencia.gif)


## Inicio del Servicio:

Una vez configurada la licencia, para iniciar el servicio habrá que dar clic en el botón INICIAR.

![inicio](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/iniciar.gif)


## Funcionamiento.

### Timbrado TXT 

Una vez terminadas las configuraciones, el Convertidor NTlink estará listo para comenzar a procesar el timbrado. Para ello habrá que generar los archivos Layout y colocarlos en la carpeta de ENTRADA. Consulte la sección  [Ejemplos de Layout](https://github.com/NTlink/ntlink-convertidor-documentation/wiki/Ejemplos-de-layout).

 – Se coloca el documento a facturar/timbrar en formato TXT en la carpeta indicada.
 
– El convertidor procesa el archivo de entrada y, tras finalizar,se generan dos archivos: uno en formato PDF y otro en formato XML, en la carpeta SALIDA

![timbrado](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/timbradotxt.gif)



### Timbrado Excel

Del mismo modo, el Convertidor NTLink puede realizar el timbrado con un archivo de hoja de cálculo EXCEL (XLSX). Para ello habrá que generar los archivos Layout y colocarlos en la carpeta de ENTRADA. Consulte la sección  [Ejemplos de Layout](https://github.com/NTlink/ntlink-convertidor-documentation/wiki/Ejemplos-de-layout).

 – Se coloca el documento a facturar/timbrar en formato Xlsx en la carpeta indicada.
 
– El convertidor procesa el archivo de entrada y, tras finalizar,se generan dos archivos: uno en formato PDF y otro en formato XML, en la carpeta SALIDA


![Excel](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/excel.gif)