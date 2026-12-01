# Contrato de datos

Define las entidades, campos, tipos y reglas del prototipo. Todos los datos son **ficticios**.

## Relaciones
- Un `user` (estudiante) crea muchos `clinical_records`.
- Un `patient` tiene muchos `clinical_records`.
- Un `clinical_record` tiene muchos `record_procedures`.
- Un `procedure_catalog` aparece en muchos `record_procedures`.
- Un `clinical_record` tiene muchas `reviews` (hechas por un `user` profesor).

## users
| Campo | Tipo | Reglas |
|---|---|---|
| id | integer | PK, autoincremental |
| full_name | varchar(120) | obligatorio |
| email | varchar(150) | obligatorio, único |
| role | varchar(20) | `student`, `teacher`, `admin` |
| is_active | boolean | por defecto `true` |
| created_at | timestamp | por defecto ahora |

## patients
| Campo | Tipo | Reglas |
|---|---|---|
| id | integer | PK |
| document_number | varchar(20) | obligatorio, único (ficticio) |
| full_name | varchar(120) | obligatorio |
| birth_date | date | obligatorio |
| sex | varchar(10) | opcional |
| phone | varchar(20) | opcional |
| created_at | timestamp | por defecto ahora |

## procedure_catalog
| Campo | Tipo | Reglas |
|---|---|---|
| id | integer | PK |
| name | varchar(120) | obligatorio, único (ej. profilaxis, aplicación de flúor) |
| description | text | opcional |
| is_active | boolean | por defecto `true` |

## clinical_records
| Campo | Tipo | Reglas |
|---|---|---|
| id | integer | PK |
| patient_id | integer | FK → patients.id |
| student_id | integer | FK → users.id (rol `student`) |
| record_date | date | obligatorio |
| reason | text | motivo de consulta, obligatorio |
| notes | text | observaciones, opcional |
| status | varchar(15) | `draft`, `submitted`, `approved`, `returned` |
| created_at | timestamp | por defecto ahora |
| updated_at | timestamp | se actualiza en cada cambio |

## record_procedures
| Campo | Tipo | Reglas |
|---|---|---|
| id | integer | PK |
| record_id | integer | FK → clinical_records.id |
| procedure_id | integer | FK → procedure_catalog.id |
| tooth_or_area | varchar(30) | opcional |
| observations | text | opcional |

## reviews
| Campo | Tipo | Reglas |
|---|---|---|
| id | integer | PK |
| record_id | integer | FK → clinical_records.id |
| teacher_id | integer | FK → users.id (rol `teacher`) |
| decision | varchar(10) | `approved` o `returned` |
| comment | text | obligatorio si `decision = returned` |
| reviewed_at | timestamp | por defecto ahora |

## Reglas de negocio
1. Solo un `student` puede crear registros; solo un `teacher` puede crear `reviews`.
2. Un registro `approved` no se puede modificar.
3. El cambio de `status` debe seguir: `draft → submitted → approved | returned`; `returned → submitted`.
4. Un registro debe tener al menos un procedimiento para pasar a `submitted`.

## Reportes previstos
- Procedimientos por estudiante y rango de fechas.
- Registros por estado.
- Historial de un paciente.
