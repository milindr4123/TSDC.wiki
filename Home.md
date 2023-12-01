Welcome to the TSDC wiki!

# Semana 8

## Estrategia de pruebas

## Pruebas exploratorias - Semana 8
[Pruebas exploratorias Ghost](https://github.com/milindr4123/TSDC/wiki/Pruebas-exploratorias-%E2%80%90-Semana-8)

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