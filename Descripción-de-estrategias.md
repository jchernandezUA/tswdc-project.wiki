## Descripción de estrategias Kraken

### Pool de Datos A-Priori

Descripción: Esta estrategia consiste en un conjunto predefinido de datos organizados antes de las pruebas, basados en conocimientos previos de la aplicación, en este caso Ghost.

Integración: Utilizamos estructuras como los Scenario Outlines para definir estos datos, en el caso de Kraken fue posible a través de la definición Cucumber del escenario.

### Pool de Datos (Pseudo) Aleatorio Dinámico

Descripción: Esta estrategia genera datos durante la ejecución basándose en patrones identificados previamente y algoritmos pseudoaleatorios.

Integración: Para esta estrategia usamos una integración con el API de Mockaroo, de esta forma nos es posible consultar datos creados aleatoriamente basados en reglas y patrones durante la ejecución de la prueba. En el caso de Kraken fue necesario definir steps adicionales en los cuales se definía la consulta a los datos aleatorios con el uso de la librería Axios. Para ello se realizó la solicitud GET y se escogió para cada escenario al azar uno o varios de los datos obtenidos.

### Escenario con datos aleatorios (Random)

Descripción: Esta estrategia crea secuencias de prueba con datos aleatorios para simular el comportamiento impredecible de los usuarios.

Integración: En este caso de Kraken se hizo uso de su integración con la librería de Faker, descrita en la [documentación del proyecto](https://github.com/TheSoftwareDesignLab/Kraken/tree/gh-pages#use-fake-strings-in-tests). Los datos fueron reutilizados en los escenarios en los que fue necesario. Fue necesario añadir fakerjs como dependencia.

#
## Descripción de estrategias Cypress

### Pool de Datos A-Priori

Descripción: Esta estrategia implica la organización anticipada de un conjunto de datos, basada en el conocimiento previo de la aplicación, específicamente en este caso, Ghost.

Integración: Se emplean archivos JSON generados en Cucumber, los cuales se dividen según el tipo de prueba. Estos archivos JSON sirven como el conjunto de datos predefinidos durante las pruebas.

### Pool de Datos (Pseudo) Aleatorio Dinámico

Descripción: Esta estrategia implica la anticipada organización de un conjunto de datos específicamente para un escenario, basándose en el conocimiento previo de la aplicación, en este caso, Ghost.

Integración: En Cucumber, se crea una API que expone un JSON. Mediante Cypress, realizamos una solicitud (request) para obtener este conjunto de datos dinámicos y utilizarlos dentro de nuestras pruebas.


### Escenario con datos aleatorios (Random)

Descripción: Esta estrategia genera secuencias de prueba con datos aleatorios para simular diversas entradas y el comportamiento impredecible de los usuarios.

Integración: Se emplea la librería FAKER para proporcionar datos aleatorios, estos datos aleatorios se utilizan en pruebas de frontera y otros tipos de pruebas.
