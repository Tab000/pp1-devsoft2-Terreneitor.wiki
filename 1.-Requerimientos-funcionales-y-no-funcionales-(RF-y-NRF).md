**1. Requerimientos funcionales y no funcionales (RF y NRF)**

**Requerimientos Funcionales (RF)**

El sistema debe permitir a los clientes acceder a la plataforma a través de una aplicación web y una aplicación móvil.




Los usuarios deben poder crear y gestionar todas las ubicaciones que necesitan ser monitoreadas, como casas u oficinas.


El sistema debe permitir a los usuarios definir reglas para el monitoreo de sus ubicaciones.


El sistema debe permitir que se disparen diferentes acciones cuando una regla se cumple, como enviar mensajes a teléfonos móviles, notificar a propietarios y familiares, o enviar una alarma a servicios de emergencia (policía, bomberos, etc.).

Debe existir una función de botón de pánico, que puede ser físico o estar en la aplicación móvil.




El sistema debe recibir todas las señales de monitoreo de los clientes en una central.


El sistema debe permitir la generación de reportes de monitoreo para los usuarios, dentro de rangos de fechas definidos.


El sistema debe enviar una alarma a un operador de la central si una ubicación pierde contacto con la central, y visualizarla en un mapa.


Un operador de la central debe poder seleccionar sectores de una ciudad para visualizar el estado de las localizaciones de los clientes en un mapa.

El sistema debe registrar todas las actividades de los operadores de la central para propósitos de auditoría.


El sistema debe poder procesar y analizar eventos usando modelos analíticos para la predicción de posibles eventos adversos.


**Requerimientos No Funcionales (RNF)**

Disponibilidad:

La central de ABC debe estar operativa y con una alta disponibilidad del 99,95%.


El sistema de la central debe funcionar 24 horas al día, 7 días a la semana, 365 días al año (

7×24×365).




El botón de pánico debe funcionar con la mayor disponibilidad posible.

Los modelos analíticos deben estar altamente disponibles.

Rendimiento:

Una vez que una señal es recibida en la central, debe ser procesada en menos de 2 segundos.



Una vez que una regla es definida, debe estar operativa en menos de 5 segundos.


El sistema debe ser capaz de procesar 10.000 señales por minuto normalmente, con picos de hasta 50.000 señales por minuto.


El ingreso de un usuario al sistema debe tomar un máximo de 3 segundos.

La consulta de ubicaciones monitoreadas, eventos y reglas de monitoreo debe tomar un máximo de 2 segundos en ser presentada al usuario.

La generación de un reporte de monitoreo debe tomar un máximo de 3 segundos.


La visualización en un mapa de la pérdida de comunicación de una ubicación debe tomar menos de 1 segundo.


La visualización de las localizaciones de clientes por sector en un mapa debe tomar 2 segundos.


El procesamiento y análisis de eventos usando modelos analíticos debe tomar menos de 4 segundos.

Escalabilidad:

El sistema debe soportar un crecimiento de 2.500 a 30.000 clientes en 12 meses.



El sistema debe soportar un crecimiento de 20 a 100 operadores simultáneos en la central.





Seguridad:

Se debe garantizar que un usuario no sea suplantado.



Todos los datos de los usuarios (reglas, alarmas, dispositivos) deben ser privados y confidenciales.


El sistema debe garantizar que no se procesen señales falsas en la central para evitar alarmas ficticias.




Se debe garantizar la seguridad asociada a la ejecución de los modelos analíticos, los cuales solo deben ser utilizados por operadores autorizados.


Los clientes deben estar seguros de que siempre interactúan con la central de ABC sin suplantaciones.

Mantenibilidad:

Realizar cambios o modificaciones en la aplicación debido a cambios de tecnología, corrección de errores o mejora de algoritmos, debe tomar menos de 20 horas/hombre.


Agregar un nuevo país con su respectiva moneda y normas legales no debe tomar más de 40 horas/hombre.





