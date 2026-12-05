# Patria

Plataforma de perfiles de diputados de Chile construida sobre datos abiertos de la Cámara de Diputados: extrae, consolida y sirve como API la información territorial y partidaria de cada parlamentario.

## Funcionalidades

- Extracción de diputados del período actual desde el webservice XML de opendata.camara.cl (`WSDiputado.asmx/retornarDiputadosPeriodoActual`), con parseo XPath vía Jsoup (nombre completo, alias de partido, distrito).
- Maestro territorial versionado con Flyway: 16 regiones, distritos electorales y 346 comunas, con asignación de distrito por comuna y corrección de distritos por diputado mediante script SQL.
- Consolidación de perfiles: el servicio `diputado_profile_service` consume las dos APIs de scraping y arma un perfil por diputado (nombre, partido, distrito, región, comunas).
- API REST documentada con springdoc (Swagger UI) y enriquecida con HATEOAS.
- Carga automática al arrancar cada servicio (`ApplicationReadyEvent`): la primera petición o el arranque disparan la ingesta.
- 11 clases de test con Mockito (servicios y controladores de los 3 módulos).

## Stack

Java 21 · Spring Boot 4.1.0 · Spring WebMVC + WebFlux (WebClient) · Spring Data JPA · Flyway (MySQL) · Jsoup · HATEOAS · springdoc-openapi 3.0.3 · Lombok · MySQL 8.0.46 · Docker / Docker Compose · Maven multi-módulo

## Arquitectura

Monorepo Maven con 3 microservicios, cada uno con su propia base de datos MySQL (esquema dedicado y usuario/grant propio):

```
                        opendata.camara.cl (XML/HTML)
                                   │
              ┌────────────────────┴────────────────────┐
              ▼                                         ▼
   scrap_diputados_service                 scrap_locations_service
   (BD: ms_scrap_diputados)                (BD: ms_scrap_locations)
   tabla: diputado                         tablas: region, distrito, comuna
   :8081                                   :8082
              │                                         │
              │      GET /api/v1/scrap/diputados        │
              │      GET /api/v1/scrap/distritos        │
              └────────────────┬────────────────────────┘
                               ▼ (WebClient, red patria-net)
                   diputado_profile_service
                   (BD: ms_profile)
                   tablas: profile, profile_comunas
                   :8083  →  GET /api/v1/profiles
```

La comunicación entre servicios es síncrona por DNS de contenedores Docker (`patria-scrap-diputados:8080`, `patria-scrap-locations:8080`), sin API gateway ni discovery. `mysql/init/init.sql` crea las 3 bases y sus usuarios al iniciar el contenedor MySQL.

## Cómo ejecutarlo

Requisitos: Docker y Docker Compose.

```bash
git clone https://github.com/Cheruless/Patria.git
cd Patria
docker compose up --build
```

`docker compose` levanta MySQL 8.0.46 (con healthcheck) y los 3 servicios. Cada servicio espera a que MySQL esté sano (`depends_on: condition: service_healthy`), ejecuta sus migraciones Flyway y dispara la ingesta inicial.

| Servicio | URL | Base de datos |
|---|---|---|
| scrap_diputados_service | http://localhost:8081 | ms_scrap_diputados |
| scrap_locations_service | http://localhost:8082 | ms_scrap_locations |
| diputado_profile_service | http://localhost:8083 | ms_profile |

Documentación OpenAPI/Swagger UI disponible en cada servicio: `http://localhost:808X/swagger-ui.html`.

Endpoints principales:

```
GET /api/v1/scrap/diputados        GET /api/v1/scrap/diputados/{id}
GET /api/v1/scrap/regiones         GET /api/v1/scrap/regiones/{id}
GET /api/v1/scrap/distritos        GET /api/v1/scrap/distritos/{id}
GET /api/v1/scrap/comunas          GET /api/v1/scrap/comunas/{id}
GET /api/v1/profiles               GET /api/v1/profiles/{id}
```

Para ejecutar los tests (desde la raíz del monorepo):

```bash
./mvnw test
```

> **Nota:** las credenciales de MySQL están definidas en `docker-compose.yml` y en los `application.yaml` de cada módulo (no hay `.env`). Es una deuda conocida del proyecto; para uso local basta con `docker compose up`, pero antes de exponerlo convendría externalizar secretos.

## Decisiones técnicas

- **Monorepo Maven multi-módulo**: un `pom.xml` padre con `dependencyManagement` de Spring Boot y 3 módulos hijos, cada uno con su `Dockerfile` y `src/` independientes. Mantiene versiones coherentes entre servicios y permite build por módulo (`-pl <módulo> -am`).
- **Base de datos por servicio**: cada microservicio tiene su esquema y usuario MySQL dedicado (creados por `mysql/init/init.sql`). Aísla los datos de extracción de los de consolidación, en línea con el patrón database-per-service.
- **Flyway con datos de referencia y curación versionada**: las 346 comunas, regiones y distritos se cargan como migraciones (`V2`–`V5`), y la corrección de distritos por diputado vive en `scripts/actualizar_distritos.sql`, ejecutado por `ScriptUtils` tras la ingesta. Así la limpieza de datos queda reproducible y no como un UPDATE suelto.
- **ETL con tolerancia a variantes de JSON**: `IProfileService` parsea la respuesta de los otros servicios aceptando formato `content`, HAL `_embedded` o arreglo simple, y los DTO usan `@JsonAlias` para tolerar distintas formas de nombres de campos. Reduce el impacto de cambios de contrato entre servicios.
- **Docker Compose con healthchecks**: los servicios no arrancan hasta que MySQL responde al `mysqladmin ping`, evitando la carrera clásica de "la BD aún no está lista".

## Qué aprendí / próximos pasos

Aprendí a estructurar un monorepo Maven con pom padre y módulos hijos, a orquestar microservicios con Docker Compose (red dedicada, healthchecks, volúmenes persistentes, init de BD), a diseñar un pipeline ETL de datos abiertos (extracción → transformación → consolidación → API) y a escribir tests con Mockito que mockean la cadena reactiva de `WebClient`.

Próximos pasos: externalizar secretos con `.env` + `.env.example`, implementar `IDistritoService.findById` (hoy devuelve `Optional.empty()` sin consultar la BD), sustituir los flags estáticos de ingesta por una estrategia de idempotencia real, alinear la versión de HATEOAS con la del parent, y agregar CI (GitHub Actions) que ejecute los tests.
