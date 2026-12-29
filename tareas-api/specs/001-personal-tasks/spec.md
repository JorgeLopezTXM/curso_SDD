# Feature Specification: Gestión de tareas personales

**Feature Branch**: `001-personal-tasks`

**Created**: 2026-12-29

**Status**: Draft

**Input**: Una API para que una persona gestione sus tareas personales: crear, listar, completar y borrar. Fuente de verdad: `notas/criterios.md`.

## Clarifications

### Session 2026-12-29

- Q: ¿Se permiten títulos duplicados? → A: Sí, se permiten títulos duplicados.
- Q: ¿Qué ocurre al completar una tarea ya completada? → A: Responde 200 sin cambios.
- Q: ¿Qué ocurre al completar o borrar una tarea inexistente? → A: Ambas operaciones responden 404.
- Q: ¿La lista incluye paginación? → A: No, no hay paginación.

## Historias de usuario

### H1 Crear

Como usuario quiero registrar una tarea con título para no olvidar lo que tengo pendiente.

**Prueba independiente**: Registrar una tarea válida y comprobar que recibe un identificador y queda pendiente.

### H2 Listar

Como usuario quiero ver mis tareas de la más reciente a la más antigua para saber qué tengo pendiente.

**Prueba independiente**: Crear varias tareas y comprobar que la lista conserva el orden más reciente a más antigua.

### H3 Completar

Como usuario quiero marcar una tarea como completada para distinguir lo que ya terminé.

**Prueba independiente**: Completar una tarea pendiente y comprobar su cambio de estado.

### H4 Borrar

Como usuario quiero borrar una tarea para quitar lo que ya no necesito.

**Prueba independiente**: Borrar una tarea existente y comprobar que desaparece de la lista.

## Criterios de aceptación

1. Dado el título "Comprar café", cuando creo la tarea, entonces recibo 201 con id y estado "pendiente". (FR-002)
2. Dadas dos tareas creadas, cuando las consulto, entonces cada una tiene un id distinto. (FR-001)
3. Dado un título vacío, cuando creo la tarea, entonces recibo 422. (FR-003)
4. Dado un título de 201 caracteres, cuando creo la tarea, entonces recibo 422. (FR-003)
5. Dadas las tareas "primera" y "segunda", creadas en ese orden, cuando pido la lista, entonces recibo "segunda" y luego "primera". (FR-004)
6. Dada una tarea pendiente, cuando la completo, entonces recibo 200 con estado "completada". (FR-006)
7. Dada una tarea completada, cuando la completo de nuevo, entonces recibo 200 y sigue igual. (FR-007)
8. Dado un id que no existe, cuando completo esa tarea, entonces recibo 404. (FR-008)
9. Dada una tarea existente, cuando la borro, entonces recibo 204 y ya no aparece en la lista. (FR-009)
10. Dado un id que no existe, cuando borro esa tarea, entonces recibo 404. (FR-005)

## Edge Cases

- El título vacío debe rechazarse.
- Un título de 201 caracteres debe rechazarse.
- Los títulos duplicados están permitidos.
- Completar una tarea inexistente debe responder 404.
- Completar una tarea ya completada debe mantenerla igual y responder 200.
- Borrar una tarea inexistente debe responder 404.
- La lista de tareas no admite paginación.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001** (ubicuo): El sistema deberá asignar un identificador único a cada tarea.
- **FR-002** (por evento): Cuando el usuario crea una tarea con título válido, el sistema deberá guardarla con estado "pendiente".
- **FR-003** (no deseado): Si el título está vacío o supera 200 caracteres, entonces el sistema deberá rechazar la tarea con error 422.
- **FR-004** (por evento): Cuando el usuario pide la lista, el sistema deberá ordenarla de la más reciente a la más antigua.
- **FR-005** (no deseado): Si el usuario borra una tarea que no existe, entonces el sistema deberá responder 404.
- **FR-006** (por evento): Cuando el usuario completa una tarea pendiente, el sistema deberá cambiar su estado a "completada".
- **FR-007** (por estado): Mientras una tarea esté completada, cuando el usuario la completa de nuevo, el sistema deberá responder 200 sin modificarla.
- **FR-008** (no deseado): Si el usuario completa una tarea que no existe, entonces el sistema deberá responder 404.
- **FR-009** (por evento): Cuando el usuario borra una tarea existente, el sistema deberá eliminarla de la lista.

### Key Entities

- **Tarea**: Representa una tarea personal con identificador único, título y estado. Dos tareas pueden compartir el mismo título.

## Fuera de alcance

Usuarios y login, edición del título, paginación, prioridad y fecha de vencimiento.
