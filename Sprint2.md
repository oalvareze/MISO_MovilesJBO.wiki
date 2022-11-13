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
