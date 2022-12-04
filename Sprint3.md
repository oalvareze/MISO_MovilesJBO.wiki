![image](https://user-images.githubusercontent.com/98789252/196051291-b53d8033-09b2-4fa9-a15a-f06b3c3673eb.png)

### Tablero
![image](https://user-images.githubusercontent.com/98661801/204105611-62516080-3604-4e90-b57f-d215050c4114.png)
----
## Flujo de trabajo
![image](https://user-images.githubusercontent.com/98716277/197905765-3d020309-e3a6-4747-9982-77f73626fc60.png)
[Grafica de velocidad](https://github.com/oalvareze/MISO_MovilesJBO/wiki/Retrospectiva#burndown-chart)

[Reflexion-Burndownchart](https://github.com/oalvareze/MISO_MovilesJBO/wiki/Retrospectiva#reflexion)

### Ramas
---  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al finalizar cada sprint, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

## Arquitectura
### Diagrama de componentes
![Diagrama en blanco - Despliegue (1)](https://user-images.githubusercontent.com/98716277/200216415-ff011fd1-a487-467b-a783-f63fc87c15b5.jpeg)

### Diagrama de despliegue
![Diagrama en blanco - Componentes](https://user-images.githubusercontent.com/98716277/198914360-0dadaea9-8a3b-49b3-88e6-68fbb5113181.jpeg)
###### _No se incluyen todos los componentes para que sea legible_

### Diagrama de dominio
![Diagrama en blanco - Dominio](https://user-images.githubusercontent.com/98716277/198918757-71200f61-e7c5-4f05-8484-9e23a68203bf.jpeg)
###### _Solo se incluyen las clases que serán usadas en la aplicación_

### Optimizaciones realizadas
Las implementaciones realizadas en nuestro código se pueden dividir en mejorar la calidad de código y utilizar mejores practicas en el desarrollo.

#### Mejora en la calidad del código
Utilizando la herramienta [SonarLint](https://www.excentia.es/que-es-sonarlint-y-como-mejora-calidad-codigo#:~:text=SonarLint%20es%20una%20extensi%C3%B3n%20IDE,seguridad%20mientras%20escribes%20el%20c%C3%B3digo.) hemos realizado mejoras:
* Eliminación de código redundante.
* Eliminación de variables e importaciones no utilizadas.
* Corrección de bug de bajo, medio y alto nivel.

#### Mejores practicas
Utilizando lo aprendido en los codeLab hemos implementado el manejo de corrutinas y manejo de cache, por ejemplo:
En los servicios de consumo hemos implementado Corrutinas:
con el fin de evitar anr en la aplicacion
** Servicio consumo de albumes sin corrutinas** 
![image](https://user-images.githubusercontent.com/98661801/202751631-e2bea5a4-60be-4450-bc70-320193994ef5.png)
de igual manera se hace optimizaciones en el codigo para reducir el uso de la memoria como se observa en la siguiente imagen 
<br>
![image](https://user-images.githubusercontent.com/98716277/202957131-f1d5b6d4-1c42-477f-9877-4ee082b1d7e2.png)

** Servicio consumo de albumes con corrutinas** 
![image](https://user-images.githubusercontent.com/98661801/202752015-2ceb8980-0107-4ec5-97d6-449e1b2320c5.png)

Hemos implementado la cache para los datos detalle de album, y de los coleccionistas:
![image](https://user-images.githubusercontent.com/98661801/202752257-de6fa80f-e83f-43ee-9fdd-52e8e3a66b69.png)<br>
Para las imagenes:
![image](https://user-images.githubusercontent.com/98716277/202966265-ea4a95a3-ff52-4e7f-bd33-2757231cb2a0.png)


## Estrategia de pruebas

### Objetivos
* Detectar defectos durante el uso de la aplicación. 
* Validar que el código tenga un gran porcentaje en cobertura por medio de pruebas unitarias. 
* Observar el comportamiento de los componentes que conforman la aplicación.

###  TNT (Técnicas, Niveles y Tipos) de pruebas
| Nivel       | Tipo        | Técnica                | Objetivo                                                                                                                                                     |
| ----------- | ----------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Integración | Funcional   | Automatización de APIs | Observar cómo interactúan las diferentes vistas de la aplicación entre sí, realizando pruebas e2e con la herramienta espresso                                |
| Sistema | Caja Negra | pruebas aleatorias, GUI ripping| Observa como se comparta la aplicación con pruebas aleatorias utilizando la herramienta Monkeys|
| Sistema | Caja Negra | Manual |Validar que la aplicacion cumpla con los requerimientos de accesibilidad|

### Escenario de Pruebas
#### E2E
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Usuario/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



ID | Funcionalidad | Nombre | Tipo | Descripcion
-- | -- | -- | -- | --
E2E01 | Listar-Detallar album | Filtrar albums | Positiva | Se filtran los albums por genero, luego   se accede al detalle de un album
E2E02 | Listar coleccionista | Listar coleccionista | Positiva | Se verifica se lista correctamente los   coleccioniosta
E2E03 | Buscar el nombre de un coleccionista | Listar coleccionista | Positiva | Se utiliza la barra de busqueda para   buscar a un coleccionista determinado
E2E04 | Detallar coleccionista | Ver el detalla de un coleccionista | Positiva | Se ve los detalle de un coleccionista   especifico
E2E05 | Detallar coleccionista | Ver el detalla de un coleccionista y   validar su artista favorito | Positiva | Se muestran cuales son los artistas   favorito de un coleccionista
E2E06 | Detallar coleccionista | Ver el detalla de un coleccionista y   validar el precio de su album | Positiva | Se ve los albums de un coleccionista   especifico
E2E07 | Crear album | Crear album con campos vacios | Negativa | Se intenta crear un album con campos   vacios
E2E08 | Crear album | Crear Album con url invalida | Negativa | Se intenta crear un album con una url no   valida
E2E09 | Crear album | Crear Album confecha invalida | Negativa | Se intenta crear un album con fechas   invalidas
E2E10 | Crear album | Crear album | Positiva | Se crea un album
E2E11 | Listar Artista | Listar artista | Positiva | Listar todos los artistas
E2E12 | Detallar artista | Detallar artistas | Positiva | Ver los detalles de un artista especifico
E2E13 | Asociar album | Asociar album con artista | Positiva | Actualizar album de un artista



</body>

</html>

# Resultados
![image](https://user-images.githubusercontent.com/98716277/205514847-2b2c81ee-37fe-4074-9686-edac9d59eccc.png)

**Nota**: _Para la ejecución de las pruebas e2e se recomienda utilizar un dispositvo pixel 2  o con unas dimensiones mayores a H: 145.7 mm (5.74 in) W: 69.7 mm (2.74 in)  debido a que las pruebas de crear album pueden fallar_

#### Pruebas con Monkeys
Se utilizo el siguiente comando para ejecutar las pruebas:

```bat
./adb shell monkey --throttle 200 -p com.example.vinilos -v 1000
```

Prueba corta:
https://user-images.githubusercontent.com/98661801/204109937-6e6cfaf8-d697-4974-8a51-0be8c5a6b2cc.mp4

[Ver prueba completa](https://uniandes-my.sharepoint.com/:i:/r/personal/js_riveraa1_uniandes_edu_co/Documents/Monkeys-Moviles/MonkeyShortExample.gif?csf=1&web=1&e=cNybSu)

____
## Desempeño
Se hacen 2 pruebas de desempeño una iniciando la aplicacion recien instalada y la otra abriendo la aplicacion por segunda vez. El dispositivo usado es un  samsung galaxy A50 para la grabacion de este perfilamiento se navega sobre todas las vistas posibles, se cargan 5 albums de la base de datos, y se actualizan los albums de un artista.
![image](https://user-images.githubusercontent.com/98716277/205517472-aaa4cfaf-62d0-4431-b961-04fd66c1165d.png)
_Grafica inciando la aplicacion por primera vez_ 
![image](https://user-images.githubusercontent.com/98716277/205517790-4bd01d19-b3d9-48ff-ae8d-1fa1c92fa01a.png)
_Grafica iniciando la aplicacion por segunda vez_
Observamos que gracias al uso de tecnicas de cache la memoria del dispositivo el uso de memoria es menor porque las imagenes, los albums, los artistas y coleccionista se encontraban en cache
## Perfilamiento
Realizamos revisión de micro mejoras para tratar de aumentar la calidad de la aplicación
En la siguiente imagen podemos ver el nombre del _fragment_ _AlbumCollectorFragment_, este fragment fue llamado al validar los albumnes del coleccionista, al validar la herramienta Profile de Android Studio nos percatamos que este fragment nunca se destruye, al devolvernos por las diferentes vistas de la aplicación el fragment seguia apareciendo dentro de los procesos, consumiendo memoria y CPU sin necesidad

![image](https://user-images.githubusercontent.com/98661801/204925680-3550cf0c-57ab-4efd-a3bc-cfc90835af95.png)

____

## Accesibilidad

### Analisis de accesibilidad
### Buenas practicas de accesibilidad
* La aplicación Vinilos Music ha implementando **Lectores de pantalla** para mitigar las barreras que le impiden a un usuario con problemas de visión interactuar con la app y poder entender el contenido presentado. Para lograr lo anterior se ha agregado a cada _boton_, _textView_, _spinner_, una descripción significativa, con el siguiente atributo en el elemento grafico:
  ```xml
  android:contentDescription="@string/artist_rv_list"
  ```
  Apoyados de la herramienta TalkBack del paquete de ayuda de accesibilidad de Google, se logra un excelente complemento. Para activar _TalkBack_ es necesario ir a:
  1. Configuración.
  2. Accesibilidad.
  3. Buscar TalkBack.
  4. Tocar Activar o deslizar a Encendido.

  Así mismo para mejorar la disponibilidad de los lectores de aplicación se ha utilizado el atributo `android:hint` que permite agregar texto que brinde ejemplo de que información se espera en el campo de texto.
  ```xml
  android:hint="@string/buscador"
  ```

* La aplicación utiliza **señales o iconos** para favorecer a los usuarios daltónicos.
* La aplicación utiliza en la mayoría de sus componentes un tamaño mayor al recomendado en la página de [android developers (48dp x 48dp)](https://developer.android.com/guide/topics/ui/accessibility/apps#large-controls).
* Se implementa internacionalizacion para el idioma español e ingles (Para cambiar de idioma se debe cambiar el idioma del dispostivo a español o ingles)

* Se utiliza android lint para solucionar posibles problemas de accesibilidad
![image](https://user-images.githubusercontent.com/98716277/204924640-ed231818-597d-4a96-8afc-f882a71477a3.png)<br>
_Las advertencias mostradas son principalmente la falta de descripcion de algunas imagenes y que algunos widgets eran inaccesibles por medio de un teclado para solucionar esto se agrego el atributo "focusable" asignandoles el valor de true_<br>
## Test de accesibilidad
Para las pruebas de accesibilidad se utilizo la herramienta de android lint y la aplicacion test de [accesibilidad](https://play.google.com/store/apps/details?id=com.google.android.apps.accessibility.auditor&hl=es&gl=US)<br>

Utilizando la aplicacion dea accesibilidad encontramos los siguientes errores:
* El radio del contraste del texto en algunos componentes era menor a 4.50:1
* Algunos componentes no tenian una altura minima de 48dp
* No todos los recyclerviews tenian descripcion
* Los elementos que se listaban en la vista para asociar albums no podian ser diferenciados correctamente por la funcion de talkback
[Informe de accesibilidad](https://uniandes-my.sharepoint.com/:p:/g/personal/b_gonzalezp_uniandes_edu_co/EQJ0_A413V5Aujj4QcS2gNgBK6t1j8BC_D0VRpUNFVuBig?e=n7a9Vl)

