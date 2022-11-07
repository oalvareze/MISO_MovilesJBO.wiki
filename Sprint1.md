![image](https://user-images.githubusercontent.com/98716277/200214270-ae761dc4-d900-4399-b74b-8fa25a2aa85d.png)
![image](https://user-images.githubusercontent.com/98716277/200214347-1b5b1bf9-f980-4a47-b77b-963591ff5d4b.png)

# Flujo de trabajo
![image](https://user-images.githubusercontent.com/98716277/197905765-3d020309-e3a6-4747-9982-77f73626fc60.png)



## Ramas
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
_No se incluyen todos los comoponentes para que sea legible_
### Diagrama de dominio
![Diagrama en blanco - Dominio](https://user-images.githubusercontent.com/98716277/198918757-71200f61-e7c5-4f05-8484-9e23a68203bf.jpeg)
_Solo se incluyen las clases que seran usadas en la aplicacion_
# Estrategia de pruebas
## Objetivos
Objetivos: 
Objetivos:
* Detectar defectos durante el uso de la aplicación. 

* Validar que el código tenga un gran porcentaje en cobertura por medio de pruebas unitarias. 

* Observar el comportamiento de los componentes que conforman la aplicación. 
##  TNT (Técnicas, Niveles y Tipos) de pruebas
| Nivel       | Tipo        | Técnica                | Objetivo                                                                                                                                                     |
| ----------- | ----------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Integración | Funcional   | Automatización de APIs | Observar cómo interactúan las diferentes vistas de la aplicación entre sí, realizando pruebas e2e con la herramienta espresso                                |
| Unitaria    | Caja blanca | Pruebas aleatorias     | Verificar el uso de pruebas unitarias en la entrega de los desarrollos al repositorio, para obtener mayor probabilidad de cubrimiento de entradas y estados. |


# Escenario de Pruebas
## Pruebas unitarias
Se realizaron las pruebas unitarias sobre los viewmodel de listar (AlbumListViewModel.kt) y detalle (AlbumDetailViewModel.kt) para esto se utiliza la libreria mockK que permite imitar clases y realizar pruebas, en este causo se usa para imitar la clase AlbumRepository.kt para no hacer peticiones al backend
| ID   | Funcionalidad  | Nombre                       | Tipo     | Descripcion                                                                                  |
| ---- | -------------- | ---------------------------- | -------- | -------------------------------------------------------------------------------------------- |
| LA01 | Listar Albums  | Obtener  un album            | Positiva | Llena la lista de albums y verifica que el primer album tiene un nombre asigando             |
| LA02 | Listar Albums  | Obtener el numero de generos | Positiva | Llena una lista de albums con 2 generos diferentes y verifica que se crearon esos generos    |
| LA03 | Listar Albums  | Listar Albums                | Positiva | Llena una lista de albums y filtra la lista dado un genero                                   |
| LA04 | Listar Albums  | Error al listar              | Negativa | Se retorna un error y verifica que la lista esta vacia                                       |
| DA01 | Detallar album | Obtener un album             | Positiva | Se crea un album y verifica que tiene un nombre asignado, con comentarios y tracks asociados |
| DA02 | Detallar album | Error al obtener un album    | Negativa | Se retorna un error y verifica que el album es nulo                                          |

## Pruebas E2E
Se realiza uso de la herramienta espresso para realizar las pruebas e2e.



ID | Funcionalidad | Nombre | Tipo | Descripcion
-- | -- | -- | -- | --
E2E01 | Listar-Detallar album | Filtrar albums | Positiva | Se filtran los albums por genero, luego se accede al detalle de un album
E2E02 | Listar-Detallar album | Ver comentarios | Positiva | Se ve el detalle de 2 albums uno con comentario  y otro sin comentario
E2E03 | Listar-Detallar album | Ver tracks | Positiva | Se ve el detalle de 2 albums uno con tracks y otro sin tracks

### Resultado estrategia de pruebas

Al finalizar la estrategia de pruebas propuesta aseguramos que las dos historias de usuario realizadas en este sprint, se integraron de forma correcta, no encontramos problemas técnicos y la aplicación cumple con una buena cobertura de código, minimizando los errores, dando calidad a los desarrollos y aplicación.
#### Pruebas unitarias
![image](https://user-images.githubusercontent.com/98716277/200201313-67880a81-6be0-47e1-b1b3-91ab7de9d933.png)

#### Pruebas E2E

Para este tipo de pruebas es posible que a la primera ejecución falle debido a que la aplicación hasta ahora esta iniciando, al igual la comunicación con el servicio rest puede ser lento, **si falla**, **_por favor probar nuevamente_**, para solucionar esto en proximas entregas se pueden utilizar DAO para guardar la informacion y no tener que realizar peticiones al servicio web todo el tiempo.

![image](https://user-images.githubusercontent.com/98716277/200201817-43610cd8-e9ac-4b8d-9c5d-7befd482c8cf.png)


