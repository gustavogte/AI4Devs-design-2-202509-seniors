links: 
tags: 
_____
# LTI – User Stories Principales

## US 1 — Crear un candidato
**ID:** LTI-US-001  
**Rol:** Reclutador  
**Como** reclutador  
**Quiero** registrar un nuevo candidato  
**Para** iniciar su proceso dentro del ATS

### Criterios de Aceptación (Gherkin)
- **Given** que estoy en la pantalla de "Nuevo Candidato"  
  **When** ingreso nombre, email, teléfono y adjunto el CV  
  **Then** el sistema guarda el candidato en estado `"new"`  
  **And** me muestra el detalle del candidato creado  

- **Given** que intento registrar un candidato con un email ya existente  
  **When** envío el formulario  
  **Then** el sistema me muestra un mensaje “El email ya existe”  
  **And** no crea un nuevo registro  

### Datos / Integraciones
- Entidad: `Candidate`
- Campos mínimos:
  - `name` (string, requerido)
  - `email` (string, requerido, único)
  - `phone` (string, opcional)
  - `cv_url` (string, opcional)
  - `status` (enum: new, screening, interview, offer, hired, rejected; default = `new`)
  - `created_at` (datetime, auto)
- Endpoint principal:
  - `POST /api/candidates/`

### Notas de Negocio
- El email es el identificador principal para evitar duplicados.
- El estado inicial de todo candidato es `new`.
- El CV puede ser adjuntado en el momento de la creación o posteriormente.

### Notas Técnicas
- Modelo Django `Candidate` en app `candidates`.
- Validar unicidad de `email` a nivel de modelo y serializer.
- Configurar campo `cv_url` como URL a un storage (ej. S3, MinIO, bucket interno).
- Crear tests de modelo y API para:
  - Creación exitosa
  - Error por email duplicado


---

## US 2 — Ver lista de candidatos filtrados
**ID:** LTI-US-002  
**Rol:** Reclutador  
**Como** reclutador  
**Quiero** ver la lista de candidatos  
**Para** poder filtrarlos por estado o vacante y trabajar mi pipeline

### Criterios de Aceptación
- **Given** que estoy en la vista de "Candidatos"  
  **When** no aplico ningún filtro  
  **Then** veo la lista de candidatos ordenados por `created_at` desc  

- **Given** que selecciono un filtro de estado (p.ej. `screening`)  
  **When** aplico el filtro  
  **Then** solo veo candidatos con `status = screening`  

- **Given** que selecciono una vacante específica  
  **When** aplico el filtro  
  **Then** solo veo candidatos asociados a esa vacante  

### Datos / Integraciones
- Endpoint:
  - `GET /api/candidates/?status=...&job_id=...&recruiter_id=...`
- Entidades:
  - `Candidate`
  - `Application` (para filtrar por vacante)
- Filtros:
  - `status`
  - `job_id`
  - `recruiter_id`

### Notas de Negocio
- La vista debe permitir combinar filtros (ej. estado + vacante).
- Paginación por defecto (ej. 20 registros por página).

### Notas Técnicas
- Uso de `DjangoFilterBackend` en DRF.
- Soporte de `ordering=-created_at` por defecto.
- Implementar paginación en DRF.


---

## US 3 — Registrar una vacante
**ID:** LTI-US-003  
**Rol:** HR Manager  
**Como** HR Manager  
**Quiero** crear una nueva vacante  
**Para** iniciar el proceso de reclutamiento y asignar candidatos

### Criterios de Aceptación
- Campos requeridos: `title`, `description`, `department`, `seniority`, `recruiter_owner`
- El `status` por defecto debe ser `open`.
- No se permite crear dos vacantes con el mismo `title` dentro de un mismo `department`.

### Datos / Integraciones
- Entidad: `JobOpening`
- Campos:
  - `title`
  - `description`
  - `department`
  - `seniority` (ej. junior, mid, senior)
  - `recruiter_owner` (FK a usuario)
  - `status` (open, paused, closed)
  - `created_at`
- Endpoint:
  - `POST /api/jobs/`

### Notas de Negocio
- Cada vacante debe tener un “dueño” (recruiter_owner).
- Las vacantes en estado `closed` no pueden recibir nuevas aplicaciones.

### Notas Técnicas
- Restricción de unicidad compuesta (`title`, `department`).
- Tests para:
  - Creación exitosa
  - Bloqueo de duplicados por título+departamento.


---

## US 4 — Asociar candidato a vacante (crear Application)
**ID:** LTI-US-004  
**Rol:** Reclutador  
**Como** reclutador  
**Quiero** asignar un candidato a una vacante  
**Para** iniciar y seguir su proceso de evaluación en esa vacante

### Criterios de Aceptación
- **Given** un candidato existente y una vacante abierta  
  **When** los relaciono desde la interfaz  
  **Then** se crea una `Application` en estado `applied`  

