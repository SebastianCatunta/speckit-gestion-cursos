# Feature Specification: Gestión de Cursos Universitarios

**Feature Branch**: `[001-course-management]`

**Created**: 2026-06-19

**Status**: Draft

**Input**: User description: "quiero crear un sistema ficticio de Gestión de Cursos:

## Contexto del problema
Una universidad necesita un sistema para gestionar cursos ofrecidos a estudiantes. Actualmente los cursos se administran manualmente en papel, lo que causa duplicación de inscripciones, dificultad para encontrar cursos disponibles, y falta de información actualizada sobre instructores y horarios.

## Objetivo del sistema
Permitir que estudiantes vean cursos disponibles y se inscriban, y que instructores creen y gestionen sus propios cursos, todo en una plataforma centralizada y actualizada.

## Alcance
Funcionalidades incluidas:
- Estudiantes: ver lista de cursos, buscar cursos por categoría, inscribirse a cursos, ver cursos inscritos
- Instructores: crear cursos, editar información de cursos, ver estudiantes inscritos en sus cursos
- Cursos: título, descripción, instructor, categoría, duración (horas), precio, fecha de inicio, capacidad máxima
- Límite: máximo 5 cursos por estudiante simultáneamente

Funcionalidades NO incluidas (fuera del scope):
- Pagos reales o transacciones financieras
- Sistema de evaluación/notas de estudiantes
- Exámenes o certificacions
- Mensajería entre usuarios
- Waolners o cancelaciones

## Decisiones técnicas
- Backend: API REST con Node.js y Express
- Frontend: React con TypeScript
- Base de datos: PostgreSQL para datos persistentes
- Autenticación: JWT tokens para sesiones de usuario
- Arquitectura: MVC (Modelo-Vista-Controlador) separando routes, controllers, y models
- Hosting: AWS o similar para despliegue cloud

## Suposiciones o restricciones
- Cada curso tiene un instructor principal (no múltiples instructores)
- La capacidad máxima de un curso es entre 10 y 100 estudiantes
- Un curso solo se muestra como disponible si fecha de inicio es futura y hay cupo disponible
- Los instructores solo pueden gestionar sus propios cursos (no de otros)
- Sistema asume usuarios registrados con email validado
- No se manejan cursos recurrentes o con múltiples turnos"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Explorar cursos y filtrarlos por categoría (Priority: P1)

Un estudiante consulta la oferta disponible y usa la categoría para encontrar cursos relevantes.

**Why this priority**: Sin descubrimiento de cursos, el sistema no resuelve el problema principal de visibilidad y búsqueda.

**Independent Test**: Se puede probar abriendo el listado de cursos, aplicando un filtro por categoría y verificando que solo se muestran cursos que cumplen la condición de disponibilidad.

**Acceptance Scenarios**:

1. **Given** que existen cursos futuros con cupo disponible en distintas categorías, **When** un estudiante abre la lista y aplica un filtro por categoría, **Then** el sistema muestra solo los cursos de esa categoría que están disponibles.
2. **Given** que un curso no tiene cupo disponible o su fecha de inicio ya no es futura, **When** un estudiante busca cursos, **Then** ese curso no aparece como disponible.

---

### User Story 2 - Inscribirse y revisar cursos inscritos (Priority: P1)

Un estudiante se inscribe a un curso disponible y luego consulta su lista de cursos inscritos.

**Why this priority**: La inscripción es el valor central para el estudiante y debe quedar visible en su historial inmediato.

**Independent Test**: Se puede probar seleccionando un curso disponible, confirmando la inscripción y verificando que el curso aparece en la lista de inscritos.

**Acceptance Scenarios**:

1. **Given** que un estudiante elige un curso disponible, **When** confirma la inscripción, **Then** el curso se agrega a su lista de cursos inscritos.
2. **Given** que un estudiante no ha confirmado la inscripción, **When** cierra o cancela la acción, **Then** no se registra la inscripción.
3. **Given** que un estudiante ya está inscrito en un curso, **When** revisa su panel de cursos inscritos, **Then** ve ese curso en la lista.

---

### User Story 3 - Gestionar cursos propios (Priority: P2)

Un instructor crea y actualiza sus propios cursos y revisa quiénes están inscritos en cada uno.

**Why this priority**: Permite mantener el catálogo actualizado y vinculado al responsable correcto.

**Independent Test**: Se puede probar creando un curso, editándolo y consultando la lista de estudiantes inscritos desde la vista del instructor.

**Acceptance Scenarios**:

1. **Given** que un instructor inicia la creación de un curso, **When** completa los datos requeridos, **Then** el sistema registra el curso con título, descripción, instructor, categoría, duración, precio, fecha de inicio y capacidad máxima.
2. **Given** que un instructor tiene un curso propio, **When** edita sus datos, **Then** los cambios se reflejan solo en ese curso.
3. **Given** que un curso tiene estudiantes inscritos, **When** el instructor consulta ese curso, **Then** ve la lista de estudiantes inscritos.

