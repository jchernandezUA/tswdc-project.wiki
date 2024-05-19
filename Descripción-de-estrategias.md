## Descripción de estrategias Cypress

### Pool de Datos A-Priori

Descripción: Esta estrategia consiste en un conjunto predefinido de datos organizados antes de las pruebas, basados en conocimientos previos de la aplicación, en este caso Ghost; 

Integración: En cypress se usaron archivos JSON generados en Cucumber los cuales se separaron dependiendo el tipo de prueba, estos Json actuan como el conjunto de datos predefinidos para estas preubas. 

### Pool de Datos (Pseudo) Aleatorio Dinámico

Descripción: Esta estrategia genera datos durante la ejecución basándose en patrones identificados previamente y algoritmos pseudoaleatorios.

Integración: Para esta estrategia usamos una integración con el API de Mockaroo, de esta forma nos es posible consultar datos creados aleatoriamente basados en reglas y patrones durante la ejecución de la prueba. En el caso de Kraken fue necesario definir steps adicionales en los cuales se definía la consulta a los datos aleatorios con el uso de la librería Axios. Para ello se realizó la solicitud GET y se escogió para cada escenario al azar uno o varios de los datos obtenidos.

### Escenario con datos aleatorios (Random)

Descripción: Esta estrategia crea secuencias de prueba con datos aleatorios para simular el comportamiento impredecible de los usuarios.

Integración: En este caso de Kraken se hizo uso de su integración con la librería de Faker, descrita en la [documentación del proyecto](https://github.com/TheSoftwareDesignLab/Kraken/tree/gh-pages#use-fake-strings-in-tests). Los datos fueron reutilizados en los escenarios en los que fue necesario. Fue necesario añadir fakerjs como dependencia.


## Descripción de estrategias Cypress