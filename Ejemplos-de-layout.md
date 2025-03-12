Bienvenido a la seccion de ejemplos, en esta sección encontrará la base para la generación del layout correspondiente asi como el diccionario de datos. 



# Descarga del diccionario de datos NTLInk

Nuestro aplicativo trabaja con plantillas de archivos txt, que al cumplir con la estructura correcta y las validaciones correspondientes, entregan al cliente su XML timbrado y sellado así como la representación gráfica del cfdi (PDF). Cabe mencionar que el Convertidor NTlink permite el timbrado masivo, procesando archivos txt en un tiempo estimado de 5 segundos por archivo.

El archivo layout txt está dividido por líneas que representan un grupo de datos del comprobante cfdi. Las atributos correspondientes a cada línea se separan por el carácter pipe ( | ) y deben cumplir estrictamente con el orden definido en el diccionario de datos. 

[Descarga aquí:](https://docs.google.com/spreadsheets/d/1cwuhO366mRTawYLGXmxXoUTzSZXntLGO/edit?usp=sharing&ouid=115325251182359867105&rtpof=true&sd=true) 

Este archivo le ayudará con la generación del layout, ya que indica el tipo de dato, posición y limite de caracteres por campo. 

INGRESO 🧾 

El complemento de factura 4.0 "INGRESO" es simplemente un CFDI de tipo "I" (Ingreso), usado para registrar ventas o prestación de servicios, cumpliendo con los requisitos del SAT en su versión 4.0.

````
COMP||00001|43767|04100|I|01|PUE|0|100.56||116.65|MXN|||||Factura|||
E|EKU9003173C9|NTLINK PRUEBA|601||||||
R|XAXX010101000|RAZON SOCIAL CLIENTE|G01|||soporte@ntlink.com.mx|soporte3@ntlink.com.mx|DIRECCION CLIENTE|
C|1|76111500||1|H87|Pza|Prueba de llenado|100.56|100.56|||||
ITC|1|100.56|002|Tasa|0.160000|16.09|
IT|002|Tasa|0.160000|16.09|
TIMP|16.09||
AD|0|0|0|0|0|0|0|0||||||
FIN
````





