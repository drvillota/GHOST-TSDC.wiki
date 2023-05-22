
### Descripción de las estrategias usadas

 - *Generación de datos de prueba apriori (Apriori Test Data Generation)*
        Esta estrategia de generación de datos se basa en un análisis previo de los requisitos y las especificaciones del sistema. Se utilizan conocimientos previos para definir conjuntos específicos de datos de prueba que se consideran relevantes y representativos de los casos de uso esperados.
        Para esta generacion usamos APIs de Mockaroo diseñados especificamente usando el modelo de dominio de la aplicacion. Seleccionamos con anterioridad uno de los datos del **data pool**.
 - *Generación de datos de prueba pseudoaleatorios (Pseudo-Random Test Data Generation)*
        Esta estrategia se basa en algoritmos que generan datos de prueba de manera pseudoaleatoria. Aunque los datos no son realmente aleatorios, siguen un patrón predefinido y son deterministas en función de una semilla o valor de inicio.
        Para esta generacion usamos APIs de Mockaroo diseñados especificamente usando el modelo de dominio de la aplicacion. Seleccionamos aleatoriamente uno de los registros del **data pool**.
 - *Generación de datos de prueba aleatorios (Random Test Data Generation)*
        En esta estrategia, los datos de prueba se generan de manera completamente aleatoria, sin seguir ningún patrón predefinido. Se utilizan técnicas como la generación de números aleatorios para generar valores de prueba sin ninguna restricción específica. 