# 🗺️ MetaMapa - Diseño de Sistemas de Información (UTN FRBA)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![GeoTools](https://img.shields.io/badge/GeoTools-1169B0?style=for-the-badge&logo=map&logoColor=white)

**Trabajo Práctico Anual Integrador 2025 - Cátedra Diseño de Sistemas de Información (DDSI)**

**MetaMapa** es un sistema de código abierto diseñado para la recopilación, visibilización y mapeo colaborativo de información geolocalizada. Permite agrupar "Hechos" provistos por diferentes fuentes de datos (estáticas, dinámicas y proxy) en "Colecciones" temáticas, aplicando algoritmos de consenso para asegurar la veracidad de la información distribuida.

---

## 🚀 Funcionalidades Principales

- **Integración de Fuentes Híbridas:** Recopilación de datos desde fuentes estáticas (archivos CSV), dinámicas (carga colaborativa) y proxy (APIs externas).
- **Servicio Agregador:** Componente central que unifica hechos de diferentes orígenes.
- **Algoritmos de Consenso (Patrón Strategy):**
  - *Consenso Absoluto*
  - *Consenso Mayoría Simple*
  - *Consenso Múltiples Menciones*
- **Filtros Avanzados:** Filtrado por categoría, fecha de reporte/acontecimiento, departamento, municipio, provincia y fuente.
- **Procesamiento Geoespacial:** Soporte de geodatos a través de **GeoTools** interactuando con shapefiles (`.shp`) de Argentina (`ARG_ADM1`, `ARG_ADM2`).
- **APIs REST y GraphQL:** Exposición de servicios mediante endpoints REST tradicionales y consultas flexibles vía GraphQL.
- **Seguridad JWT:** Autenticación y autorización para la API.
- **Automatización (Schedulers):** Refresco periódico de colecciones y tareas en segundo plano.
- **Filtro Anti-Spam:** Verificación automática de solicitudes de eliminación.

---

## 🛠️ Tecnologías Utilizadas

- **Backend:** Java, Spring Boot
- **Gestor de Dependencias:** Maven (`mvnw`)
- **APIs:** Spring Web (REST), Spring for GraphQL
- **Seguridad:** Spring Security, JSON Web Tokens (JWT)
- **Persistencia:** JPA / Hibernate (con soporte para DTOs y Mappers)
- **Geolocalización:** GeoTools API
- **Procesamiento de Archivos:** OpenCSV / LectorCSV personalizado

---

## 📁 Estructura del Proyecto

El repositorio principal cuenta actualmente con el módulo **`agregador`**, estructurado bajo una arquitectura por capas:

```text
agregador/
├── .mvn/wrapper/          # Maven Wrapper
├── src/main/java/.../dds/
│   ├── config/            # Configuración de Seguridad (JWT), BD y GraphQL
│   ├── controllers/       # Controladores REST y GraphQL (Agregador, Fuentes)
│   ├── exceptions/        # Manejo global de excepciones
│   ├── externalApi/       # Integraciones con APIs externas (ej. SpamApi)
│   ├── listeners/         # Listeners de eventos
│   ├── models/
│   │   ├── dtos/          # Objetos de Transferencia de Datos (Entrada/Salida/GQL)
│   │   ├── entities/      # Entidades de Dominio (Coleccion, Hecho, Solicitud, etc.)
│   │   ├── events/        # Eventos de dominio
│   │   └── repositories/  # Interfaces de acceso a datos (Spring Data JPA)
│   ├── schedulers/        # Tareas programadas (ColeccionScheduler)
│   └── services/          # Lógica de negocio y procesamiento (GeoTools, Fuentes)
└── src/main/resources/
    ├── application.properties  # Configuración del entorno
    └── geodata/                # Shapefiles (ARG_ADM1, ARG_ADM2) para mapas
```

---

## ⚙️ Instalación y Ejecución

### Prerrequisitos
- **Java 17** o superior instalado.
- Base de datos configurada (revisar `application.properties`).

### Pasos para correr el proyecto

1. **Clonar el repositorio** y navegar a la carpeta del agregador:
   ```bash
   cd agregador
   ```

2. **Descargar dependencias y compilar** el proyecto usando el Maven Wrapper incluido:
   ```bash
   # En Linux / macOS
   ./mvnw clean install

   # En Windows
   mvnw.cmd clean install
   ```

3. **Ejecutar la aplicación**:
   ```bash
   ./mvnw spring-boot:run
   ```

El servidor iniciará (por defecto) en `http://localhost:8080`.

---

## 🌐 Endpoints Principales (Resumen)

El sistema expone información a través de REST y GraphQL:

- **GraphQL:** `/graphql` (Para consultas flexibles de Hechos y Colecciones).
- **REST APIs (Agregador & Fuentes):**
  - `GET /colecciones` - Obtener colecciones disponibles.
  - `GET /colecciones/{id}/hechos` - Obtener hechos de una colección con algoritmos de consenso aplicados.
  - `POST /solicitudes` - Crear solicitudes de eliminación (sujetas a filtro Spam).

---

## 👥 Equipo de Trabajo

* **[Becerra, José Luis](https://github.com/jbecerra0)** - Legajo: 204.675-1
* **[Gutiérrez Zevallos, José Leonardo](https://github.com/Leo-de-Riv3r)** - Legajo: 212.988-7
* **[Melitón Clemente, Genaro](https://github.com/genaromeliton)** - Legajo: 213.006-3
* **[Polastri, Lucca](https://github.com/lpolastri)** - Legajo: 214.015-9
* **[Samudio, Dante Ezequiel](https://github.com/SamDante)** - Legajo: 214.105-0
