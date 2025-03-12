El Convertidor NTLink cuenta con un sistema integrado de generación de logs y manejo de mensajes de error, diseñado para facilitar la detección y solución de problemas durante el proceso de timbrado y cancelación de comprobantes.

Cada error que se registra se produce al colocar un archivo txt en la carpeta ENTRADA y que este contenga algun error de validacion o de estructura. Una vez esto sucede el txt se depositará en la carpeta ERROR.


# Archivo Log

El archivo log de transacciones se genera en la ruta C:\Program Files (x86)\NT LINK\Convertidor CFDi\logs como un archivo txt.

En el log se pueden identificar: 

* Fecha y hora: Marca temporal de la operación.
* Nombre archivo procesado: Información sobre el archivo TXT ingresado para timbrado o cancelación.

![Log](https://github.com/NTlink/ntlink-convertidor-documentation/blob/master/images/log.gif)

Una vez identificado el error, será necesario corregirlo en el txt y volver a realizar el timbrado. 

En caso de errores, consulte los mensajes de error proporcionados para realizar las correcciones necesarias , para ello consulte la sección: [Reglas de validación CFDI](https://github.com/NTlink/ntlink-convertidor-documentation/wiki/Reglas-de-Validaci%C3%B3n-CFDI-%E2%9C%94%EF%B8%8F) donde podrá encontrar los catálogos de errores detallados.




