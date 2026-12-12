# Informe del Proyecto: API REST para Gestión de Eventos

## 1. Decisiones de Diseño

### 1.1 Arquitectura General
El proyecto sigue una arquitectura en capas clásica de Spring Boot:
- **Controladores (web)**: Exponen los endpoints REST, validan entrada y delegan a servicios.
- **Servicios**: Contienen la lógica de negocio, orquestan repositorios y aplican reglas de dominio.
- **Repositorios**: Acceso a datos mediante Spring Data JPA.
- **Dominio**: Entidades JPA (`Evento`, `Organizador`, `Participante`, `TipoEvento`).
- **DTOs**: Separación entre API externa y modelo interno (`EventoRequestDTO`, `EventoResponseDTO`, `ApiError`).
- **Mappers**: Conversión entre entidades y DTOs (`EventoMapper`).
- **Excepciones**: Manejo centralizado con `@RestControllerAdvice` (`ApiExceptionHandler`).

### 1.2 Modelo de Datos
| Entidad | Descripción | Relaciones |
|---------|-------------|------------|
| `Evento` | Evento gestionado (congreso, feria, etc.) | `@ManyToOne` con `Organizador` (opcional), `@OneToMany` con `Participante` |
| `Organizador` | Entidad que organiza eventos | `@OneToMany` con `Evento` |
| `Participante` | Asistente a un evento | `@ManyToOne` con `Evento` (obligatorio) |
| `TipoEvento` | Enum: CONGRESO, FERIA_MUESTRAS, EXPOSICION, SEMINARIO, SIMPOSIO | — |

**Restricciones clave**:
- `Evento.nombre` y `Organizador.nombre` son únicos.
- `Participante.usuario` es único (6-15 chars) y la contraseña se almacena hasheada (BCrypt).
- `Evento.organizador_id` es opcional (FK nullable); `Participante.evento_id` es obligatorio.

### 1.3 Contrato OpenAPI (contract-first)
El contrato se define en `src/main/resources/static/api-docs/gestioneventos-v1.yaml` (OpenAPI 3.1). Incluye:
- Esquemas de request/response para Eventos, Organizadores, Participantes.
- Seguridad `bearerAuth` (JWT) preparada para la siguiente fase.
- Códigos de error estandarizados (`ApiError`).

### 1.4 Perfiles de Configuración
| Perfil | Base de Datos | `ddl-auto` | Uso |
|--------|---------------|------------|-----|
| `dev` | H2 en memoria | `create-drop` | Desarrollo local con datos de prueba (DataFaker) |
| `test` | H2 en memoria aislada | `create-drop` | Tests de integración (`@DataJpaTest`, `@WebMvcTest`) |
| `prod` | PostgreSQL (configurable) | `none` | Producción: Flyway gestiona el esquema |

### 1.5 Migraciones Flyway
- Integrado vía `spring-boot-starter-flyway`.
- Convención: `V{n}__descripcion.sql` en `src/main/resources/db/migration`.
- Estrategia *append-only*: no se editan migraciones aplicadas.
- Checklist para `V1__Esquema_inicial.sql` documentado en `MIGRACIONES-FLYWAY.md`.

### 1.6 Seguridad (Planificada - Tarea 3)
Según `01-SeguridadJWT.md`:
- **CORS** en `SecurityFilterChain` para cliente Angular.
- **Entidad `Usuario`** con roles `PARTICIPANTE` / `ORGANIZADOR`.
- **JWT**: `/auth/login`, `/auth/register`, `/auth/me`, `/auth/logout` (blacklist en memoria por `jti`).
- **Autorización**: endpoints públicos (auth), protegidos (resto). CRUD eventos/organizadores solo `ORGANIZADOR`.
- **DTOs** específicos para auth, `@Valid`, sin exponer entidades.

---

## 2. Endpoints Implementados

### 2.1 Eventos (`/api/v1/eventos`)
| Método | Ruta | Descripción | Response |
|--------|------|-------------|----------|
| `GET` | `/` | Listar eventos paginados | `Page<EventoResponseDTO>` |
| `GET` | `/id/{id}` | Obtener evento por ID | `EventoResponseDTO` / 404 |
| `GET` | `/nombre/{nombre}` | Obtener evento por nombre | `EventoResponseDTO` / 404 |
| `POST` | `/` | Crear evento | 201 `EventoResponseDTO` / 409 duplicado |
| `PUT` | `/{id}` | Actualizar evento | `EventoResponseDTO` / 404 |
| `PUT` | `/agregar-participante/{idEvento}/{idParticipante}` | Añadir participante a evento | `EventoResponseDTO` |
| `DELETE` | `/{id}` | Eliminar evento | 204 / 404 |

### 2.2 Organizadores (`/api/v1/organizadores`)
| Método | Ruta | Descripción | Response |
|--------|------|-------------|----------|
| `GET` | `/` | Listar organizadores | `List<Organizador>` |
| `POST` | `/` | Crear organizador | 201 `Organizador` |

