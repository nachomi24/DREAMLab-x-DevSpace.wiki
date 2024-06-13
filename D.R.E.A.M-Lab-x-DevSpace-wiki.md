Welcome to the DREAMLab-x-DevSpace wiki!

## Requerimientos del Sistema
### Requerimientos de Hardware
- Conexión a internet
- 8 MB de almacenamiento

### Requerimientos de Software
- Sistema operativo compatible.
- FastAPI (v.0.109.2)
- OpenAI (v.1.23.3)
- Azure
- React (v.18.2.0)
- MySQL
- Python (v.3.0)
- Cypress (v.18.15.0)

## Arquitectura del Sistema
### Componentes Principales
Los módulos principales de la arquitecutra son React, FastAPI, Azure, CpenAI, Python, y MySQL.
El frontend está desarrollado con React. Al momento que el usuario interactúa con el bot se hace una petición mediante FastAPI para conectarse a la Inteligencia Artificial del mismo bot. La API etá desarrollada en Python y hace peticiones a la Inteligencia Artifical de OpenAI, cuando el sistema guarda la información en la base de datos esto se hace por medio queries MySQL. 

### Diagrama de Arquitectura
<img width="619" alt="image" src="https://github.com/nachomi24/DREAMLab-x-DevSpace/assets/66391621/1b892a91-c9ba-472d-8838-ace4aa285865">

## Instalación
Hacer referencia al siguiente manueal de instalación https://drive.google.com/file/d/1EAK7wT0NKBFbWVWD53g4h_z6NRGIrPuC/view?usp=drive_link


## Uso
No comercial, propiedad de estudiantes.

## Funcionalidades
Reservar y hacer inicio de sesión por medio de un bot.

## Actualizaciones y Versiones
Historial de versiones del software y notas de actualización.
Versión 00: 29/02/2024
Versión 01: 13/03/2024-Prueba de concepto, bot funcional.

## Licencia
Propietaria. Se restringe la modificación y distribución del software a los miembros de este equipo. Derechos de autor no aplicables. Redistribución prohibida. La modificación del código y/o su venta a terceros queda estrictamente prohibida y su uso se limita a aquellos establecidos en el programa.