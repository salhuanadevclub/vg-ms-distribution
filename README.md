
# Proyecto de Microservicio VG

## Objetivo del Proyecto

Este proyecto implementa una arquitectura integral de microservicios siguiendo patrones de diseño hexagonal para apoyar proyectos de responsabilidad social (PRS) con gestión de servicios eficiente, transparente y sostenible.

## Descripción General de los Proyectos de Responsabilidad Social (PRS)

### PRS 1: Sistema de Gestión de Agua y Saneamiento
Asegurar la gestión eficiente, transparente y sostenible de los servicios de agua potable y saneamiento en la comunidad, garantizando acceso equitativo, continuidad del servicio y participación activa de los usuarios.

**Características Principales:**
- Gestión transparente de servicios
- Control de acceso equitativo
- Monitoreo de continuidad del servicio
- Seguimiento de participación de usuarios
- Herramientas de participación comunitaria

### PRS 2: Sistema de Evaluación y Análisis del Rendimiento Estudiantil
Evaluación integral de calificaciones estudiantiles y análisis de rendimiento. Este componente proporciona verdadero valor competitivo al contener lógica especializada para evaluar el rendimiento estudiantil, determinar umbrales de rendimiento (como grado 11 "C" para bajo rendimiento), clasificar niveles de rendimiento y decidir cuándo se requiere intervención pedagógica.

**Características Principales:**
- Algoritmos de evaluación del rendimiento estudiantil
- Determinación de umbrales de rendimiento
- Clasificación de niveles de rendimiento
- Activadores de intervención pedagógica
- Análisis académico y reportes

## Arquitectura Técnica

### Patrón de Arquitectura
- **Arquitectura Hexagonal (Puertos y Adaptadores)**
- Separación limpia de la lógica de negocio de las preocupaciones externas
- Implementación del principio de inversión de dependencias
  <p align="center">
  <img src="https://tse1.mm.bing.net/th/id/OIP.ZzMmKpLDQcinpQP1CnrDRAAAAA?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" alt="Imagen ejemplo" width="400"/>
 </p>

### Stack Tecnológico
- **Java 17** - Versión LTS más reciente con características modernas del lenguaje
- **Programación Reactiva** - Procesamiento asíncrono no bloqueante
- **MongoDB** - Base de datos NoSQL basada en documentos
- **Spring WebFlux** - Framework web reactivo
- **PostgreSQL** - Opción alternativa de base de datos relacional

### Convenciones de Nomenclatura
- **Prefijo de Servicio:** `vg-ms-` (prefijo fijo para todos los microservicios)
- **Nombres de Campos:** Idioma inglés para todos los campos de base de datos y variables


### Configuración de Base de Datos
- **Principal:** MongoDB con drivers reactivos
- **Alternativa:** PostgreSQL con R2DBC
- **Gestión de Estado:** 
  - `A` - Activo
  - `I` - Inactivo (patrón de eliminación/restauración suave)

### Infraestructura

#### Configuración de Puertos
\`\`\`yaml
server:
  port: ${PORT:8080}
\`\`\`

#### Variables de Entorno
- `PORT` - Puerto del servicio (por defecto: 8080-8089 o 8100 - 9000)
- `MONGODB_URI` - Cadena de conexión de MongoDB
- `KEYCLOAK_URL` - Servidor de autenticación Keycloak
- `JWT_SECRET` - Secreto para firma de tokens JWT

<p align="center">
  <img src="https://res.cloudinary.com/dw8him6rb/image/upload/v1660309201/es_technology/screenshots/dev_yaml_file.png" alt="Archivo YAML de ejemplo" width="600"/>
</p>


### Seguridad
- **JWT (JSON Web Tokens)** - Autenticación sin estado
- **Keycloak** - Gestión de identidad y acceso
- **Control de acceso basado en roles (RBAC)**
- **Protección de endpoints de API**

<p align="center">
  <img src="https://jsreport.net/blog/keycloak-users.jpg" alt="Keycloak Usuarios" width="600"/>
</p>


### Orquestación Docker
- **Nomenclatura de Imágenes:** `vg-ms-{nombre-servicio}:{versión}`
- **Orquestación de contenedores** con Docker Compose
- **Configuraciones específicas por entorno**
- **Verificaciones de salud y monitoreo**

[![Gemini-Generated-Image-qsgyuiqsgyuiqsgy.png](https://i.postimg.cc/Dw9jS5TV/Gemini-Generated-Image-qsgyuiqsgyuiqsgy.png)](https://postimg.cc/5XmqGByp)



## Estructura del Proyecto
\`\`\`
src/
├── main/
│   ├── java/
│   │   └── com/vg/ms/
│   │       ├── application/        # Servicios de aplicación
│   │       ├── domain/             # Lógica de negocio
│   │       ├── infrastructure/     # Adaptadores externos
│   │       
│   └── resources/
│       ├── application{env}.yml
│      
├── test/
└── Dockerfile
├── docker-compose.yml(optional)
\`\`\`

## Primeros Pasos

### Prerrequisitos
- Java 17+
- Docker & Docker Compose
- MongoDB o PostgreSQL
- Servidor Keycloak
[![Gemini-Generated-Image-ba4pqbba4pqbba4p.png](https://i.postimg.cc/kgbwP8tT/Gemini-Generated-Image-ba4pqbba4pqbba4p.png)](https://postimg.cc/NKQR1KDX)

### Instalación
1. Clonar el repositorio
2. Configurar variables de entorno
3. Ejecutar con Docker Compose:
   \`\`\`bash
   docker-compose up -d
   \`\`\`

### Desarrollo
\`\`\`bash
./mvnw spring-boot:run
\`\`\`

## Documentación de API
- Swagger UI disponible en: `/swagger-ui.html`
- Especificación OpenAPI: `/v3/api-docs`

## Monitoreo y Salud
- Endpoint de verificación de salud: `/actuator/health`
- Endpoint de métricas: `/actuator/metrics`
- Información de aplicación: `/actuator/info`

## Contribución
1. Seguir principios de arquitectura hexagonal
2. Mantener convenciones de nomenclatura en inglés
3. Implementar patrones reactivos
4. Incluir pruebas integrales
5. Actualizar documentación
