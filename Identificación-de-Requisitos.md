## 1. Módulo de información al conductor 

### 1.1 FR-001 Consultar espacios disponibles 

Id. Requerimiento | _FR-001_ 
------------ | ------------- 
Descripción | El sistema debe permitir al usuario poder realizar consultas sobre los parqueaderos que tienen espacios disponibles, de tal manera que pueda conocer con anticipación los sitios en donde podría encontrar un espacio para aparcar 
Entradas | Solicitud de consulta de información 
Proceso | El usuario a través del portal web podrá solicitar información de los espacios disponibles en parqueaderos cercanos 
Salidas | Información sobre parqueaderos que poseen espacios disponibles 
Prioridad | Alta 

### 1.2 FR-002 Consultar tiempo aproximado de saturación de parqueadero 

Id. Requerimiento | _FR-002_ 
------------ | ------------- 
Descripción | El sistema debe permitir realizar consultas sobre el tiempo aproximado en minutos en que el parqueadero seleccionado se queda sin espacios disponibles 
Entradas | Solicitud de consulta de información 
Proceso | El usuario a través del portal web podrá solicitar información del tiempo en minutos en que el parqueadero seleccionado se tarda en quedarse sin espacios disponibles 
Salidas | Información del tiempo en que el parqueadero seleccionado se queda sin espacios disponibles 
Prioridad | Media 
  
### 1.3 FR-003 Consultar tiempo aproximado de liberación de espacios de parqueo 
  
Id. Requerimiento | _FR-003_ 
------------ | ------------- 
Descripción | El sistema debe permitir realizar consultas sobre el tiempo aproximado en minutos en que el parqueadero seleccionado libera espacios de parqueo 
Entradas | Solicitud de consulta de información 
Proceso | El usuario a través del portal web podrá solicitar información del tiempo en minutos en que el parqueadero seleccionado vuelve a contar con espacios disponibles 
Salidas | Información del tiempo en que generalmente se liberan los espacios del parqueadero seleccionado 
Prioridad | Media 

### 1.4 FR-004 Reservar espacio de parqueo 

Id. Requerimiento | _FR-004_ 
------------ | ------------- 
Descripción | El sistema debe permitir la reserva de un espacio, a clientes que posean tarjeta digital de socio. 
Entradas | Parqueadero seleccionado, identificador de tarjeta digital 
Proceso | El usuario a través del portal web puede realizar la reserva de un solo espacio de parqueo, para poder realizar la reserva el cliente debe seleccionar el parqueadero e ingresar el identificador de la tarjeta digital de socio, al finalizar la reserva el conductor tiene 10 minutos como plazo para llegar al parqueadero seleccionado, de no ser así, se eliminará la reserva y el espacio seleccionado estará disponible nuevamente. 
Salidas | Datos de reservación, cambio de estado del espacio de parqueo reservado, tiempo de plazo para llegar al parqueadero 
Prioridad | Media 

### 1.5 FR-005 Consultar saldo disponible  

Id. Requerimiento | _FR-005_ 
------------ | ------------- 
Descripción | El sistema debe permitir al cliente realizar la consulta del saldo disponible de la tarjeta de socio 
Entradas | Identificador de tarjeta digital  
Proceso | El usuario a través del portal web podrá realizar consultas del saldo de su tarjeta de socio, únicamente ingresando su identificador de tarjeta. 
Salidas | Información sobre el saldo de la tarjeta de socio 
Prioridad | Media 

## 2. Módulo de gestión de parqueaderos 
### 2.1 FR-006 Registrar parqueadero 

Id. Requerimiento | _FR-006_ 
------------ | ------------- 
Descripción | El sistema debe permitir a las empresas (parqueaderos) poder registrarse para ser parte del sistema 
Entradas | Dirección, número de parqueos, información de servicios adicionales (opcional) 
Proceso | La empresa a través del portal web podrá registrarse para formar parte del sistema proporcionando datos como la dirección, número de parqueos, o información de servicios adicionales  
Salidas | Registro de la empresa(parqueadero) en el sistema  
Prioridad | Media   

### 2.2 FR-007 Actualizar disponibilidad de los espacios de parqueadero 

