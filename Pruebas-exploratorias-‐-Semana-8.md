# Pruebas Exploratorias

|Aplicación Bajo Pruebas - ABP | Ghost Aplication |
|------------------------------| -----------------|
|Versión | Versión 0.1 |
|Ambiente de pruebas| **ViewPort:** [1366px × 661px] [375px × 667px]
| | **CMS:** Ghost versión 5.73.2 |
| | **Application language:** Node.js |
| | **OS:** Windows 11 |
| | **Browser:** Google Chrome versión 119.0.6045.160 |

## Funcionalidades Identificadas
|Identificador Funcionalidad|Fecha (dd/mm/aaaa)|Autor/Tester|Funcionalidad|Descripción Funcionalidad|
|--|--|--|--|--|
|F-1|30/11/2023|CorredorJeniffer|Creación y publicación de un Post (Posts/New post)|Creación de un Post desde la opción de menu Posts y el botón "New post". Para el proceso de creación del Post se ingresa la información básica (Add feature image, Post title y cuerpo o contenido del Post). Se crea un Post sin información y se parametriza el post a través del menú de configuraciones.|
|F-2|30/11/2023|CorredorJeniffer|Creación y publicación de una Page (Pages/New page)|Creación de una Page desde la opción de menu Pages y el botón "New page". Para el proceso de creación de la Page se ingresa la información básica (Add feature image, Post title y cuerpo o contenido de la Page). Se crea una Page sin información y se parametriza esta a través del menú de configuraciones.|
|F-3|30/11/2023|CorredorJeniffer|Autenticación Member|Inicio de sesión por parte de los usuarios de la aplicación, para lograr ingresar al sistema se puede realizar utilizando la opcion de "Sign in" en el home de la aplicación o desde el administrador es posible generar el enlace para ingresar diligenciando solo el dato de Email. Para esto, se debe ingresar al administrador del sistema y desde la opción "Members" generar el enlace, hacer clic en el botón New, diligenciar los campos del formulario, guardar la información, clic en el icono de configuraciones, seleccionar la opción de menú "Impersonate" y desde allí obtener el enlace para ingresar.|
|F-4|30/11/2023|CorredorJeniffer|Generar nuevo Member|Creación de un miembro para el sistema, estos son los usuarios o clientes de la aplicación que se esta desarrollando con Ghost, para lograr crear un miembro, se debe llenar un formulario o en el home de la aplicación o desde el administrador del sistema, opción "Members" , clic en el botón "New" y diligenciar el formulario.|

## Escenarios de pruebas ejecutados
|Identificador de la prueba|Fecha|Autor/Tester|Funcionalidad|Requerimiento|Tipo Escenario|Nombre del escenario| Errores encontrados (Id de las incidencias) | ViewPort |
|--|--|--|--|--|--|--|--|--|
|PE-1|30/11/2023|CorredorJeniffer|Creación y publicación de un Post|Funcional|Positivo|Creación de un Post con los datos básicos (Add feature image, Post title y cuerpo o contenido del Post) solicitados.|No aplica|375px × 667px|
|PE-2|30/11/2023|CorredorJeniffer|Creación y publicación de un Post|Funcional|Negativo|Creación de un Post sin información. Se crea el Post con titulo (Untitled)|Incidencia #47|375px × 667px|
|PE-3|30/11/2023|CorredorJeniffer|Creación y publicación de un Post|Funcional|Negativo|Crear un post y en su configuracion crear y eliminar Tags. Permite la creación del tag desde el menu de configuración, pero no permite eliminarlo.|Incidencia #48|375px × 667px|
|PE-4|30/11/2023|CorredorJeniffer|Creación y publicación de un Post|Funcional|Negativo|Crear un post y desde la configuracion de este eliminar el Autor. No permite la eliminación del Autor|Incidencia #49|375px × 667px|
|PE-5|30/11/2023|CorredorJeniffer|Creación y publicación de una Page|Funcional|Positivo|Creación de una Page con los datos básicos (Add feature image, Page title y cuerpo o contenido del Post) solicitados.|No aplica|375px × 667px|
|PE-6|30/11/2023|CorredorJeniffer|Creación y publicación de una Page|Funcional|Negativo|Creación de una Page sin información. Se crea la Page con titulo (Untitled)|Incidencia #50|375px × 667px|
|PE-7|30/11/2023|CorredorJeniffer|Creación y publicación de una Page|Funcional|Negativo|Crear una page y en su configuración crear y eliminar Tags. Permite la creación del tag desde el menu de configuración, pero no permite eliminarlo.|Incidencia #51|375px × 667px|
|PE-8|30/11/2023|CorredorJeniffer|Creación y publicación de una Page|Funcional|Negativo|Crear una page y desde la configuración de esta eliminar el Autor. No permite la eliminación del Autor|Incidencia #52|375px × 667px|
|PE-9|30/11/2023|CorredorJeniffer|Autenticación Member|Funcional|Negativo|Ingresar al sistema utilizando el home de la aplicación|Incidencia #53|375px × 667px|
|PE-10|30/11/2023|CorredorJeniffer|Autenticación Member|Funcional|Positivo|Ingresar al sistema utilizando el enlace proporcionado por el administrador|No aplica|375px × 667px|
|PE-11|30/11/2023|CorredorJeniffer|Generar nuevo Member|Funcional|Positivo|Crear un nuevo miembro|No aplica|375px × 667px|
|PE-12|30/11/2023|CorredorJeniffer|Generar nuevo Member|Funcional|Negativo|Filtrar miembro desde el botón Filter. No se visualiza correctamente la modal de filtrado|Incidencia #54|375px × 667px|
|PE-13|30/11/2023|CorredorJeniffer|Generar nuevo Member|Funcional|Negativo|Ingresar a la configuracion de Members. No se visualiza el icono de configuración|Incidencia #55|375px × 667px|