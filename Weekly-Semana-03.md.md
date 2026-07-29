# Semana 03 — 29 de julio
 
**Sprint:** Sprint 0
 
## Objetivo de la semana (según cronograma)
Consolidación y entrega del documento de Propuesta de Proyecto completo (contexto, objetivos, KPIs, alcance, fuentes de datos, metodología, cronograma, matriz de riesgos, estado del arte); preparación de la sustentación ejecutiva de 15 minutos.
 
## Logros de la semana
- Se consolidó y finalizó el documento de Propuesta de Proyecto completo: contexto de negocio (AS-IS/TO-BE), matriz de stakeholders, objetivos por componente de la trayectoria (Sistemas Intensivos, BD Avanzadas, Gobernanza), KPIs de negocio con sus SLAs técnicos asociados, alcance y restricciones, fuentes de datos, metodología (4 marcos de referencia + 8 fases), cronograma semana a semana (Sprint 0 a Sprint Final) y Anexo de Estado del Arte.
- Se identificaron y corrigieron inconsistencias entre secciones (ej. el modelo distribuido en Redis/Memorystore no aparecía en los objetivos ni en el alcance, aunque sí en la metodología) para que el documento sea coherente de principio a fin.
- Se construyó el cronograma detallado semana a semana para los 4 sprints, incluyendo la semana de receso académico.
- Se preparó la presentación ejecutiva de 15 minutos, incluyendo la justificación técnica de por qué el proyecto usa tres modelos de datos simultáneos (transaccional ACID, analítico en estrella, distribuido key-value) y por qué el streaming es real y no un batch disfrazado.
- Se creó el repositorio del proyecto en GitHub (`neobanx-fraud-detection`) con README inicial documentando arquitectura, fuentes de datos, modelos, KPIs y cronograma.
- Se estructuró la Wiki del repositorio con una página semanal (Weekly) por cada semana del proyecto, de la Semana 3 a la Semana 17.
## Bloqueos / Riesgos encontrados
- Ninguno crítico esta semana; el mayor reto fue asegurar coherencia entre las distintas secciones del documento de propuesta antes de la entrega.
## Próximos pasos (semana siguiente)
- Aprovisionar el proyecto en GCP (cuenta, billing, cuotas de gasto diario, IAM).
- Crear el tópico de Pub/Sub para el streaming de transacciones.
- Aprovisionar la instancia de Cloud SQL (PostgreSQL) para la capa transaccional.
## Responsable(s) de esta actualización
Equipo completo (Juan Esteban Alzate, Camilo Salazar Acevedo, María Alejandra Ocampo)
 
---
[⬅ Volver al índice](Home)