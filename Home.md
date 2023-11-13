Welcome to the TSDC wiki!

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

#### Contras
- Requiere una configuración previa de Node.js, JDK, SDK de Android y otras dependencias, lo que hace una configuración inicial compleja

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