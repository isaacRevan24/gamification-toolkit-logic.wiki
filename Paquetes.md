* main
Su trabajo es iniciar el server, agrupar routers y crear cualquier configuración en tiempo de compilación.

* handler 
Punto de entrada al servicio. Todos los paths expuestos por gin van en esta zona. 

* repository 
Paquete que centraliza la lógica de bd. 

* Model 
Contiene los structs que mapean objetos de traspaso de data DTO.

* util
Contiene metodos genericos de uso general en todo el proyecto.

* api
Contiene la documentación de la api en formato openapi 3.0 en tipo de file .yaml 

* config
Cualquier file requerido para la configuración del proyecto. 