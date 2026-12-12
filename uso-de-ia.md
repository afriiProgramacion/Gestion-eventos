# Declaración de Uso de IA

## Herramientas utilizadas
- **OpenCode** (asistente de codificación basado en LLM) — modelo Nemotron 3 Ultra
- **GitHub Copilot** (complemento en VS Code / IntelliJ) — para autocompletado y sugerencias inline

## Qué partes del trabajo fueron asistidas por IA

### 1. Apoyo como tutor y revisión de código
La IA actuó principalmente como **tutor/pair programmer** para:
- Explicar conceptos de Spring Boot (perfiles, `@DataJpaTest` vs `@WebMvcTest`, Flyway, mappers DTO)
- Revisar la estructura del proyecto y sugerir organización en capas
- Aclarar dudas sobre JPA (`@ManyToOne` nullable, `@Enumerated(STRING)`, `@SequenceGenerator`)
- Ayudar a entender los mensajes de error de Gradle y JUnit

### 2. Ayuda puntual con bugs y dudas concretas
| Situación | Cómo ayudó la IA |
|-----------|------------------|
| **FK `organizador_id` nullable vs `evento_id` not null** | Explicó la diferencia semántica y confirmó que las anotaciones JPA estaban bien |
| **Dos `@GetMapping` con path variable (`/id/{id}` y `/nombre/{nombre}`)** | Confirmó que es la forma correcta de distinguirlos y por qué no usar `@RequestParam` |
| **Serialización `LocalDateTime` en DTO** | Sugirió usar `String` ISO-8601 en `EventoResponseDTO` para evitar problemas con Jackson |
| **Contraseñas en claro en `DataInitializer`** | Recordó que `Participante.contrasenia` debe hashearse con `BCryptPasswordEncoder` |
| **Test `@DataJpaTest` fallaba por FK** | Indicó que `Participante` requiere `Evento` persistido antes (`eventoRepo.save()`) |
| **Error `ClassNotFoundException` en tests** | Diagnosticó que es incompatibilidad de versiones (Spring Boot 4 + Java 25), no error de código |
| **Validación cruzada `fechaFin` ≥ `fechaInicio`** | Aclaró que `@FutureOrPresent` no basta y hace falta validación en servicio |
| **`actualizarEvento` incompleto** | Ayudó a escribir el test `TODO` como especificación para terminarlo después |

### 3. Documentación
- Redacción de **INFORME.md** a partir de mis indicaciones y el código existente
- Redacción de este **uso-de-ia.md**

## Qué partes fueron **exclusivamente mías**
- Todas las decisiones de arquitectura y tecnología (Spring Boot 4, Java 25, perfiles, Flyway)
- Escritura de **todo el código fuente**: entidades, repositorios, servicios, controladores, mappers, DTOs, excepciones, configuración
- Escritura de **todos los tests** (repositorio, servicio, controlador, aplicación)
- Ejecución de comandos Gradle, lectura de logs, depuración real en terminal
- Juicio sobre qué está "hecho" y qué queda pendiente (deuda técnica marcada con `TODO`)

## Conclusión
La IA fue un **tutor de apoyo**: me explicó conceptos, confirmó que mis soluciones eran correctas, me ayudó a entender errores y me ahorró búsquedas en documentación. El 100% del código y los tests los escribí yo, validándolos con la compilación y ejecución real.