### Edge Cases

- Un estudiante intenta inscribirse en más de cinco cursos simultáneamente.
- Un estudiante intenta inscribirse en un curso sin cupo disponible.
- Un estudiante intenta inscribirse en un curso cuya fecha de inicio ya no es futura.
- Un estudiante intenta inscribirse dos veces al mismo curso.
- Un instructor intenta editar un curso que no le pertenece.
- Un curso cambia de forma que deja de cumplir las condiciones de disponibilidad.
- Un estudiante cancela la confirmación de inscripción.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema debe mostrar únicamente cursos cuya fecha de inicio sea futura y que tengan cupo disponible en la lista de cursos disponibles.
- **FR-002**: El sistema debe permitir que los estudiantes busquen cursos por categoría.
- **FR-003**: El sistema debe permitir que un estudiante vea la lista de cursos inscritos.
- **FR-004**: El sistema debe solicitar confirmación explícita del estudiante antes de registrar una inscripción.
- **FR-005**: El sistema debe impedir que un estudiante tenga más de cinco cursos inscritos simultáneamente.
- **FR-006**: El sistema debe impedir inscripciones duplicadas del mismo estudiante al mismo curso.
- **FR-007**: El sistema debe permitir que un instructor cree cursos con título, descripción, instructor principal, categoría, duración en horas, precio, fecha de inicio y capacidad máxima.
- **FR-008**: El sistema debe permitir que un instructor edite únicamente sus propios cursos.
- **FR-009**: El sistema debe permitir que un instructor consulte la lista de estudiantes inscritos en sus cursos.
- **FR-010**: El sistema debe impedir la inscripción a cursos cuya fecha de inicio no sea futura o que no tengan cupo disponible.
- **FR-011**: El sistema no debe incluir pagos reales o transacciones financieras, sistema de evaluación ni notas, exámenes o certificaciones, mensajería entre usuarios, ni cancelaciones de cursos.
- **FR-012**: El sistema debe asumir usuarios registrados con correo electrónico validado para permitir el acceso.

### Key Entities *(include if feature involves data)*

- **Curso**: Representa una oferta académica con título, descripción, instructor principal, categoría, duración en horas, precio, fecha de inicio, capacidad máxima y estado de disponibilidad.
- **Estudiante**: Representa a la persona que consulta cursos, filtra por categoría y realiza inscripciones.
- **Instructor**: Representa a la persona que crea, edita y consulta sus cursos.
- **Inscripción**: Representa la relación entre un estudiante y un curso, incluyendo la confirmación y el estado de registro.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Al menos el 90% de los estudiantes puede encontrar un curso relevante por categoría en menos de 2 minutos.
- **SC-002**: El 100% de los cursos mostrados como disponibles cumplen simultáneamente con fecha de inicio futura y cupo disponible.
- **SC-003**: El 100% de los intentos de inscripción de un sexto curso simultáneo son rechazados.
- **SC-004**: El 100% de las inscripciones solo se registran después de una confirmación explícita del estudiante.
- **SC-005**: El 100% de los cursos creados o editados por un instructor conservan su relación con el instructor principal correcto.
- **SC-006**: Al menos el 95% de los instructores puede localizar la lista de estudiantes inscritos en uno de sus cursos en menos de 1 minuto.

## Assumptions

- El sistema es ficticio y no procesa pagos ni certificaciones reales.
- Cada curso tiene un único instructor principal.
- La disponibilidad de un curso depende solo de su fecha de inicio futura y de que tenga cupo disponible.
- La capacidad máxima de cada curso se mantiene dentro del rango de 10 a 100 estudiantes.
- Los usuarios ya existen en el sistema y tienen el correo validado antes de acceder.
- No existen cursos recurrentes ni múltiples turnos para un mismo curso.

## Visual Overview

### Course Discovery and Enrollment Flow

```mermaid
flowchart TD
	A[Student opens available courses] --> B[Filter by category]
	B --> C{Course is future-dated and has capacity?}
	C -- No --> D[Course is hidden or unavailable]
	C -- Yes --> E[Student selects course]
	E --> F[System asks for confirmation]
	F --> G{Student confirms?}
	G -- No --> H[No enrollment is recorded]
	G -- Yes --> I{Student already has 5 active courses?}
	I -- Yes --> J[Enrollment rejected]
	I -- No --> K[Enrollment recorded]
	K --> L[Course appears in enrolled courses]
```

### Core Entity Relationships

```mermaid
classDiagram
	class Curso {
		title
		description
		category
		durationHours
		price
		startDate
		maxCapacity
	}

	class Estudiante {
	}

	class Instructor {
	}

	class Inscripcion {
		confirmed
		status
	}

	Instructor "1" --> "many" Curso : manages
	Curso "1" --> "many" Inscripcion : has
	Estudiante "1" --> "many" Inscripcion : makes
```
