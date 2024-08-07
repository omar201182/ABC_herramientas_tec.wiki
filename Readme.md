# Sistema de Gestión de Uniformes

## Descripción

Este proyecto es un sistema de gestión para una empresa dedicada a la fabricación y venta de uniformes. El sistema automatiza la gestión de ventas, inventarios, clientes y producción, mejorando la eficiencia operativa y la precisión en el control de procesos.

## Problema Identificado

La empresa actualmente no cuenta con un sistema automatizado, lo que genera problemas en:
- **Gestión de Inventarios**: Desabastecimientos o excesos de stock.
- **Seguimiento de Ventas**: Registro manual y análisis limitado.
- **Relación con Clientes**: Falta de un sistema centralizado para gestionar la información.
- **Control de Producción**: Seguimiento ineficiente del proceso de producción.

## Solución

El sistema proporcionará:
- **Automatización de Inventarios**: Control preciso y alertas de reabastecimiento.
- **Gestión de Ventas**: Registro rápido y reportes detallados.
- **Gestión de Clientes**: Información centralizada y seguimiento de historial de compras.
- **Control de Producción**: Planificación y seguimiento en tiempo real.

## Arquitectura

El sistema se compondrá de los siguientes módulos:
- **Ventas**
- **Clientes**
- **Inventarios**
- **Producción**

La arquitectura del sistema es modular, permitiendo la integración de diferentes componentes y la escalabilidad futura.

## Tabla de Contenidos

1. [Descripción](#descripción)
2. [Problema Identificado](#problema-identificado)
3. [Solución](#solución)
4. [Arquitectura](#arquitectura)
5. [Requerimientos](#requerimientos)
6. [Instalación](#instalación)
7. [Configuración](#configuración)
8. [Uso](#uso)
    - [Usuario Final](#usuario-final)
    - [Usuario Administrador](#usuario-administrador)
9. [Contribución](#contribución)
10. [Roadmap](#roadmap)

## Requerimientos

- **Servidores de Aplicación**: Apache Tomcat, Nginx
- **Servidores Web**: Apache, Nginx
- **Base de Datos**: MySQL, PostgreSQL
- **Paquetes Adicionales**: 
  - Spring Framework
  - Hibernate ORM
- **Versión de Java**: Java 11+

## Instalación

### Ambiente de Desarrollo

1. Clona el repositorio:
    ```bash
    git clone https://github.com/tu-usuario/sistema-de-gestion-de-uniformes.git
    ```
2. Navega al directorio del proyecto:
    ```bash
    cd sistema-de-gestion-de-uniformes
    ```
3. Configura el entorno de desarrollo:
    ```bash
    ./gradlew setup
    ```

### Ejecución de Pruebas Manuales

1. Corre las pruebas:
    ```bash
    ./gradlew test
    ```

### Implementación en Producción

#### Ambiente Local

1. Compila el proyecto:
    ```bash
    ./gradlew build
    ```
2. Despliega la aplicación:
    ```bash
    java -jar build/libs/sistema-de-gestion-de-uniformes.jar
    ```

#### Heroku

1. Inicia sesión en Heroku:
    ```bash
    heroku login
    ```
2. Crea una nueva aplicación:
    ```bash
    heroku create
    ```
3. Despliega la aplicación:
    ```bash
    git push heroku main
    ```

## Configuración

### Configuración del Producto

Configura los archivos de propiedades en `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/tu_bd
spring.datasource.username=usuario
spring.datasource.password=contraseña

