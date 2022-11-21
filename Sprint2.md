## Backlog Sprint 2
![image](https://user-images.githubusercontent.com/98661801/201525331-8cefe62d-cf73-4fa0-b1fa-e5e6f36ebcc2.png)

### Tablero
![image](https://user-images.githubusercontent.com/98661801/201525399-dd4bd455-c72d-4779-8473-21736339e1aa.png)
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


### Escenario de Pruebas
### E2E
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

ID | Funcionalidad | Nombre | Tipo | Descripcion
-- | -- | -- | -- | --
E2E01 | Listar-Detallar album | Filtrar albums | Positiva | Se filtran los albums por genero, luego   se accede al detalle de un album
E2E02 | Listar coleccionista | Listar coleccionista | Positiva | Se verifica se lista correctamente los coleccioniosta
E2E03 | Buscar el nombre de un coleccionista | Listar coleccionista | Positiva | Se utiliza la barra de busqueda para buscar a un coleccionista   determinado
E2E04 | Detallar coleccionista | Ver el detalla de un coleccionista | Positiva | Se ve los detalle de un coleccionista especifico
E2E05 | Detallar coleccionista | Ver el detalla de un coleccionista y validar su artista favorito | Positiva | Se muestran cuales son los artistas favorito de un coleccionista
E2E06 | Detallar coleccionista | Ver el detalla de un coleccionista y validar el precio de su album | Positiva | Se ve los albums de un coleccionista especifico
E2E07 | Crear coleccionista | Crear album con campos vacios | Negativa | Se intenta crear un album con campos vacios
E2E08 | Crear coleccionista | Crear Album con url invalida | Negativa | Se intenta crear un album con una url no valida
E2E09 | Crear coleccionista | Crear Album confecha invalida | Negativa | Se intenta crear un album con fechas invalidas
E2E10 | Crear coleccionista | Crear album | Positiva | Se crea un album

Para la ejecucion de las pruebas e2e se recomienda utilizar un dispositvo pixel 2  o con unas dimensiones mayores a H: 145.7 mm (5.74 in) W: 69.7 mm (2.74 in)  debido a que las pruebas de crear album pueden fallar

Resultados
![image](https://user-images.githubusercontent.com/98716277/202963548-e761ef58-6638-44a5-a9fb-87e72ad4e918.png)

## Grafica de recursos 
![image](https://user-images.githubusercontent.com/98716277/202967902-3d1d894b-ea0d-43aa-8ce2-f1855b184e8c.png)
Se puede observar la grafica de perfilamiente para un dispositivo samsung galaxy A50 para la grabacion de este perfilamiento se subieron 2 archivos y se cargan 5 albums de la base de datos gracias al guardado del cache la cpu no tiene que realizar mucho trabajo sin embargo se observa que la memora aumenta debido a que se cargan todas las imagenes lo que influye en el uso de esta
![image](https://user-images.githubusercontent.com/98716277/202968556-53ce3be9-2a88-4837-bc58-40e2321c29d3.png)
























































