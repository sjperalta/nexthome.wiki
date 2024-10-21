# NexHome
Es una innovadora plataforma diseñada para simplificar y optimizar la gestión de solicitudes de financiamiento para terrenos. Con una interfaz intuitiva y herramientas avanzadas, NexHome facilita a los usuarios el proceso de aplicar, seguir y gestionar sus solicitudes de financiamiento, asegurando una experiencia eficiente y transparente.

# Requisitos Funcionales
## Etapa 1:
### 1. Registro de Usuarios

Descripción: El sistema debe permitir el registro de nuevos usuarios.

* RF1.1: El sistema debe permitir que un usuario con el rol de vendedor o administrador, poder registre usuarios proporcionando nombre completo, correo electrónico.
* RF1.2: El sistema debe validar que el correo electrónico no esté ya en uso.
* RF1.3: El sistema debe enviar un correo de confirmación al correo del usuario despues de ser registrado por el sistema.
* RF1.4: El sistema debe permitir a los usuarios recuperar su contraseña mediante el correo electrónico.
* RF1.5: El sistema debe permitir a los administradores y vendedores buscar usuarios.

## Diagrama
![1  Cuentas de Usuario-2024-06-25-235311](https://github.com/sjperalta/nexthome/assets/122115892/f26d777a-41c7-4f7e-adbe-13b2274fdb1e)

https://www.mermaidchart.com/app/projects/87f376fc-8467-4f1a-acc1-2d3b8bbee486/diagrams/4fe65bdf-d7d5-4a49-804a-947c2f1af59c/version/v0.1/edit

### 2. Gestion de proyectos y Administración de solicitudes de Reserva
Descripción: El sistema debe gestionar la información de los proyectos disponibles, y tambien gestionar las solicitudes de reserva de terrenos de los usuarios.

* RF2.1: El sistema debe permitir a los administradores agregar nuevos proyectos, un proyecto requiere los siguientes campos: Nombre, Descripcion, Direccion, Cantidad de lotes, precio por vara cuadrada, porcentaje de interes, guid que es un guid autogenerado.
* RF2.2: El sistema debe permitir a los administradores editar, eliminar los proyectos existentes.
* RF2.3: El sistema debe permitir a los usuarios buscar proyectos por nombre, descripcion, direccion.
* RF2.4: El sitema creara una lista de lote basado en la cantidad de lotes que especifique el usuario en la creacion del proyecto, cada lote tiene la siguiente informacion: referencia del proyecto, id, nombre, largo, ancho y precio, el precio es un campo calculado con la siguiente formula: largo * ancho * precio por vara cuadrada del proyecto.
* RF2.5: El usuario administrador podra editar/eliminar los lotes perteneciente al proyecto.
* RF2.6: El usuario administrador y vendedores tendran la opcion de reservar, la informacion que debera de porporcionar es el id del lote deseado, el plazo de pago, especificar el tipo de financiamiento, los tipos son directo, bancario, Contado, usuario solicitante, usuario creador de la solicitud.
* RF2.7: El sistema debe permitir a los usuarios cargar documentos necesarios (como identificación, RTN) para la solicitud de la reserva.
* RF2.8: El sistema debe mostrar el estado de la solicitud de reserva (pendiente, aprobado, rechazado).
* RF2.9: El sistema debe permitir a los administradores listar, revisar y aprobar o rechazar solicitudes de reserva.
* RF2.10: Los administradores tienen la opcion de devolucion, esta opcion cancela la solitud de reserva.
* RF2.11: El sistema generar un documento de contrato, y recesion por cada solicitud de reserva creada.
* RF2.12: Los lotes son visibles para los administradores y vendedores.
* RF2.13: Los documentos de contrato y recesion, son plantillas en formato Markdown generadas con la informacion general del usuario, lote que esta reservando, y precio a pagar. 
* RF2.14: El sistema envia un correo electronico con el documento de contrato al usuario solocitante cuando se aprueba una solicitud de reserva.

### Diagrama
![3  Gestion de proyectos-2024-06-25-235418](https://github.com/sjperalta/nexthome/assets/122115892/ded16260-2d9d-40db-8548-1df9e36d6775)

https://www.mermaidchart.com/app/projects/87f376fc-8467-4f1a-acc1-2d3b8bbee486/diagrams/f5b8cd3e-146c-4a1b-8f2f-72a79315274f/version/v0.1/edit

![2  Solicitud de Reserva-2024-06-25-235357](https://github.com/sjperalta/nexthome/assets/122115892/c0d1c3d5-37cc-442b-8a74-0ce7f60a80ab)

https://www.mermaidchart.com/app/projects/87f376fc-8467-4f1a-acc1-2d3b8bbee486/diagrams/995920ea-1acd-4bad-940c-b08d5c333b25/version/v0.1/edit

### 3. Gestión de Pagos de Financiamientos
Descripción: El sistema debe gestionar los pagos realizados por los usuarios.
* RF3.1: La reserva tendra campos adiciones, saldo pendiente, monto de la prima, y el monto de la reserva.
* RF3.2: Cuando la reserva sea aprobados y el `financing_type` de la reserva es `direct` el sistema creara una lista de pagos. 
por ejemplo si el payment_term es 12, en total tendremos 14 pagos, uno de los pagos tiene el monto de la reserva, otro es el monto de la prima, y los 12 restantes entonces aplicaria la siguiente formula: (precio lote - reserva - prima) / payment_term.
* RF3.3: Cuando la reserva sea aprobados y el `financing_type` de la reserva es `bank` el sistema creara un solo pago. 
* RF3.4: Cuando la reserva sea aprobados y el `financing_type` de la reserva es `cash` el sistema creara un solo pago. 
* RF3.5: El saldo pendiente de la reserva se actualiza cada vez que un administrador aprueba un pago, formula: saldo pendiente -= cantidad de pago.
* RF3.6: La definicion de un pago debera tener los siguientes campos: fecha vencimiento, monto, id reserva, fecha pago, documento de comprobante, estado (aprobado, pendiente, correccion). 
* RF3.7: El sistema notificar que un pago esta en mora depues que dicho pago expire.
* RF3.8: El sistema debe permitir a los usuarios subir comprobantes de pagos a cada una de sus cuotas.
* RF3.9: El sistema debe avisar al administrador sobre cada archivo de pago subido por los usuarios, para que que el administrador pueda aprobar dicho pago y asi el sistema pueda actualizar el saldo pendiente del financiamiento del terreno.
* RF3.10: La sistema actualiza la Reserva, actualiza el saldo pendiente por cada vez que el administrador aprueba un pago.
* RF3.11: El sistema debe enviar notificaciones al correo a los usuarios cuando el administrador apruebe un pago, tambien cuando se acerque la fecha de vencimiento de una cuota.
* RF3.12: El sistema debe permitir a los usuarios ver un dashboard con desgloce del préstamo por proyecto, incluyendo la reserva, prima, las cuotas, y una grafica de su progreso.
* RF3.13: El sistema debe calcular el score crediticio del cliente, el calculo en cada momento que el cliente hace una operacion.

### Diagrama
![3  Financiamientos-2024-06-25-235443](https://github.com/sjperalta/nexthome/assets/122115892/95017c69-075c-47d9-9d72-b0a3b193fa85)

https://www.mermaidchart.com/app/projects/87f376fc-8467-4f1a-acc1-2d3b8bbee486/diagrams/87d5128a-c420-44a7-a5aa-ac7d1925206c/version/v0.1/edit

### 4. Reportes y Estados de Cuenta
Descripción: El sistema debe generar reportes y estados de cuenta para los usuarios y administradores.
* RF5.1: El sistema debe permitir a los usuarios generar el estado de cuenta de un contrato. 
* RF5.2: El sistema debe permitir a los administradores generar reportes de los contratos activos, financiamientos pagados y financiamientos en mora.
* RF5.3: El sistema debe permitir a los usuarios ver un historial detallado de todos los pagos realizados.
* RF5.4: El sistema debe permitir a los administradores ver un balance por proyecto y un balance general.
* RF5.1: El sistema debe permitir a los usuarios descargar el estadod de cuenta en formato PDF.

### Diagrama
![5  Reporteria-2024-06-25-235500](https://github.com/sjperalta/nexthome/assets/122115892/9ebd25b9-17b0-4249-9a49-fe3f9b4cc9ca)

https://www.mermaidchart.com/app/projects/87f376fc-8467-4f1a-acc1-2d3b8bbee486/diagrams/5c4987a0-e27e-40c9-9c98-a5604138b3bd/version/v0.1/edit

### 6. Seguridad y Autenticación
Descripción: El sistema debe garantizar la seguridad de los datos y la autenticación de los usuarios.

* RF6.1: El sistema debe requerir autenticación para acceder a las funcionalidades.
* RF6.2: El sistema debe cifrar las contraseñas de los usuarios.
* RF6.3: El sistema debe implementar controles de acceso basados en roles (usuarios, administradores).

## Etapa 2:
### 9. Gestion de Planos
Descripción: El sistema administrar los planos de cada proyecto.

* RF9.1: El sistema debe proporcionar la funcionalidad de subir planos en formato pdf.
* RF9.2: El administrador puede visualizar el plano y crear, editar y eliminar zonas identificadas como lotes.
* RF9.3: El administrador puede asociar cada zona al correlativo de los lotes previamente creados.

### 10. Gestion de Planos
Descripción: El sistema administrar los planos de cada proyecto.
* RF10.1: El sistema listara todos los proyectos y proporcionara una vista para visualizar el plano.
* RF10.2: El usuario puede seleccionar la zona, identificada como lote, podra ver el detalle de la informacion del lote.
* RF10.3: El usuario tendra una opcion para reservar el lote, si este esta en un estado disponible.
* RF10.3: Si el usuario no posee una cuenta, podra proporcionar un correo electronico y se generara una reserva que dura 72 horas.

# Requisitos No funcionales.
### 1. Rendimiento
* Descripción: El sistema debe responder de manera eficiente a las solicitudes de los usuarios.
* RNF1.1: El sistema debe ser capaz de manejar al menos 5000 usuarios concurrentes sin degradar el rendimiento.
* RNF1.2: El tiempo de respuesta para cualquier operación no debe exceder los 10 segundos bajo carga normal.

### 2. Escalabilidad
Descripción: El sistema debe poder escalar para manejar un aumento en la carga de trabajo.
* RNF2.1: El sistema debe poder escalar verticalmente para manejar aumentos en el tráfico de usuarios.
* RNF2.2: El sistema debera correr en una nube privada.

### 3. Seguridad
Descripción: El sistema debe garantizar la seguridad de los datos de los usuarios.
* RNF3.1: Todas las comunicaciones entre el cliente y el servidor deben ser cifradas utilizando HTTPS.
* RNF3.2: Los datos sensibles (contraseña) deben estar cifrados en la base de datos.

### 4. Disponibilidad
Descripción: El sistema debe estar disponible para los usuarios en todo momento.
* RNF4.1: El sistema debe contar con un plan de recuperación ante desastres que permita restaurar el servicio en menos de 2 hora en caso de fallo.

### 5. Usabilidad
Descripción: El sistema debe ser fácil de usar y accesible para todos los usuarios.
* RNF5.1: La interfaz de usuario debe ser intuitiva y fácil de navegar, siguiendo las mejores prácticas de diseño de experiencia de usuario (UX).
* RNF5.2: El sistema debe proporcionar una funcionalidad de ayuda en línea y documentación de usuario completa.

### 6. Mantenibilidad
Descripción: El sistema debe ser fácil de mantener y actualizar.
* RNF6.1: El código fuente del sistema debe seguir las mejores prácticas de codificación y estar bien documentado.
* RNF6.2: El sistema debe contar con pruebas automatizadas que cubran al menos el 70% del código.

### 7. Compatibilidad
Descripción: El sistema debe ser compatible con diversos dispositivos y navegadores.
* RNF7.1: El sistema debe funcionar correctamente en los navegadores web más comunes (Chrome, Firefox, Safari, Edge).
* RNF7.2: El sistema debe ser responsive y adaptarse a diferentes tamaños de pantalla, incluyendo dispositivos móviles y tablets.

