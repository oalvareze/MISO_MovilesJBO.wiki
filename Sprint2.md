## Backlog Sprint 2
![image](https://user-images.githubusercontent.com/98661801/201525331-8cefe62d-cf73-4fa0-b1fa-e5e6f36ebcc2.png)

### Tablero
![image](https://user-images.githubusercontent.com/98661801/201525399-dd4bd455-c72d-4779-8473-21736339e1aa.png)
----
## Flujo de trabajo
![image](https://user-images.githubusercontent.com/98716277/197905765-3d020309-e3a6-4747-9982-77f73626fc60.png)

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
** Servicio consumo de albumes sin corrutinas** 
![image](https://user-images.githubusercontent.com/98661801/202751631-e2bea5a4-60be-4450-bc70-320193994ef5.png)
** Servicio consumo de albumes con corrutinas** 
![image](https://user-images.githubusercontent.com/98661801/202752015-2ceb8980-0107-4ec5-97d6-449e1b2320c5.png)

Hemos implementado la cache para los datos detalle de album:
![image](https://user-images.githubusercontent.com/98661801/202752257-de6fa80f-e83f-43ee-9fdd-52e8e3a66b69.png)

## Estrategia de pruebas

### Objetivos
* Detectar defectos durante el uso de la aplicación. 
* Validar que el código tenga un gran porcentaje en cobertura por medio de pruebas unitarias. 
* Observar el comportamiento de los componentes que conforman la aplicación.

###  TNT (Técnicas, Niveles y Tipos) de pruebas
| Nivel       | Tipo        | Técnica                | Objetivo                                                                                                                                                     |
| ----------- | ----------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Integración | Funcional   | Automatización de APIs | Observar cómo interactúan las diferentes vistas de la aplicación entre sí, realizando pruebas e2e con la herramienta espresso                                |
| Unitaria    | Caja blanca | Pruebas aleatorias     | Verificar el uso de pruebas unitarias en la entrega de los desarrollos al repositorio, para obtener mayor probabilidad de cubrimiento de entradas y estados. |

### Escenario de Pruebas
