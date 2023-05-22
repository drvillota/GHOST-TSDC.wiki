## Instrucciones de instalacion y ejecucion
En esta ocasion se ejecutara Ghost 3.41.1 instalado en el localhost para tener a facilidad de reiniciarlo en caso de que haya un bloqueo por defecto del numero de logins en una hora (100 veces en una hora). Verifique la ejecucion de Ghost antes de realizar las pruebas.

### 0. Preparacion del Ghost
 1. Instale Ghost como contenedor docker version 3.41.1 por ejemplo en el entorno linux: `sudo docker create --name mi-ghost -p 2368:2368 ghost:3.41.1`. (En algunas pruebas tendremos el servidor `test.denkitronik.com:2368` que tambien esta disponible.)
 2. Abra el navegador y confirme la creacion de un nuevo usuario con los siguientes datos **email**: `lasherone@hotmail.com` **password**: `Pruebas12345`
 3. En algunas pruebas como las de Staff se requiere que configure en Ghost un servidor fake smtp preferiblemente.
 
### 1. Instalacion de las herramientas de prueba y del proxy CORS
 1. Clone este repositorio con `git clone https://github.com/drvillota/GHOST-TSDC.git`.
 2. Ingrese a la carpeta clonada: `cd GHOST-TSDC`.
 3. Ingrese a la carpeta de cypress: `cd cypress`.
 4. Recuerde descargar las dependencias de cypress ejecutando: `npm install`.
 5. Ahora ingrese a la carpeta del proxy cors: `cd ../http-proxy-middleware`.
 6. Ahora instale las dependencias del proxy: `npm install`.

### 2. Ejecucion del proxy CORS para Mockaroo
 1. Verifique que continua en la carpeta de `http-proxy-middleware`, sino dirijase a ella.
 2. Ejecute el proxy con: `node .\index.js`.
 3. Mantenga esta terminal abierta mientras se realiza la prueba. No cierre esta ventana ni detenga la aplicacion o no podrá recibir los datos provenientes de la API de Mockaroo.

### 3. Ejecucion de las pruebas en Cypress
 1. Abra otra terminal y dirijase a la carpeta donde clonó el proyecto `cd GHOST-TSDC`.
 2. Estando dentro de la carpeta clonada dirijase a la carpeta de cypress: `cd cypress`.
 4. Ejecute Cypress: `npx cypress open`.
 5. En la ventana emergente con el icono **CY** (Cypress) seleccione `E2E Testing`.
 6. Ahora seleccione el navegador a usar en las pruebas, en nuestro caso `Chrome`.
 7. Presione el boton `Start E2E Testing in Chrome`.
 8. En el Navegador Chrome emergente de clic en el enlace `Specs` del menu lateral izquierdo.
 9. Dirijase a la carpeta `cypress/e2e` y luego a `generacion-datos`
 10. Seleccione alguna de las carpetas segun la estrategia de generacion de datos (por ejemplo `a-priori`) y busque alguno de los archivos `*.spec.cy.js` para iniciar las pruebas.
 11. Verifique en el panel lateral izquierdo la ejecucion de las pruebas. Espere a que terminen las pruebas. En caso de error por numero de logins en 1 hora debera reiniciar el servidor Ghost.
 12. Cierre la aplicacion Cypress con `file->exit` o en la terminal presionando `Control-C.`
 13. Por ultimo cierre la terminal donde esta ejecutandose `http-proxy-middleware`, o en su defecto presione `Control-C` para detener el proxy.

### Opcional: Revision de los screenshots de las pruebas
 1. Estando aun dentro de la carpeta de Cypress, ingrese a la carpeta screenshots: `cd cypress\screenshots`.
 2. Liste las carpetas con `ls` o con `dir`, alli observará las carpetas segun la estrategia de generacion de datos (apriori, aleatoria, pseudoaleatoria).
 3. Ahora ingrese a alguna de las carpetas, por ejemplo apriori: `cd apriori`.
 4. Ahora liste las subcarpetas ya que estan segun la hora y fecha en que se realizaron: `ls` `dir`.
 5. Ahora ingrese a la subcarpeta deseada con `cd subcarpeta` y liste los screenshots contenidos con `ls`o `dir` segun el sistema utilizado (Windows, Linux, MacOS).


# Listado de escenarios

A continuacion se relacionan los escenarios para los cuales se generaron datos por tres diferentes estrategias. La relacion de escenario->estrategia se encuentra en: [Integración de las estrategias en los escenarios de pruebas](Integracion-de-las-estrategias-en-los-escenarios-de-pruebas)

1. Ingresar Random email & password
2. Ingresar Valid email & Random password
3. Ingresar Random email & Naughty password
4. Ingresar Random email & Empty password
5. Ingresar Empty email & random password
6. Ingresar Valid email & invalid kanji password
7. Ingresar Naughty email & random password
8. Ingresar Empty email & Naughty password
9. Ingresar Valid email & Naughty password
10. Ingresar Naughty email & Valid password
11. Crear Post con titulo aleatorio
12. Crear Post con titulo naughty
13. Crear Post con titulo valido
14. Crear Post con titulo de mas de 255 caracteres
15. Crear Post con excerpt mayor a 300 caracteres
16. Crear Post con titulo URL
17. Crear Page con titulo aleatorio
18. Crear Page con titulo naughty
19. Crear Page con titulo valido
20. Crear Page con titulo de mas de 255 caracteres
21. Crear Page con excerpt mayor a 300 caracteres
22. Crear Page con titulo URL
23. Crear Tag name aleatorio
24. Crear Tag con name naughty
25. Crear Tag con name valido
26. Crear Tag con name URL
27. Crear Tag con name email
28. Crear Tag con name Date
29. Crear Tag con texto mayor a 191 caracteres
30. Crear Tag con name valido y Description mayor a 500 caracteres
31. Crear Tag con name valido y Description naughty
32. Crear Tag con Slug naughty 
33. Crear Tag con Slug texto con espacios
34. Crear Tag con Slug extenso
35. Crear Tag con Slug valido
36. Crear Staff user con email aleatorio valido
37. Crear Staff user con email naughty
38. Crear Staff user con email extenso
39. Crear Staff user con email duplicado
40. Crear Staff user con email URL