Id. Requerimiento | _FR-007_ 
------------ | ------------- 
Descripción | El sistema debe permitir al administrador del parqueadero informar sobre la disponibilidad y la no disponibilidad de los sitios de parqueo. 
Entradas | Información de los espacios de parqueo 
Proceso | El usuario a través del portal web podrá actualizar la disponibilidad de los espacios del parqueadero 
Salidas | Actualización de los espacios del parqueadero (libre, no disponible) 
Prioridad | Alta   

### 2.3 FR-008 Solicitar información sobre el uso de los espacios de parqueadero 

Id. Requerimiento | _FR-008_ 
------------ | ------------- 
Descripción | El sistema debe permitir al administrador del parqueadero poder visualizar información sobre el uso del parqueadero 
Entradas | Solicitud de consulta sobre uso 
Proceso | El administrador a través del portal web podrá acceder a información detallada sobre el uso del parqueadero, dicha información se la podrá filtrar por: día, semana, mes y año.  
Salidas | Información sobre el uso de los espacios de parqueadero 
Prioridad | Alta   

### 2.4 FR-009 Administrar datos sobre el precio de los espacios del parqueadero 

Id. Requerimiento | _FR-009_ 
------------ | ------------- 
Descripción | El sistema debe permitir al administrador configurar los precios de los espacios del parqueadero, estos precios dependerán de sus características 
Entradas | Datos sobre el precio de los espacios del parqueadero 
Proceso | El administrador del parqueadero podrá por medio del portal web fijará los precios de los espacios de parqueo, además de poder actualizarlos dependiendo sus características. 
Salidas | Actualización del precio de los espacios de parqueo 
Prioridad | Alta 

### 2.5 FR-010 Determinar políticas relacionadas a descuentos y promociones 

Id. Requerimiento | _FR-010_ 
------------ | ------------- 
Descripción | El sistema debe permitir determinar políticas relacionadas a descuentos y promociones para los conductores frecuentes 
Entradas | Datos de las políticas de descuentos y promociones 
Proceso | El administrador del parqueadero por medio del portal web podrá establecer las políticas de descuentos y promociones que regirán en dicha empresa. 
Salidas | Registro de las políticas de descuento y promociones 
Prioridad | Media 

## 3. Módulo de gestión de cobro 
### 3.1 FR-011 Adquirir tarjeta digital de socio 

Id. Requerimiento | _FR-011_ 
------------ | ------------- 
Descripción | El sistema debe permitir a los clientes adquirir una tarjeta de socio recargable, que le permitirá, reservar y pagar el estacionamiento en los parqueaderos  
Entradas | Solicitud de adquisición de tarjeta virtual de socio 
Proceso | El cliente por medio del portal web, podrá adquirir una tarjeta virtual de socio 
Salidas | Identificador de la tarjeta virtual de socio  
Prioridad | Media  

### 3.2 FR-012 Recargar tarjeta de socio 

Id. Requerimiento | _FR-012_ 
------------ | ------------- 
Descripción | El sistema debe permitir al conductor realizar recargas de saldo de la tarjeta de socio a través de una pasarela de pago  
Entradas | Identificador de la tarjeta de socio, comunicación con la pasarela de pago 
Proceso | El cliente podrá realizar recargas de saldo de la tarjeta proporcionando el identificador de la misma para que la pasarela gestione la transacción correspondiente. 
Salidas | Recarga de saldo en la tarjeta, actualización de los datos. 
Prioridad | Media 

### 3.3 FR-013 Cobrar el espacio del parqueadero 

Id. Requerimiento | _FR-013_ 
------------ | ------------- 
Descripción | El sistema debe permitir al administrador cobrar por el tiempo de uso del espacio en el parqueadero. 
Entradas | Forma de pago, datos del tiempo de uso del espacio de parqueadero, políticas de descuento o promociones (opcional) 
Proceso | El administrador del parqueadero debe seleccionar la forma de pago que utilizará el conductor, además dependiendo el parqueadero se podrá aplicar algún descuento o promoción de acuerdo con las políticas establecidas  
Salidas | Registro de los datos de uso del espacio del parqueadero, actualización de saldo de tarjeta virtual (en pagos mediante tarjeta de socio) 
Prioridad | Alta


## DIAGRAMA DE CASOS DE USO

![Image of use cases](https://i.imgur.com/vrpBXzx.jpg)


