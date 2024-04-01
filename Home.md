# Wiki del Backend de LogiSys

Documentación del proyecto de Backend de LogiSys. Esta guía sirve como una visión general completa de la estructura y los componentes de la aplicación. El proyecto está organizado utilizando una arquitectura modular.

## Visión General de la Estructura del Proyecto

La aplicación de Backend de LogiSys se divide en varios paquetes y módulos, cada uno con un propósito específico dentro de la arquitectura general de la aplicación. Aquí hay un breve resumen de los componentes principales:

- **`src/main/java/com/logisys/backend`**: El paquete raíz de la aplicación, que contiene todos los archivos de código fuente de Java organizados en subpaquetes:
  
  - **`controller`**: Contiene clases de controlador responsables de manejar solicitudes HTTP entrantes y responder con las respuestas HTTP apropiadas. Los controladores clave incluyen:
    - `AuthenticationController.java`: Gestiona la autenticación de usuarios.
    - `ClienteController.java`: Maneja operaciones relacionadas con clientes.
    - `EnvioController.java`: Gestiona operaciones de envío.
  
  - **`dto`** (Objetos de Transferencia de Datos): Facilita la transferencia de datos entre procesos, que contiene:
    - `ClienteDTO.java`
    - `EnvioDTO.java`
    - `EnvioMaritimoDTO.java`
    - `EnvioTerrestreDTO.java`
  
  - **`exception`**: Proporciona manejo centralizado de excepciones en toda la aplicación con:
    - `GlobalExceptionHandler.java`
  
  - **`model`**: Define el modelo de dominio de la aplicación, incluyendo entidades como:
    - `Bodega.java`
    - `Cliente.java`
    - `Envio.java`, `EnvioMaritimo.java`, `EnvioTerrestre.java`
    - `Puerto.java`
  
  - **`repository`**: Interfaces para el acceso a la base de datos, utilizando Spring Data JPA:
    - `BodegaRepository.java`
    - `ClienteRepository.java`
    - `EnvioMaritimoRepository.java`, `EnvioRepository.java`, `EnvioTerrestreRepository.java`
    - `PuertoRepository.java`
  
  - **`security`**: Contiene configuraciones de seguridad y utilidades para la autenticación y autorización.
  
  - **`service`**: Capa de servicio que contiene la lógica de negocio, asegurando la separación entre la capa web y la capa de acceso a datos.
  
- **`LogisysApplication.java`**: La clase principal que ejecuta la aplicación Spring Boot.

## Recursos

- **`application-local.properties`**: Configuración para el desarrollo local.
- **`application-prod.properties`**: Configuración para el entorno de producción.
- **`application.properties`**: Configuraciones generales de la aplicación.

## Estructura de Pruebas

Las pruebas están organizadas de manera similar a la estructura principal de la aplicación, asegurando una cobertura importante de las funcionalidades:

- **`controller`**: Pruebas unitarias para las clases de controlador.
- **`exception`**: Pruebas para los manejadores de excepciones personalizados.
- **`security`**: Pruebas relacionadas con las configuraciones de seguridad.
- **`service`**: Pruebas para las clases de la capa de servicio.

## Archivos Adicionales

- **`pom.xml`**: Define las dependencias del proyecto y las configuraciones de construcción.

El proyecto utiliza el flujo de trabajo de Gitflow, usando dos ramas principales para la gestión del desarrollo:

- **main**: La rama principal que contiene el código en producción. [Ver rama Main](https://github.com/lordmkichavi-andes/LogiSys/tree/main)
- **develop**: La rama de desarrollo donde se estan las nuevas características antes de ser desplegadas a producción. [Ver rama Develop](https://github.com/lordmkichavi-andes/LogiSys/tree/develop)

**Documentación API RESTful**: URL de la API y ejemplos de uso, proporcionado por Postman: [Documentación API LogiSys Ingeneo en Postman](https://documenter.getpostman.com/view/17160137/2sA35EZhrp)

