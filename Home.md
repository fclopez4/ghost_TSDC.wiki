# Documentación Ghost CMS TSDC

## Estrategia de generación de pruebas

### Escenarios de pruebas
| ID   | Funcionalidad | Autor                                               | Tipo escenario | Escenario de prueba                             | Estrategia usada             |
|------|---------------|-----------------------------------------------------|----------------|-------------------------------------------------|------------------------------|
| EP001| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Galeria imágenes                               | a-priori                     |
| EP002| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Galeria imágenes sin formato imágenes          | a-priori                     |
| EP003| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Feature Image formato invalido                  | a-priori                     |
| EP004| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Feature Image formato valido                    | a-priori                     |
| EP005| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción con maximos caracteres | a-priori            |
| EP006| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres alfanumericos | a-priori       |
| EP007| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres especiales | a-priori           |
| EP008| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Crear meta card valido a Meta Card (pseudo) aleatorio dinámico | a-priori       |
| EP009| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Crear Card CALLOUT a post (pseudo) aleatorio dinámico | a-priori               |
| EP010| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción con maximos caracteres (pseudo) aleatorio dinámico | a-priori       |
| EP011| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres alfanumericos (pseudo) aleatorio dinámico | a-priori  |
| EP012| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres especiales (pseudo) aleatorio dinámico | a-priori      |
| EP013| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Validacion fecha y horas invalidas               | Aleatorio                    |
| EP014| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Validacion fecha y horas caracteres especiales  | Aleatorio                    |
| EP015| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción con maximos caracteres | Aleatorio           |
| EP016| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres alfanumericos | Aleatorio      |
| EP017| F001          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres especiales | Aleatorio          |
| EP018| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Validacion fecha y horas invalidas               | Aleatorio                    |
| EP019| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Validacion fecha y horas caracteres especiales  | Aleatorio                    |
| EP020| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción con maximos caracteres | Aleatorio           |
| EP021| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres alfanumericos | Aleatorio      |
| EP022| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Creacion de post Nombre y descripción caracteres especiales | Aleatorio          |
| EP023| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificación de perfil de usuario con datos validos | a-priori            |
| EP024| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificación de perfil de usuario con datos maximos permitidos | a-priori      |
| EP025| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificación de perfil de usuario con limite de datos permitidos | a-priori  |
| EP026| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificacion de perfil de ususario con todos los caracteres especiales | a-priori  |
| EP027| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificación de perfil de usuario con datos validos | (pseudo) aleatorio dinámico |
| EP028| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificación de perfil de usuario con datos maximos permitidos | (pseudo) aleatorio dinámico |
| EP029| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificación de perfil de usuario con limite de datos permitidos | (pseudo) aleatorio dinámico |
| EP030| F006          | [@AndresClavijoRo](https://github.com/AndresClavijoRo) | Positivo       | Modificacion de perfil de ususario con todos los caracteres especiales | (pseudo) aleatorio dinámico |
|EP031|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Crear miembro con _nombre mayor a 191 caracteres | aleatorio |
|EP032|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Crear miembro sin email| aleatorio  |
|EP033|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Crear miembro con email incorrecto| aleatorio  |
|EP034|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Crear miembro con email existente| aleatorio  |
|EP035|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Crear miembro con _Nota_  mayor a  500 caracteres| aleatorio  |
|EP036|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Editar miembro con _Nombre_ mayor a 191 caracteres | aleatorio  |
|EP037|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Editar miembro sin _email_| aleatorio  |
|EP038|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Editar  miembro con _email_ incorrecto| aleatorio  |
|EP039|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Editar miembro con _email_ existente| aleatorio  |
|EP040|	F004|	w.alarconc@uniandes.edu.co|	Negativo|	Editar miembro con _Nota_ mayor a  500 caracteres| aleatorio |
|EP041|	F005|	w.alarconc@uniandes.edu.co|	Positivo|	Crear newsletter|a-priori|
|EP042|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter sin _nombre_|a-priori|
|EP043|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _nombre_ mayor a 191 caracteres|a-priori|
|EP044|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _nombre_ existente|a-priori|
|EP045|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _descripción_ mayor a 2001 caracteres|a-priori|
|EP046|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _nombre_ y _descripcion_ mayor a 191 y 2001 caracteres respectivamente|a-priori|
|EP047|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter sin _nombre_|a-priori|
|EP048|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _nombre_ existente|a-priori|
|EP049|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _nombre_ mayor a 191|a-priori|
|EP050|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _descripción_ mayor a 2001|a-priori|
|EP051|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _email_ incorrecto|a-priori|
|EP052|	F005|	w.alarconc@uniandes.edu.co|	Positivo|	Crear newsletter|(pseudo) aleatorio dinámico|
|EP053|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter sin _nombre_|(pseudo) aleatorio dinámico|
|EP054|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _nombre_ mayor a 191 caracteres|(pseudo) aleatorio dinámico|
|EP055|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _nombre_ existente|(pseudo) aleatorio dinámico|
|EP056|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _descripción_ mayor a 2001 caracteres|(pseudo) aleatorio dinámico|
|EP057|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Crear newsletter con _nombre_ y _descripcion_ mayor a 191 y 2001 caracteres respectivamente|(pseudo) aleatorio dinámico|
|EP058|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter sin _nombre_|(pseudo) aleatorio dinámico|
|EP059|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _nombre_ existente|(pseudo) aleatorio dinámico|
|EP060|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _nombre_ mayor a 191|(pseudo) aleatorio dinámico|
|EP061|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _descripción_ mayor a 2001|(pseudo) aleatorio dinámico|
|EP062|	F005|	w.alarconc@uniandes.edu.co|	Negativo|	Editar newsletter con _email_ incorrecto|(pseudo) aleatorio dinámico|



## Funcionalidades bajo pruebas

|ID | Funcionalidad |
|----------|------------|
| F000| Login Ghost CMS|
| F001| Administración de Posts|
| F002| Administración de Paginas|
| F003| Administración de Tags|
| F004| Administración de usuarios|
| F005| Configuración de boletín electrónico |
| F006| Configuración perfil de usuario administrador |


# Análisis Pruebas VRT (Pruebas de Regresión Visual)

## Video Proceso VRT
[Video Proceso VRT](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EWN-9f2L0LNLstnHLpqvJDIBcV3VPd6fz5doRkZs-WhV4w?e=LfM9nF)

## Escenarios de prueba

|Funcionalidad|Escenario|Escenario de prueba|Autor|
|----------|------------|------------|------------|
| F001| EP002| Crear post  |[@AndresClavijoRo](https://github.com/AndresClavijoRo)|
| F001| EP003| Editar post |[@AndresClavijoRo](https://github.com/AndresClavijoRo)|
| F002| EP006| Crear Pagina|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|
| F002| EP007| Editar Pagina|[@fclopez4](https://github.com/fclopez4)|
| F003| EP010| Crear Tags   |[@fclopez4](https://github.com/fclopez4)|
| F003| EP011| Editar Tags  |[@fclopez4](https://github.com/fclopez4)|
| F005| EP017| Crear boletín electrónico   |[@walarconc](https://github.com/walarconc)|
| F005| EP018| Editar boletín electrónico  |[@walarconc](https://github.com/walarconc)|
| F005| EP019| Archivar boletín electrónico|[@walarconc](https://github.com/walarconc)|


## ResembleJS

### Ventajas
- Fácil de usar
- Permite realizar capturas a sitios web
- Se puede integrar con relativa facilidad a cualquier API de automatización
- Cuenta con variadas opciones de configuración tales como transparencia, excluir regiones de una imagen, umbral de comparación entre otros.

### Desventajas
- No genera reporte con las imágenes comparadas, solo generala imagen con las diferencias detectadas
- Por defecto solo compara imágenes de hasta 1200 pixeles de ancho o de alto


## BackstopJS

### Ventajas
- Genera reporte HTML con las imágenes comparadas y las diferencias encontradas
- Permite realizar capturas a sitios web
- Integración con playwright y puppeteer
- Se pueden definir sets de escenarios de prueba en un archivo json
- Se puede integrar a pipelines de CI
- Se puede configurar el umbral de comparación en un porcentaje de 0% a 100%

### Desventajas
- Falta de ejemplos actualizados en la documentación
- Ausencia de integración con Cypress
- Requiere el uso de rutas absolutas para definir las imágenes de referencia y de prueba

# Análisis Pruebas E2E (Extremo a Extremo)

## Escenarios de prueba

|ID|Funcionalidad|Autor|Tipo escenario|Escenario de prueba|Evidencia Cypress|Evidencia Kraken|
|----------|------------|------------|------------|------------|------------|------------|
| EP001| F000|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|Positivo|IniciarSesion| [EP001](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EVtwGA4ApvlPtATCyaYY8wkBtgSzNCJHeEfw7oBxqqt03A?e=rvJy7e)|[EP001](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EaGzThXg6aFLrIYA-duDBJABPyvLpSOkBAluJUQBQxt9zA?e=IBrauQ)|
| EP002| F001|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|Positivo|Crear post|[EP002](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/ESrBVkU9i49NnIAUmzhv50gBmNfnqJvBquuDKY1oe1JaXA?e=l1kwFP)|[EP002](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EbD4TFzvE1BFjVDIabIZbCwBthSa97pr277PR-ZAbElxYg?e=urW8Ih)|
| EP003| F001|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|Positivo|Editar post|[EP003](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EYwhza46-15AvlXzMo27JgwBNFdndTREU8ee7BgaMaLuoA?e=n4PD7e)|[EP003](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EZRlC0vp-nFGjWa1he4Ro1MBERS92tDSeIs-clIcw21YKQ?e=gp5Usu)|
| EP004| F001|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|Positivo|Borrar post| [EP004](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EQvGDOhmYidGtxVe4LOqctABDZTNifqZ8dMjM_Juv9-Kdg?e=L35MzT)|[EP004](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EesGcUozhCdCoF58q8YVPcoBx28DaNWm5OdBR8r0gd2bdg?e=lfXAC4)|
| EP005| F001|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|Positivo|Listar post|[EP005](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EQ6SN5m-oW9Ho2QBPTgIJugB0MsZp-iD4CuqUfTXKinnEg?e=UtAr6g)|[EP005](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EateRQ51vjBNt2w0vo825acBewCcKWJON7jACXAJaPVVaA?e=tFSCru)|
| EP006| F002|[@AndresClavijoRo](https://github.com/AndresClavijoRo)|Positivo|Crear Pagina| [EP006](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EZjY5CkDAtFNu6ZJqb6YVacB_kEbj0DeH6woVdaZMaFFdQ?e=2wdPIX) |[EP006](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EY55_9klIq1Aox4jzGaHF5cBBr9A-6M2uvE5KAn4IsWAZA?e=tAsweK)|
| EP007| F002|[@fclopez4](https://github.com/fclopez4)|Positivo|Editar Pagina|[EP007.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/Efll8llpkR9At2962gUJLVYBOrMyPbLRlBI3poNjKyXrFw?e=NaNyn6)|[EP007](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/Eey1oRhP_Y9Fnlezn5kN0XAB9B0ad0yv_erEgZjcrNbH7Q?e=kon1V2)|
| EP008| F002|[@fclopez4](https://github.com/fclopez4)|Positivo|Borrar Pagina|[EP008.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EcpuyDXGB3dGlh56ZOIt5rYB2saA3o5q4-UxNSm9AvZJmg?e=45r72Q)|[EP008](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/EY3kCCoicxtIiQ0pLsur_n8BFHwxQICrxj1UOEVHNcZEgg?e=rIc3Uu)|
| EP009| F002|[@fclopez4](https://github.com/fclopez4)|Positivo|Listar Pagina|[EP009.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EZlSaF3TaWJMlu2zQqDtRg0BBMFoCxM9L6F_-YVqQ0sn1g?e=igeif7)|[EP009](https://uniandes.sharepoint.com/:u:/s/Pruebasautomatizadasdesoftware/ERuobzt0BiJPsOzPjUT_zAoBH0-Rt87BjEsp2jzw1yPVfQ?e=7sRgaj)|
| EP010| F003|[@fclopez4](https://github.com/fclopez4)|Positivo|Crear Tags|[EP010.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EYJity59qEZFnGechayBUM4BpFqxssR2ZtM6Pte8ZuzKLA?e=1WmmWv)||
| EP011| F003|[@fclopez4](https://github.com/fclopez4)|Positivo|Editar Tags|[EP011.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EQoHvK5dAslOqJ-NQ774sioBdz_fQ_G7-H2qdxPcACRHuA?e=7UaAZO)||
| EP012| F003|[@fclopez4](https://github.com/fclopez4)|Positivo|Borrar Tags|[EP012.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EZAoxf_zqFtPt5oW8hlJPRoBSRG2vTb5rE1J18bVGCG2WA?e=RWbrXc)||
| EP013| F003|[@fclopez4](https://github.com/fclopez4)|Positivo|Listar Tags|[EP013.mp4](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EXFpgeSKmppJvj-Pk-HBG8YBcI8p-uis0bBYkwuqHUdeHA?e=4xVVXt)||
| EP014| F004|[@walarconc](https://github.com/walarconc)|Positivo|Crear usuario|[EP014](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EZ5sJpSnJRZHm4tGVm8oDwABw-yipGxE75K1EcugsYp5Pg?e=lQ7Xcl)||
| EP015| F004|[@walarconc](https://github.com/walarconc)|Positivo|Editar usuario|[EP015](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EWDEO8NqalJIm18N8qwfW-sBYaj7nCp4r5ywRlXkK755lA?e=Q1qsxK)||
| EP016| F004|[@walarconc](https://github.com/walarconc)|Positivo|Borrar usuario|[EP016](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EfSKf1sVY8ZEtO_fhtx9YlMBQwZRxbcwC1oYeAdu3bpcJg?e=f6lJfx)||
| EP017| F005|[@walarconc](https://github.com/walarconc)|Positivo|Crear boletín electrónico|[EP017](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/Eeb42d6LhMtDreT9lTeOso8BffSsrZbLlpvwayPo0QI-vQ?e=RvEfE2)||
| EP018| F005|[@walarconc](https://github.com/walarconc)|Positivo|Editar boletín electrónico|[EP018](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/ET7gNHivoJlNiOqo0h79pbcBc29dqojlyFlpEC84UrzOAw?e=A6LfNO)||
| EP019| F005|[@walarconc](https://github.com/walarconc)|Positivo|Archivar boletín electrónico|[EP019](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/Efb4uNX8o0BJpzs916XbNPgBE8XWH5D3c9eHVN2YQdCS-w?e=w6ySap)||
| EP020| F005|[@walarconc](https://github.com/walarconc)|Positivo|Listar boletín electrónico|[EP020](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadasdesoftware/EZNpD4JENZFBqd8w_LuMA6EBLNbm7tI5aCrlto9H0HXSqQ?e=QFfvZl)||


## API Cypress

### Ventajas
- El proceso de ejecución es secuencial y replicable
- Documentación amplia y actualizada
- Posibilidad de generar videos por suite de prueba ejecutada
- Son mas rapidas que un humano
- Su configuración y puesta en funcionamiento es super facil

### Desventajas
- Dificultad para la depuración
- No cuenta con funcionalidad Record and replay estable


## Kraken

### Ventajas
- Generación de reporte
- Son mas rapidas que un humano
- Ejecución paralela y replicable
- Usa sintaxis Gherkin, por lo que de primer vistazo se puede entender las acciones que realiza 

### Desventajas
- Su configuración y puesta en funcionamiento es super dificil
- Curva de aprendizaje alta
- No cuenta con documentación amplia ni actualizada
- Dependencias desactualizadas
- Dificultad para realizar ejecución secuencial (Problemas de permisos)
- Es un envoltorio de cucumber, por lo que es mas practico usar cucumber directamente


