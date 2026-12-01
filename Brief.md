# Brief: Gestión digital de historias clínicas en práctica de Salud Oral

## 1. Resumen
Prototipo web para que los estudiantes del Técnico Laboral en Auxiliar en Salud Oral registren historias clínicas y procedimientos durante su etapa práctica, y para que el profesor supervisor los revise y apruebe digitalmente.

## 2. Problema
- Hoy se usan formatos físicos en papel: alto consumo de papel.
- Es difícil consultar historiales anteriores.
- Hay poca trazabilidad de quién registró, cuándo y quién aprobó.
- La revisión y aprobación del profesor es manual.

## 3. Objetivo
Digitalizar el registro, la revisión y la consulta de historias clínicas de práctica, mejorando la trazabilidad y reduciendo el uso de papel.

## 4. Usuarios
| Rol | Qué necesita |
|---|---|
| Estudiante en práctica | Registrar pacientes y procedimientos, consultar su historial |
| Profesor supervisor | Revisar, aprobar o devolver registros, ver reportes |
| Administrador (opcional) | Gestionar usuarios y catálogo de procedimientos |

## 5. Funcionalidades (alcance)
1. Registro de datos del paciente.
2. Registro de procedimientos por el estudiante.
3. Revisión y aprobación por el profesor supervisor.
4. Consulta de historial.
5. Generación de reportes.

## 6. Fuera de alcance
Integración con sistemas institucionales, historia clínica electrónica completa, firma digital legal, diagnóstico/tratamiento/prescripción, agendamiento de citas, facturación, inventario, acceso de pacientes, app móvil nativa, IA clínica, interoperabilidad y despliegue en producción.

## 7. Supuestos y restricciones
- Es un prototipo académico; se usarán **datos ficticios**, nunca datos reales de pacientes.
- Cada registro tiene un estado: `borrador`, `enviado`, `aprobado`, `devuelto`.
- Un registro aprobado no se edita; solo se puede crear una corrección.

## 8. Criterios de éxito
- Un estudiante puede crear un registro completo en menos de 5 minutos.
- El profesor puede aprobar o devolver un registro con comentario.
- Se puede consultar el historial de un paciente y filtrar por estudiante, fecha y estado.
- Se puede generar un reporte de procedimientos por estudiante.

## 9. Riesgos
| Riesgo | Mitigación |
|---|---|
| Manejo de datos sensibles | Datos ficticios y control de acceso por rol |
| Requisitos incompletos | Entrevista con la jefa de programa |
| Alcance que crece | Respetar la lista de fuera de alcance |