- **Given** que intento asignar el mismo candidato a la misma vacante dos veces  
  **Then** el sistema debe impedirlo y mostrar un mensaje de error.

### Datos / Integraciones
- Entidad: `Application`
- Relación:
  - `candidate` (FK Candidate)
  - `job` (FK JobOpening)
- Campos:
  - `status` (applied, screening, interview, offer, hired, rejected)
  - `applied_at`

### Notas de Negocio
- Un candidato puede aplicar a varias vacantes.
- Una vacante puede tener muchas aplicaciones.

### Notas Técnicas
- Restricción de unicidad (`candidate`, `job`).
- Endpoint:
  - `POST /api/applications/`
- Tests de API y modelo.


---

## US 5 — Registrar entrevista de un candidato
**ID:** LTI-US-005  
**Rol:** Reclutador  
**Como** reclutador  
**Quiero** agendar y registrar una entrevista  
**Para** llevar trazabilidad del proceso y resultados

### Criterios de Aceptación
- Debe ser posible seleccionar:
  - candidato
  - vacante (opcional, pero recomendable)
  - entrevistador
  - fecha y hora
- Se puede registrar el resultado (pass / fail / on-hold) y notas.

### Datos / Integraciones
- Entidad: `Interview`
- Campos:
  - `candidate` (FK)
  - `job` (FK opcional)
  - `interviewer` (FK a usuario)
  - `scheduled_at` (datetime)
  - `result` (null, pass, fail, on_hold)
  - `notes`
- Endpoint:
  - `POST /api/interviews/`

### Notas Técnicas
- Validar que el candidato exista y tenga al menos una `Application` activa (opcional, según reglas).
- Posible integración futura con calendar externo (Google/M365).


---

## US 6 — Cambiar estado del candidato / aplicación
**ID:** LTI-US-006  
**Rol:** Reclutador  
**Como** reclutador  
**Quiero** actualizar el estado del candidato en el proceso (screening, interview, offer, hired, rejected)  
**Para** mantener el flujo organizado y reportable

### Criterios de Aceptación
- Solo ciertos estados pueden saltar a otros (ej. `applied -> screening -> interview -> offer -> hired/rejected`).
- Debe quedar un log de cambios de estado.

### Datos / Integraciones
- Entidad principal: `Application` (estado por vacante)
- Entidad de soporte: `ApplicationStatusHistory`

### Notas Técnicas
- Endpoint:
  - `PATCH /api/applications/{id}/status/`
- Registrar historial de cambios con:
  - old_status
  - new_status
  - changed_by
  - changed_at


--- filename: 02_Backlog_LTI.md
# LTI – Backlog de Producto (MoSCoW)

## Metodología de Prioridad
Se usa **MoSCoW**:

- **Must**: Imprescindible para tener un ATS funcional mínimo.
- **Should**: Muy importante, pero no bloquea el MVP.
- **Could**: Aporta valor, pero puede posponerse.
- **Won’t (por ahora)**: Fuera del scope inicial.

---

## Backlog Inicial

| Prioridad | ID         | User Story                                | Descripción breve                                            | Dependencias                    |
|----------|------------|--------------------------------------------|--------------------------------------------------------------|---------------------------------|
| Must     | LTI-US-001 | Crear candidato                            | Alta de candidatos con datos básicos y CV                    | Ninguna                         |
| Must     | LTI-US-002 | Ver lista de candidatos filtrados          | Listado y filtros por estado/vacante                         | LTI-US-001                      |
| Must     | LTI-US-003 | Registrar vacante                          | Crear vacantes con dueño/recruiter y estado open             | Ninguna                         |
| Should   | LTI-US-004 | Asociar candidato a vacante (Application)  | Relacionar candidato–vacante y crear Application             | LTI-US-001, LTI-US-003          |
| Should   | LTI-US-005 | Registrar entrevista                       | Agendar entrevistas con candidato, job y entrevistador       | LTI-US-004                      |
| Could    | LTI-US-006 | Cambiar estado del candidato/aplicación    | Flujo de estados + historial de cambios                      | LTI-US-004                      |

---

## Épicas sugeridas

- **EPIC-1: Candidate Management**
  - LTI-US-001, LTI-US-002
- **EPIC-2: Job Management**
  - LTI-US-003
- **EPIC-3: Application & Interview Flow**
  - LTI-US-004, LTI-US-005, LTI-US-006


--- filename: 03_Prompts_Backlog_LTI.md
# LTI – Prompts usados para generar el Backlog y Conclusiones

## Prompt A – Contexto DDD + OpenSpec (MEJOR RESULTADO)

```text
Actúa como Product Owner senior.
Usa la documentación previa del proyecto LTI (dominio, entidades, endpoints, casos de uso y modelo de datos basado en OpenSpec).
Genera un Backlog completo: priorización, dependencias y agrupación por épicas.
Entrega en tabla Markdown.
Asegúrate de separar claramente Must, Should, Could.
```



---
Created on: 2025-11-17 at 20:48