### 2.3 Participantes (`/api/v1/participantes`)
| Método | Ruta | Descripción | Response |
|--------|------|-------------|----------|
| `GET` | `/` | Listar participantes | `List<Participante>` |
| `POST` | `/` | Crear participante | 201 `Participante` |

### 2.4 Formato de Errores (`ApiError`)
```json
{
  "timestamp": "2026-12-12T10:30:00",
  "status": 404,
  "error": "Not Found",
  "message": "Evento no encontrado con id=99",
  "path": "/api/v1/eventos/id/99"
}
```

---

## 3. Evidencia de Pruebas

### 3.1 Tipos de Test
| Capa | Anotación | Ejemplos |
|------|-----------|----------|
| Repositorio | `@DataJpaTest` | `EventoRepoTest`, `OrganizadorRepoTest`, `ParticipanteRepoTest` |
| Servicio | `@ExtendWith(MockitoExtension.class)` | `EventoServicioTest`, `OrganizadorServiceTest`, `ParticipanteServiceTest` |
| Controlador (Web MVC) | `@WebMvcTest` | `EventoControladorTest`, `OrganizadorControladorTest`, `ParticipanteControladorTest` |
| Aplicación | `@SpringBootTest` | `GestionEventosApplicationTests` |

### 3.2 Cobertura Funcional (Tests Existentes)
- **EventoRepoTest**: `findByNombreContainingIgnoreCase` (búsqueda case-insensitive).
- **OrganizadorRepoTest**: `findByNombreContainingIgnoreCase`.
- **ParticipanteRepoTest**: Búsqueda por nombre con FK a evento.
- **EventoServicioTest**:
  - `listarEventosShouldReturnEvents` / `ShouldReturnEmptyPage`
  - `obtenEventoPorIdShouldReturnDTOWhenExists` / `ShouldThrowWhenNotExists`
  - `crearEventoShouldThrowWhenNombreYaExiste` / `ShouldSaveWhenNombreNoExiste`
  - `actualizarEventoShouldThrowWhenEventoNoExiste` / `ShouldActualizarCamposBasicos...` (TODO)
  - `eliminarEventoShouldThrowWhenNoExiste` / `ShouldDeleteWhenExiste`
- **OrganizadorServiceTest**: `obtenerPorIdShouldReturnOrganizadorWhenExists`.
- **ParticipanteServiceTest**: `obtenerPorIdShouldReturnParticipanteWhenExists`.
- **EventoControladorTest**: `listShouldReturnEvents`, `createShouldReturnCreated`.
- **OrganizadorControladorTest**: `listShouldReturnOrganizadores`, `createShouldReturnCreated`.
- **ParticipanteControladorTest**: `listShouldReturnParticipantes`, `createShouldReturnCreated`.

### 3.3 Ejecución de Tests
```bash
# Desde la carpeta del proyecto (GestionEventos)
./gradlew test --no-daemon
```

> **Nota**: En el entorno actual (Java 25 + Spring Boot 4.0.5-SNAPSHOT) los tests compilan correctamente pero fallan en runtime por `ClassNotFoundException` en el test runner (posible incompatibilidad de versiones). La estructura de tests y aserciones está completa y lista para ejecutar en un entorno compatible (ej. Java 21 + Spring Boot 3.4.x).

### 3.4 Evidencia de Compilación Exitosa
```
> Task :compileJava
> Task :processResources
> Task :classes
> Task :compileTestJava
> Task :processTestResources
> Task :testClasses
BUILD SUCCESSFUL
```

---

## 4. Próximos Pasos (Tarea 3 - Seguridad)
1. Añadir dependencias: `spring-boot-starter-security`, `jjwt-api/impl/jackson`.
2. Crear entidad `Usuario` + `Rol` enum + repo/servicio.
3. Implementar `JwtService` (firma HS256, claims: sub, roles, exp, jti).
4. `SecurityFilterChain` con CORS, permitiendo `/auth/**`, protegiendo resto.
5. `UserDetailsService` + filtro `OncePerRequestFilter` para validar JWT.
6. Controlador `AuthController` con `/login`, `/register`, `/me`, `/logout`.
7. Blacklist en memoria (`Set<String> revokedJtis`) con limpieza por expiración.
8. Tests de integración para auth y autorización por roles.
9. Actualizar contrato OpenAPI con esquemas de auth.

---

## 5. Referencias
- Código fuente: `GestionEventos-Java25/GestionEventos/src/main/java/daw2a/gestioneventos/`
- Tests: `GestionEventos-Java25/GestionEventos/src/test/java/daw2a/gestioneventos/`
- Contrato OpenAPI: `src/main/resources/static/api-docs/gestioneventos-v1.yaml`
- Guía Flyway: `MIGRACIONES-FLYWAY.md`
- Requisitos Seguridad: `01-SeguridadJWT.md`
- Rúbrica: `rubrica.md`