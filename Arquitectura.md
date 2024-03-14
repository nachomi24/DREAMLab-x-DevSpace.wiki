# Documento de Diseño de Sistema (SDD IEEE 1016)

## 1. Introducción

### 1.1 Propósito

En esta propuesta, se presenta un esbozo para el Documento de Descripción del Diseño de Software (SDD) basado en el estándar IEEE 1016. El propósito de este documento es proporcionar una descripción detallada del diseño arquitectónico y de componentes del sistema de software en desarrollo.

### 1.2 Alcance

El SDD abordará los siguientes aspectos del diseño de software:

* Arquitectura del sistema: descripción de la estructura general del sistema y las relaciones entre sus componentes.
* Diseño detallado de componentes: descripción de cada componente del sistema, incluyendo su funcionalidad, interfaces, y relaciones con otros componentes.
* Consideraciones de rendimiento y escalabilidad.
* Estrategias de prueba y validación del diseño.

### 1.3 Definiciones, Acrónimos y Abreviaturas

* SDD: Documento de Descripción del Diseño de Software
* IEEE: Instituto de Ingenieros Eléctricos y Electrónicos
* API: Interfaz de Programación de Aplicaciones
* GUI: Interfaz Gráfica de Usuario
* SQL: Structured Query Language
* HTML: HyperText Markup Language
* CSS: Cascading Style Sheets
* JSON: JavaScript Object Notation
* XML: Extensible Markup Language
* CPU: Unidad Central de Procesamiento
* RAM: Memoria de Acceso Aleatorio
* SSL: Capa de Conexión Segura
* TLS: Capa de Seguridad de Transporte
* UI: Interfaz de Usuario
* UX: Experiencia de Usuario

### 1.4 Referencias

1. "ISO/IEC 25010:2011 Systems and software engineering -- Systems and software Quality Requirements and Evaluation (SQuaRE) -- System and software quality models", International Organization for Standardization (ISO), 2011.

2. "IEEE Std 1016-2009 - IEEE Standard for Information Technology--Systems Design--Software Design Descriptions", IEEE Computer Society, 2009.

### 1.5 Resumen

El Documento de Descripción del Diseño de Software (SDD) proporciona una visión detallada del diseño arquitectónico y de componentes del sistema en desarrollo. Se detallan las funciones del producto, la arquitectura del sistema, las interfaces, el diseño de datos y otros aspectos clave del diseño. También se abordan los atributos de calidad del sistema, como el rendimiento, la seguridad y la mantenibilidad. Además, se identifican problemas abiertos, riesgos y planes futuros para el desarrollo del sistema.

## 2. Descripción General del Sistema

### 2.1 Perspectiva del Producto

El sistema se integra en un entorno más amplio como una aplicación independiente que puede interactuar con otros sistemas a través de interfaces definidas. Las interfaces de usuario proporcionarán acceso a las funciones del sistema, mientras que las interfaces de programación de aplicaciones (API) permitirán la integración con sistemas externos.

### 2.2 Funciones del Producto

Las principales funciones del sistema incluyen:

* Gestión de usuarios: registro, autenticación y gestión de perfiles.
* Gestión de contenido: creación, edición y eliminación de contenido multimedia.
* Funcionalidades de búsqueda: búsqueda avanzada y filtrado de contenido.
* Administración del sistema: control de permisos, estadísticas y configuraciones.

### 2.3 Características y Restricciones del Usuario

Las características demográficas de los usuarios finales incluyen una amplia variedad de edades y niveles de habilidad técnica. Se espera que el sistema sea intuitivo y fácil de usar, con una interfaz de usuario clara y accesible. Las restricciones de los usuarios finales pueden incluir limitaciones de ancho de banda, dispositivos de pantalla pequeña y necesidades de accesibilidad.

### 2.4 Suposiciones y Dependencias

Suposiciones:

* Se asume que los usuarios tienen acceso a una conexión a Internet para utilizar el sistema.
* Se asume que los usuarios finales tienen dispositivos compatibles con las tecnologías web modernas.


## 3. Diseño de la Arquitectura

### 3.1 Representación Arquitectónica

El sistema sigue una arquitectura de cliente-servidor, donde el cliente es una aplicación web y el servidor proporciona servicios RESTful. Se utilizará el estilo arquitectónico MVC (Modelo-Vista-Controlador) para separar la lógica de negocio de la interfaz de usuario.

### 3.2 Descomposición del Sistema

El sistema se descompone en los siguientes subsistemas:

* Subsistema de gestión de usuarios.
* Subsistema de gestión de contenido.
* Subsistema de búsqueda.
* Subsistema de administración del sistema.

### 3.3 Diseño de la Interfaz

Las interfaces entre los componentes del sistema se basarán en protocolos HTTP para la comunicación entre el cliente y el servidor. Se utilizará JSON como formato de intercambio de datos para las API RESTful. Para la comunicación entre el servidor y los servicios externos, se implementarán mecanismos de autenticación segura basados en tokens.

### 3.4 Diseño de Datos

El diseño de la estructura de datos se basará en un modelo relacional para la persistencia de datos, utilizando un sistema de gestión de bases de datos SQL. Se utilizarán diagramas de entidad-relación para modelar la estructura de la base de datos y garantizar la integridad de los datos

## 4. Detalles del Diseño

### 4.1 Detalles de los Componentes del Sistema

Se proporcionará una descripción detallada del diseño para cada componente del sistema, incluyendo algoritmos específicos para la gestión de usuarios, gestión de contenido y otras funcionalidades clave. Se describirán los estados y las colaboraciones entre los componentes para garantizar un funcionamiento coherente del sistema.

### 4.2 Detalles de la Interfaz del Usuario

Se describirá el diseño de la interfaz de usuario, incluyendo mockups de pantalla, flujos de usuario y elementos de interacción como botones, formularios y menús desplegables. Se prestará especial atención a la usabilidad y la accesibilidad para garantizar una experiencia de usuario óptima.

## 5. Atributos de Calidad del Sistema

### 5.1 Rendimiento

Los atributos de calidad del sistema incluirán:

* Rendimiento: tiempos de carga rápidos y respuesta eficiente a las solicitudes del usuario.

### 5.2 Seguridad

* Seguridad: autenticación segura de usuarios y protección de datos sensibles.


### 5.3 Mantenibilidad


* Fiabilidad: minimización de errores y fallos del sistema mediante pruebas exhaustivas y monitoreo continuo.

### 5.4 Otras Consideraciones

Discutir otros atributos de calidad relevantes, como la fiabilidad, la escalabilidad y la usabilidad.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/802262ce-8554-433f-9419-9c8f8df79d7c/e011e7d3-07fa-4e98-be7d-6d43215b2474/Untitled.png)

https://iso25000.com/index.php/normas-iso-25000/iso-25010 

## 6. Otros

### 6.1 Problemas Abiertos

Se identificarán y discutirán cualquier problema de diseño que permanezca sin resolver o que requiera decisiones futuras durante el desarrollo del sistema.

### 6.2 Riesgos y Mitigaciones

Se enumerarán los riesgos identificados para el proyecto de diseño y se propondrán estrategias para mitigarlos y minimizar su impacto en el desarrollo del sistema.

### 6.3 Planes Futuros

Se esbozarán cualquier trabajo futuro previsto para el diseño o desarrollo del sistema, incluyendo mejoras de funcionalidad, optimizaciones de rendimiento y actualizaciones de seguridad.

### 6.4 Apéndices

Se incluirá cualquier información adicional relevante, como glosarios de términos técnicos, índices de contenido y registros de revisiones del documento para garantizar la integridad y la comprensión del SDD.