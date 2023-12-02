Welcome to the TSDC wiki!

# Semana 8

## Video de estrategia de pruebas
[Enlace](https://uniandes.sharepoint.com/:v:/s/Pruebasautomatizadas305/EQb4rQyzBqZGrwihb1fjpAwBkhfuqKk8oHNtYpzjgW08pA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1FbWFpbCIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=6rhjDl)

## Estrategia de pruebas
[Estrategia de pruebas](https://drive.google.com/file/d/1FYoaqwIirPKlvYSl5MdJp3st83HZV2fk/view?usp=drive_link)

## Pruebas exploratorias - Semana 8
[Funcionalidades Identificadas ](https://docs.google.com/spreadsheets/d/17Wd-1EsiNoQNu_JyLZrLmrfoVxX0TW9L/edit?usp=drive_link&ouid=107583450245142203755&rtpof=true&sd=true)  
[Inventario de pruebas](https://docs.google.com/spreadsheets/d/1N9bmTo-hmBWBHmu4pxQa92xLdRCxlgtO/edit?usp=drive_link&ouid=107583450245142203755&rtpof=true&sd=true)

### RIPuppet Ghost Admin
Durante las pruebas con rippers, se empleó y ajustó el repositorio [RIPuppetCoursera-Main](https://github.com/TheSoftwareDesignLab/RIPuppetCoursera) para facilitar el inicio de sesión en la plataforma Ghost en su versión 5.73.2. Adicionalmente, se implementó la funcionalidad de evaluar el comportamiento del sistema en distintos dispositivos mediante pruebas en diversos tamaños de pantalla. En la ruta [results/2023-12-02T03.18.22.497Z/chromium](https://github.com/milindr4123/TSDC/tree/main/RIPuppet/results/2023-12-02T03.18.22.497Z/chromium) se encuentran los resultados de estas pruebas utilizando la herramienta. Asimismo, en la carpeta de screenshots se pueden observar imágenes correspondientes a los diferentes tamaños de pantalla empleados para probar la aplicación.

### Internacionalización de la aplicación Ghost Admin
Se exploró la internacionalización en relación con el administrador del CMS Ghost. Al revisar la documentación de la herramienta, se observó que actualmente solo permite la traducción del tema a diferentes idiomas desde la perspectiva del usuario tipo miembro, limitando esta función solo a la aplicación y no al panel de administración. Sin embargo, se identificó un inconveniente importante: el tema de traducción se encuentra en una fase BETA, lo que significa que no abarca la traducción completa del sitio, sino únicamente algunas secciones.

![image](https://github.com/milindr4123/TSDC/assets/136016562/57aee30f-f236-4703-8c97-412cb6b06c99)
> Información del sitio oficial de Ghost

Además, se intentó llevar a cabo pruebas utilizando RiPuppet forzando la traducción de la aplicación en el navegador, prescindiendo de la funcionalidad headless. No obstante, al cambiar el idioma y navegar por el sitio, se evidenció un desajuste en el diseño y las pruebas resultaron fallidas.

![image](https://github.com/milindr4123/TSDC/assets/136016562/237e44d7-f2c6-474a-9ec6-f9a50a11b358)
> Ejemplo de sitio web del administrador de Ghost traducido por el navegador

A pesar de esta experiencia negativa, la investigación proporcionó información valiosa sobre el estado actual de la aplicación, señalando posibles áreas de mejora para futuras versiones del CMS Ghost.

## Listado de incidencias
[Incidencias en ABP Ghost](https://github.com/milindr4123/TSDC/wiki/Listado-Incidencias-ABP-Ghost)

## Enlace al video de explicación

# Semana 7
## Generación 120 escenarios
[120 escenarios](https://github.com/milindr4123/TSDC/wiki/Generaci%C3%B3n-120-escenarios)

# Semana 6

## Escenarios de pruebas actualizados
[Funcionalidades ABP ‐ GHOST](https://github.com/milindr4123/TSDC/wiki/Funcionalidades-para-pruebas-VRT)

## Reportes generados con ResembleJS y BackstopJS
**ResembleJS:** En este reporte se encuentran las pruebas realizadas con cypress, en este caso los 5 escenarios del CRUD de Pages 
- **/resemble/results/2023-11-19T23.25.58.260Z/report.html**

**BackstopJS:** En este reporte se encuentran las pruebas realizadas con kraken, en este caso 4 escenarios del CRUD de Tags y 1 escenario de Profile
- **/backstop/backstop_data/html_report/report_1.html**
- **/backstop/backstop_data/html_report/report_2.html**
- **/backstop/backstop_data/html_report/report_3.html**
- **/backstop/backstop_data/html_report/report_4.html**
- **/backstop/backstop_data/html_report/report_5.html**

## Enlace al video de explicación
[Enlace al video](https://youtu.be/rTh4BQayZsw)

## Herramientas de Pruebas de Regresión Visual - VRT

### Resemble JS 

#### Pros
- Útil para comparaciones visuales simples.
- Adecuada para proyectos que se centran en imágenes estáticas.
- Realiza comparaciones visuales precisas entre imágenes.
- Facilita la detección de cambios en la apariencia de una interfaz de usuario.
- Fácil de implementar.
- Permite ajustar la tolerancia para las diferencias visuales.
- Puede utilizarse en diversas plataformas y entornos de desarrollo.

#### Contras
- La precisión de las comparaciones visuales puede llegar depender de los entornos de ejecución.
- Carece de funcionalidades avanzadas
- Se centra solo en la comparación visual de imágenes estáticas
- Requiere de configuraciones y ajustes manuales para adaptarse a los requisitos específicos del proyecto web

### Backstop JS

#### Pros
- Identifica cambios que para un tester podrían ser difíciles de detectar.
- Facilita la identificación de cambios visuales inesperados.
- Permite ejecutar pruebas de regresión visual de manera eficiente y consistente ya que se puede integrar a flujos de pruebas automatizadas.
- Ofrece una interfaz gráfica para visualizar y comparar los resultados.
- Genera reporte de errores detectados sobre la interfaz de usuario.
- Permite asegurar que los cambios en el código no afecten negativamente la apariencia de la aplicación.
- Es una de las herramientas más completas para pruebas de regresión visual.

#### Contras
- La configuración inicial puede ser compleja.
- Al utilizar tecnologías como Puppeteer o PhantomJS para realizar capturas de pantalla y comparaciones visuales, Backstop JS tiene dependencia de estas herramientas.
- Puede llegar a requerir recursos significativos de hardware al ejecutar grandes conjuntos de pruebas en paralelo.
- Los cambios en las versiones de Puppeteer, PhantomJS u otras dependencias pueden afectar la funcionalidad de BackstopJS.
- Requiere de una alta curva de aprendizaje.

# Semana 5

## Escenarios de pruebas realizados
[Funcionalidades ABP ‐ GHOST](https://github.com/milindr4123/TSDC/wiki/Funcionalidades-ABP-%E2%80%90-GHOST)

## Pros y contras de las herramientas utilizadas

### Kraken

#### Pros
- Las pruebas con Kraken simulan el flujo completo del usuario a través de una aplicación web, permitiendo identificar problemas en el sistema que podrían pasar desapercibidos en pruebas unitarias o de integración.
- Permite verificar que la interfaz de usuario se muestra correctamente y que los elementos se comportan según lo esperado.
- Las pruebas E2E con Kraken permiten detectar problemas de manera temprana.
- Las pruebas automatizadas son reproducibles, lo que permite que se puedan ejecutar en diferentes entornos.
- Una vez hayan sido configuradas correctamente, las pruebas E2E pueden ejecutarse automáticamente, ahorrando tiempo y esfuerzo.
- Puede correr varias pruebas simulando varios usuarios paralelamente
- Los usuarios paralelos se pueden comunicar

#### Contras
- Requiere una configuración previa de Node.js, JDK, SDK de Android y otras dependencias, lo que hace una configuración inicial muy compleja
- No es posible ejecutar varias features a la vez
- Existe muy poca documentación, se debe complementar con documentación de cucumber para entender mejor.
- No permite la validación de contenido de los elementos, por lo que no se puede realizar una comparación de componentes en algunas pruebas.
- Existen dos versiones, y la documentación dada está con la configuración vieja que está en Ruby

### Cypress

#### Pros
- La herramienta es fácil de instalar
- Las pruebas se ejecutan muy rápido
- Es muy fácil de usar, acomodar los archivos y utilizar la interfaz gráfica es super intuitivo
- Se puede ver en tiempo real como van corriendo las pruebas
- La documentación es muy buena, es fácil encontrar ayuda haciendo búsquedas simples

#### Contras
- Tiene muchas limitaciones al realizar pruebas, aún podrían implementar mas funcionalidades que ayuden un poco más al desarrollador
- Si no eres muy bueno en JS puede que tengas dificultades al principio para realizar las pruebas
- Se encuentra limitado para aplicaciones web, lo cual para este proyecto no afecta en nada pero si podría ser una buena opción implementar estas pruebas en movil