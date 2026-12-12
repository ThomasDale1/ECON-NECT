# Hub de Operaciones — Plan Maestro del Equipo 5

## 0. Propósito de este documento

Este documento es la **fuente común de contexto y coordinación** para los cuatro integrantes del Equipo 5 — Goat Goating Goats. Su objetivo es que todos trabajen en paralelo sobre una misma definición del producto, con contratos claros entre datos, backend, frontend y proceso/negocio.

El reto oficial pide diseñar y construir en 24 horas un MVP que integre Prisma y Startrack, documente el mapeo entre sistemas, defina responsabilidades operativas y demuestre una consulta unificada de maquinaria. Además, suma puntos proponer indicadores nuevos, mejorar trazabilidad y reducir tiempos muertos.

**Regla de trabajo:** nadie debe construir una solución aislada. Todo componente debe poder conectarse al modelo canónico y a los contratos definidos en este documento.

---

# 1. Contexto del reto

## 1.1 Problema de negocio

Grupo ECON usa dos plataformas con dominios distintos:

- **Prisma / Nexus**: maquinaria, solicitudes, proyectos, asignaciones, disponibilidad operativa, bitácoras y control.
- **Startrack**: vehículos, tareas de traslado, GPS, geocercas, conductor/motorista y mantenimiento.

Ambos sistemas pueden describir simultáneamente la misma operación, pero **sus estados no necesariamente significan lo mismo**. Ejemplo oficial: una maquinaria puede aparecer `Ocupada` en Prisma y una tarea de traslado `Completada` en Startrack; ambos estados pueden ser correctos porque pertenecen a objetos diferentes.

El reto no es “hacer que los estados sean iguales”. El reto es **entender el contexto y construir una interpretación operativa unificada**.

## 1.2 Recurso principal del Equipo 5

Usar como fixture principal de desarrollo, pero **nunca hardcodear**:

- Equipo: Equipo 5 — Goat Goating Goats
- Maquinaria: Retroexcavadora
- Código sandbox: `RE-02`
- Motorista: `MOT-005`
- Proyecto: `PROY-005 — Proyecto Épsilon`
- Geocerca: `Proyecto Épsilon — La Libertad`

El jurado puede solicitar en vivo otro equipo/partida, por lo que la solución debe ser genérica.

## 1.3 Requerimientos obligatorios que el producto debe cubrir

- Inventario de campos o términos nuevos creados por el equipo.
- Matriz de mapeo Prisma ↔ Startrack, incluyendo campos sin equivalente directo.
- Matriz RACI para al menos Mantenimiento, Logística y Equipos, y Técnica de Proyectos.
- Consulta unificada de estado y ubicación de un equipo.
- Visualización de al menos un caso de estados distintos y explicación de su resolución.
- Al menos un indicador operativo visible gracias a la integración.
- Arquitectura de integración vía API, manejo de errores y sincronización de estados.
- Prototipo navegable y defendible durante una consulta arbitraria del jurado.

---

# 2. Tesis del producto y factor diferenciador

## 2.1 Posicionamiento

No construir “otro dashboard que junta dos tablas”.

Construir una **capa de decisión operacional**:

> El sistema no solo dice dónde está una maquinaria y qué estado muestra cada plataforma. Determina si la operación está alineada con lo esperado, explica lo que puede interpretar, reconoce cuando no puede concluir, y dirige la situación al responsable adecuado.

Nombre conceptual recomendado para pitch:

**ECON Operations Intelligence Layer**

El dashboard es la interfaz; el producto real es el **motor de interpretación y excepciones**.

## 2.2 Pregunta principal que debe responder el sistema

No solo:

> ¿Dónde está RE-02?

Sino:

> ¿RE-02 está donde debería estar, haciendo lo que debería estar haciendo, puede cumplir lo planificado y, si no, quién debe actuar?

---

# 3. Features obligatorios del sistema

Estos siete features constituyen el alcance principal definido por el equipo.

## 3.1 Expected vs Actual

### Objetivo
Separar lo que **debería ocurrir** según la planificación de lo que **realmente se observa**.

### Expected
Información derivada principalmente de Prisma:

- proyecto solicitado;
- período requerido;
- equipo asignado;
- estado de solicitud;
- disponibilidad/estado operativo esperado;
- asignación de recurso.

### Actual
Información observada principalmente en Startrack:

- tarea de traslado;
- estado de la tarea;
- destino;
- posición GPS;
- geocerca;
- conductor/motorista;
- mantenimiento/servicio cuando aplique.

### Salida esperada
Por operación/activo:

| Variable | Expected | Actual | Resultado |
|---|---|---|---|
| Proyecto/Destino | Proyecto Épsilon | Geocerca Épsilon | Compatible |
| Disponibilidad | Ocupada/Asignada | Vehículo Normal | Compatible |
| Traslado | Debe completarse | Pendiente | Atención |
| Localización | Dentro de proyecto | Fuera de geocerca | Desviación |

### Criterio de aceptación
El usuario puede identificar en menos de 10 segundos qué estaba planificado, qué está ocurriendo y dónde existe una desviación.

---

## 3.2 Operational State Engine

### Objetivo
Interpretar el contexto combinado y producir un **estado integrado derivado**, sin reemplazar los estados nativos de Prisma o Startrack.

### Taxonomía recomendada

- `ALIGNED` — operación consistente.
- `ATTENTION` — condición válida pero merece revisión.
- `AT_RISK` — combinación que puede impedir el cumplimiento.
- `HUMAN_REVIEW` — evidencia insuficiente o ambigua; el sistema no debe inventar una conclusión.

### Principio esencial
`Prisma.status != Startrack.status` **no significa error automáticamente**.

El motor debe preguntar primero:

1. ¿Qué objeto describe cada estado?
2. ¿Se refieren al mismo activo?
3. ¿Se refieren al mismo proyecto/operación?
4. ¿Son temporalmente comparables?
5. ¿Existe suficiente evidencia para interpretar?

### Reglas iniciales recomendadas

| ID | Condición | Resultado |
|---|---|---|
| R01 | Prisma `Ocupada` + tarea Startrack `Completada` | `ALIGNED`; son estados de objetos diferentes y compatibles |
| R02 | Prisma `Mant. correctivo`/condición no operativa + traslado `Pendiente` | `AT_RISK`; posible bloqueo de traslado |
| R03 | Solicitud `Aprobada` + maquinaria no asignada | `ATTENTION`; falta asignación |
| R04 | Proyecto Prisma y destino/geocerca Startrack coinciden | evidencia positiva de alineación |
| R05 | Proyecto Prisma y destino/geocerca no coinciden con alta confianza de identidad | `AT_RISK` o `ATTENTION` según contexto |
| R06 | Campos críticos faltantes o identidad de activo dudosa | `HUMAN_REVIEW` |
| R07 | Mapeo contextual sin evidencia suficiente | `HUMAN_REVIEW`, no “error” |
| R08 | Operador Prisma y conductor Startrack son distintos | no asumir conflicto: pueden representar roles distintos; revisar contexto |

---

## 3.3 Alert + Explanation

### Objetivo
Toda alerta debe ser explicable y trazable.

### Formato mínimo

- severidad;
- activo;
- título;
- qué observó Prisma;
- qué observó Startrack;
- interpretación;
- impacto potencial;
- confianza;
- campos faltantes o ambiguos;
- acción sugerida;
- responsable funcional;
- fuentes utilizadas.

### Ejemplo

**Riesgo de incumplimiento de traslado**

- Prisma: maquinaria en mantenimiento correctivo.
- Startrack: tarea de traslado pendiente.
- Interpretación: ambos datos pueden ser válidos individualmente, pero juntos indican que el traslado podría no ejecutarse.
- Acción: confirmar disponibilidad o reasignar unidad.
- Confianza: alta si el activo está identificado de forma directa.

---

## 3.4 Action + Responsible

### Objetivo
Convertir una alerta en una decisión operacional.

La plataforma no debe limitarse a “detectar inconsistencias”. Debe indicar:

- acción sugerida;
- dueño de la acción;
- quién aprueba;
- quién debe ser consultado;
- quién debe ser informado.

La asignación se basa en la matriz RACI que debe validar el integrante de Process/Product con los mentores. **No inventar responsabilidades definitivas sin validación.**

### Ejemplo conceptual

- Situación: mantenimiento correctivo + traslado pendiente.
- Acción: bloquear salida hasta confirmar disponibilidad o reasignar activo.
- Responsable propuesto: Mantenimiento para condición técnica; Logística para reprogramación/reasignación.
- Informar: Proyecto.

---

## 3.5 Confidence / Data Quality

Este es uno de los factores diferenciadores principales.

### Problema que resuelve
No toda relación entre sistemas es directa. Parte de la operación depende de registros humanos, tiempos de actualización y contexto.

El sistema debe distinguir entre:

1. **“Los datos indican un riesgo”**
2. **“Los datos no son suficientes para concluir”**

Nunca confundir ambos casos.

### Dos niveles de confianza

#### A. Mapping Confidence
Calidad de la relación entre campos/entidades.

- `DIRECT` — identificador/equivalencia fuerte.
- `DERIVED` — relación calculada mediante una regla transparente.
- `CONTEXTUAL` — inferida por nombre, proyecto, geocerca, tipo, etc.
- `NONE` — sin equivalente razonable.

#### B. Interpretation Confidence
Confianza en la conclusión operativa del motor.

- `HIGH`
- `MEDIUM`
- `LOW`
- `INSUFFICIENT`

### Recomendación de score determinístico
No usar ML solo para aparentar inteligencia. Usar evidencia auditable.

Ejemplo de score propuesto:

- identidad directa del activo: +40
- proyecto/destino mapeado de forma directa: +20
- ventana temporal compatible: +15
- motorista/conductor relacionado: +10
- estado relevante presente en ambas fuentes: +10
- datos críticos completos: +5

El score solo es una **propuesta del equipo**, no una verdad del negocio. Debe documentarse y mostrarse como heurística.

### Regla de seguridad conceptual
Si la confianza está por debajo del umbral acordado, el motor produce `HUMAN_REVIEW`, no una alerta definitiva.

---

## 3.6 Operational Alignment Rate (OAR)

### Objetivo
Crear un KPI propio que solo existe porque ambas plataformas fueron integradas.

### Definición recomendada

`OAR = Operaciones clasificadas ALIGNED / Operaciones interpretables automáticamente × 100`

No usar todas las operaciones como denominador, porque las que carecen de evidencia deben contabilizarse aparte.

Por eso siempre mostrar OAR junto a:

### Interpretation Coverage

`Interpretation Coverage = Operaciones con evidencia suficiente / Operaciones integradas × 100`

### Human Review Rate

`Human Review Rate = Operaciones HUMAN_REVIEW / Operaciones integradas × 100`

Esta tríada evita dar una falsa sensación de precisión.

---

## 3.7 KPI Dashboard

### Objetivo
Mostrar indicadores que aporten valor más allá del requisito mínimo y ayuden a las tres gerencias.

El dashboard debe priorizar indicadores que **solo son posibles o mejoran sustancialmente con la integración**.

---

# 4. Catálogo de KPIs recomendado

## 4.1 KPIs Tier A — Prioridad máxima para el MVP

Estos indicadores son los más alineados con el diferenciador y no dependen necesariamente de un historial largo.

| KPI | Fórmula / lógica | Valor | Datos |
|---|---|---|---|
| **Operational Alignment Rate** | ALIGNED / interpretables | salud de la operación integrada | Prisma + Startrack + Rules Engine |
| **Interpretation Coverage** | interpretables / integradas | muestra cuánto puede interpretar realmente el sistema | Data Quality Engine |
| **Human Review Rate** | HUMAN_REVIEW / integradas | cuantifica dependencia humana y ambigüedad | Rules + Confidence |
| **Operations at Risk** | count(AT_RISK) | cola priorizada de riesgos operativos | Rules Engine |
| **Operations Requiring Attention** | count(ATTENTION) | situaciones no críticas que necesitan seguimiento | Rules Engine |
| **High-Confidence Mapping Rate** | mappings DIRECT/DERIVED confiables / mappings usados | calidad de integración | Mapping Matrix |
| **Critical Data Completeness** | campos críticos presentes / campos críticos esperados | confiabilidad del análisis | Canonical Model |
| **Maintenance Conflict Rate** | operaciones con activo no operativo + movimiento pendiente / operaciones con movimiento | riesgo de incumplimiento por mantenimiento | Prisma + Startrack |

## 4.2 KPIs Tier B — Implementar si el sandbox expone posición/histórico/timestamps suficientes

| KPI | Definición | Nota |
|---|---|---|
| **Tiempo fuera de geocerca sin justificación** | tiempo acumulado fuera de geocerca asignada sin evento/razón reconocida | ejemplo explícito de RF-06 |
| **Geofence Compliance Rate** | tiempo/eventos dentro de geocerca correcta / total observado | requiere posición actual o histórica |
| **On-time Transfer Rate** | traslados completados dentro de ventana programada / traslados completados | requiere fecha real de finalización |
| **Transfer Lead Time** | fin real de traslado - inicio/planificación | requiere timestamps reales |
| **Request-to-Assignment Time** | timestamp asignación - timestamp solicitud | validar disponibilidad de timestamps |
| **Assignment-to-Arrival Time** | llegada a geocerca - asignación | requiere eventos de GPS/tiempo |
| **Maintenance Downtime** | tiempo de indisponibilidad por mantenimiento | requiere inicio/fin de servicio |

## 4.3 KPIs Tier C — Roadmap futuro

No presentarlos como implementados si el dataset no los soporta.

- Utilización real de flota por período.
- Idle time / tiempo muerto por activo.
- Costo por hora productiva.
- Costo de retrasos atribuibles a logística o mantenimiento.
- Forecast de disponibilidad.
- Recomendación de reasignación óptima de maquinaria.
- Optimización de zonas/geocercas.

## 4.4 KPI Dashboard recomendado

### Fila 1 — Salud operacional
- OAR
- Interpretation Coverage
- Human Review Rate
- Operations at Risk

### Fila 2 — Excepciones
- Maintenance Conflicts
- Geofence Exceptions
- Project/Destination Mismatches
- Missing Critical Data

### Fila 3 — Operación logística, si hay timestamps
- On-time Transfer Rate
- Avg. Transfer Lead Time
- Avg. Request-to-Assignment Time

### Visual principal
Una tabla de **Priority Exceptions** con:

`Severidad | Activo | Proyecto | Expected | Actual | Confianza | Acción | Responsable`

Esta tabla es más útil para decisión que una colección de gráficos decorativos.

---

# 5. Modelo canónico de datos

El modelo unificado debe preservar las fuentes originales. No convertir todo en una sola columna `status`.

## 5.1 Entidades

### Asset
- canonical_asset_id
- prisma_asset_id
- startrack_vehicle_id / remote_id
- name
- equipment_class
- company
- source_metadata

### Project
- canonical_project_id
- prisma_project_id
- project_name
- related_geofence_id
- mapping_type
- mapping_confidence

### Request
- request_id
- project_id
- requested_type
- requested_period_start
- requested_period_end
- request_status
- assigned_asset_id
- requester

### MovementTask
- task_id
- asset_id
- task_type
- task_status
- scheduled_date
- origin
- destination
- driver

### Geofence / Location
- geofence_id
- name
- latitude
- longitude
- margin
- current_asset_position, si está disponible
- geofence_match_result

### Maintenance
- asset_id
- maintenance_state
- service_date
- reason
- odometer
- hourmeter
- provider/mechanic cuando exista

### Interpretation
- operational_state
- explanation
- interpretation_confidence
- rule_ids
- evidence
- missing_evidence

### Alert
- alert_id
- severity
- title
- impact
- recommended_action
- responsible_role
- consulted_roles
- informed_roles

### SourceMetadata
- source_system
- source_record_id
- source_timestamp
- sync_timestamp
- raw_status

---

# 6. Autoridad por dominio

La integración no debe pretender que la base mediadora reemplaza los sistemas fuente.

| Dominio | Autoridad recomendada |
|---|---|
| Solicitud de maquinaria | Prisma |
| Proyecto / período requerido | Prisma |
| Asignación de maquinaria | Prisma |
| Disponibilidad administrativa del activo | Prisma |
| Tarea de traslado | Startrack |
| Destino/origen de tarea | Startrack |
| Posición GPS | Startrack |
| Geocerca | Startrack |
| Conductor/motorista de traslado | Startrack |
| Estado integrado | Derivado por Hub |
| Confianza / calidad | Derivado por Hub |
| RACI / acción sugerida | Regla de proceso validada por equipo/mentor |

---

# 7. Arquitectura propuesta

```text
PRISMA                         STARTRACK
  │                                │
  ▼                                ▼
Prisma Adapter               Startrack Adapter
  │                                │
  └──────────────┬─────────────────┘
                 ▼
       Normalization Layer
                 │
                 ▼
        Canonical Data Model
                 │
        ┌────────┴─────────┐
        ▼                  ▼
 Mapping/Quality      Rules Engine
        │                  │
        └────────┬─────────┘
                 ▼
        Interpretation Layer
                 │
      ┌──────────┼──────────┐
      ▼          ▼          ▼
   Alerts       KPIs      Audit/Trace
      │          │          │
      └──────────┼──────────┘
                 ▼
              Hub API
                 │
                 ▼
        Operations Dashboard
```

## 7.1 Principios técnicos

- API-first en diseño, aunque el MVP pueda ingerir exports/datos sandbox.
- Normalización antes de interpretación.
- Reglas determinísticas y explicables.
- No sobreescribir estados fuente.
- Trazabilidad de origen de cada campo.
- Eventual consistency, no asumir sincronía perfecta.
- Errores de integración deben degradar a “datos desactualizados/no disponibles”, no romper toda la UI.

---

# 8. Contrato API mínimo compartido

Los cuatro integrantes deben trabajar alrededor de este contrato.

## 8.1 Endpoints

- `GET /api/assets`
- `GET /api/assets/{asset_id}`
- `GET /api/alerts`
- `GET /api/kpis`
- `GET /api/mappings`
- `GET /api/health`

Opcionales:

- `GET /api/projects/{project_id}`
- `GET /api/rules`
- `GET /api/raci`

## 8.2 Ejemplo de Asset 360

```json
{
  "asset": {
    "id": "RE-02",
    "name": "Retroexcavadora",
    "class": "Retroexcavadora"
  },
  "expected": {
    "project_id": "PROY-005",
    "project_name": "Proyecto Épsilon",
    "request_status": "Aprobada",
    "asset_status": "Ocupada"
  },
  "actual": {
    "task_status": "Pendiente",
    "destination": "Proyecto Épsilon",
    "vehicle_status": "Normal",
    "geofence_status": "UNKNOWN"
  },
  "interpretation": {
    "state": "ATTENTION",
    "confidence": "HIGH",
    "score": 90,
    "summary": "Activo asignado; traslado aún pendiente.",
    "rules": ["R03"]
  },
  "quality": {
    "critical_data_completeness": 0.92,
    "human_review_required": false
  },
  "alerts": []
}
```

**Importante:** el ejemplo define estructura, no datos reales garantizados.

---

# 9. Arquitectura de información del frontend

## 9.1 Command Center

Debe mostrar:

- KPI Health Strip;
- conteo de `ALIGNED`, `ATTENTION`, `AT_RISK`, `HUMAN_REVIEW`;
- Priority Exceptions;
- resumen de calidad/confianza;
- acceso rápido a búsqueda de activos.

## 9.2 Fleet / Assets

- búsqueda por código/nombre;
- filtros por estado integrado, clase, proyecto, confianza;
- badge de estado Prisma;
- badge de estado Startrack;
- badge de interpretación del Hub.

## 9.3 Asset 360 — pantalla principal del demo

Orden recomendado:

1. Identidad del activo.
2. Estado integrado.
3. Expected vs Actual.
4. Explicación.
5. Confianza y datos faltantes.
6. Acción + Responsable.
7. Ubicación/geocerca.
8. Timeline si existe información temporal.
9. Provenance: qué dato vino de qué plataforma.

## 9.4 Exceptions Center

Filtros:

- severidad;
- tipo de excepción;
- responsable;
- confianza;
- proyecto;
- activo.

## 9.5 KPI Dashboard

Usar indicadores de integración, no copiar únicamente los contadores que Prisma ya posee.

---

# 10. Estrategia de mapeo

## 10.1 Campos principales del diccionario oficial

### Prisma

Maquinaria:
- Empresa
- No. de activo
- Nombre del equipo
- Clase de equipo
- Estado

Solicitudes:
- Proyecto
- Tipo
- Solicita
- Período
- Estado de solicitud
- Maquinaria

Mantenimiento:
- Estado de la maquinaria

### Startrack

Vehículos:
- Descripción
- Estado
- Tipo
- Año
- Color
- Marca
- Modelo
- Grupo
- Etiquetas
- Conductor
- ID remoto

Geocercas:
- geocerca_id
- Nombre
- Grupo
- Margen adicional
- Latitud
- Longitud

Tareas:
- tarea_id
- Título
- Descripción
- Tipo
- Estado
- Fecha programada
- Origen
- Destino
- Latitud
- Longitud
- Asignar

Mantenimiento:
- Vehículo
- Referencia
- Fecha de servicio
- Odómetro
- Hora
- Horómetro
- Motivo de reparación
- Proveedor
- Mecánico
- Tipo de servicio

## 10.2 Relaciones candidatas a validar

| Prisma | Startrack | Tipo inicial |
|---|---|---|
| Maquinaria.No. de activo | Vehículos.Descripción / ID remoto | DIRECT o CONTEXTUAL según sandbox |
| Maquinaria.Clase de equipo | Vehículos.Tipo | DIRECT/DERIVED |
| Solicitud.Proyecto | Tarea.Destino | CONTEXTUAL/DIRECT según nomenclatura |
| Solicitud.Proyecto | Geocerca.Nombre | CONTEXTUAL/DIRECT según nomenclatura |
| Solicitud.Maquinaria | Tarea título/vehículo relacionado | DERIVED/CONTEXTUAL |
| Solicitud.Período | Tarea.Fecha programada | no equivalencia 1:1; relación temporal |
| Maquinaria.Estado | Tarea.Estado | **NO mapear como equivalentes** |
| Maquinaria.Estado | Vehículo.Estado | relación semántica parcial, no asumir equivalencia |
| Operador/solicitante | Tarea.Asignar/Conductor | depende del rol; validar |

---

# 11. Lógica de Human Review

El componente humano no es un fallo del producto; es parte del diseño.

Enviar a `HUMAN_REVIEW` cuando:

- el activo no puede identificarse con suficiente confianza;
- proyecto y geocerca tienen relación solo por texto ambiguo;
- faltan campos críticos;
- timestamps entre fuentes son demasiado distantes;
- dos registros son plausibles para el mismo activo;
- una regla no distingue si existe retraso de actualización o conflicto real;
- el rol humano debe confirmar causa o intención.

La UI debe mostrar:

- por qué no pudo concluir;
- qué dato falta;
- quién debería validar;
- qué resultado cambiaría después de validación.

---

# 12. RACI — hipótesis inicial, no versión final

La fuente oficial exige RACI pero no asigna de forma definitiva cada responsabilidad. Usar esto como punto de partida para entrevista/mentoría.

Roles relevantes identificados en organigramas:

### Mantenimiento
- Gerente de Mantenimiento
- Planificador de Servicios de Mantenimiento
- Jefe de Mantenimiento Corporativo
- Jefes de Taller
- Personal técnico y operativo
- Controlador

### Maquinaria y Equipo / Logística
- Gerencia de Maquinaria y Equipo
- Jefe de Logística Maquinaria
- Jefe de Logística Transporte
- Supervisor de Campo
- Operadores
- Control de Servicios de Facturación
- Controlador

### Gerencia Técnica / Proyectos
- Gerencia Técnica
- Gerencia de Planificación y Control de Construcción
- Gerentes de Proyecto
- Superintendentes
- Residentes
- Estimaciones / Control de Costos

### Preguntas que la RACI debe responder

- ¿Quién crea la necesidad/solicitud?
- ¿Quién aprueba y asigna la maquinaria?
- ¿Quién programa/ejecuta el traslado?
- ¿Quién valida una indisponibilidad técnica?
- ¿Quién decide una reasignación?
- ¿Quién debe ser informado de un riesgo de atraso?
- ¿Quién cierra una alerta de geocerca?
- ¿Quién valida el regreso del activo a disponible?

---

# 13. Casos de uso que el MVP debe soportar

## Caso 1 — Solicitud + traslado
Mostrar una solicitud de Prisma, su activo y el movimiento relacionado en Startrack como una sola operación.

## Caso 2 — Estados diferentes pero compatibles
Prisma `Ocupada` + Startrack `Completada` no es inconsistencia automática.

Resultado esperado:
- explicación clara;
- etiqueta `ALIGNED` si el resto de evidencia es compatible;
- provenance visible.

## Caso 3 — Mantenimiento + traslado pendiente
Detectar riesgo cuando una maquinaria no operativa tiene una tarea de traslado pendiente.

Resultado esperado:
- `AT_RISK`;
- explicación;
- acción sugerida;
- dueño funcional;
- nivel de confianza.

## Caso 4 — Datos insuficientes
Crear al menos un test interno donde falte una relación crítica.

Resultado esperado:
- `HUMAN_REVIEW`;
- no inventar conclusión;
- mostrar dato faltante.

Este cuarto caso es parte del factor diferenciador, aunque no sea uno de los tres ejemplos principales del documento de casos.

---

# 14. Entregables y relación con el producto

| Entregable | Responsable primario | Evidencia en producto |
|---|---|---|
| Matriz de mapeo | Data Architect | Mapping Confidence + provenance |
| Matriz RACI | Process/Product | Action + Responsible |
| Prototipo navegable | Frontend + Backend | Command Center + Asset 360 |
| Diagrama de arquitectura | Backend/Data | Integration Layer + rules |
| Documento de decisiones técnicas | Data + Backend | autoridad por dominio + límites |
| Indicador operativo | Process + Backend + Frontend | KPI Dashboard |
| Presentación final | Process/Product + todos | narrativa integrada |

---

# 15. División del equipo

## Integrante 1 — Data & Architecture
Responsable de:
- diccionario;
- matriz de mapeo;
- modelo canónico;
- source authority;
- mapping confidence;
- contratos de datos.

## Integrante 2 — Backend & Integration
Responsable de:
- adapters/ingesta;
- API;
- rules engine;
- interpretation confidence;
- alert engine;
- KPI computation;
- trazabilidad técnica.

## Integrante 3 — Frontend & UX
Responsable de:
- Command Center;
- Fleet;
- Asset 360;
- Exceptions Center;
- KPI Dashboard;
- experiencia de demo.

## Integrante 4 — Process, Product & Pitch
Responsable de:
- AS-IS/TO-BE y lógica de negocio;
- RACI;
- Action + Responsible;
- definición semántica de KPIs;
- validación con mentores;
- documentación;
- pitch;
- QA contra rúbrica.

---

# 16. Contratos de trabajo entre integrantes

## Data → Backend
Entregar:
- esquema canónico;
- IDs canónicos;
- mapping table;
- tipos de relación;
- campos críticos;
- ejemplos válidos.

## Backend → Frontend
Entregar:
- endpoints estables;
- mocks JSON antes de terminar integración;
- enum de estados;
- enum de severidad;
- formato de alertas;
- formato de KPIs.

## Process → Backend
Entregar:
- reglas operativas validadas;
- matriz de acciones;
- criterios de severidad;
- RACI.

## Process → Frontend
Entregar:
- orden de información por pantalla;
- lenguaje de negocio;
- mensajes de explicación;
- prioridad de KPIs.

## Todos → Pitch
Cada integrante debe poder explicar:
1. qué problema resuelve su parte;
2. qué decisión de diseño tomó;
3. qué límite reconoce;
4. cómo aporta a negocio.

---

# 17. Orden de ejecución recomendado

## Antes de Checkpoint 1
Prioridad absoluta:

1. cerrar identidad de activos y mapeo base;
2. validar relación Proyecto ↔ Destino/Geocerca;
3. definir taxonomía de estado integrado;
4. definir RACI preliminar;
5. obtener un JSON Asset 360 funcional;
6. tener wireframe mínimo del Asset 360.

## Entre Checkpoint 1 y Checkpoint 2

1. completar reglas 1–8;
2. endpoints funcionales;
3. Asset 360 navegable;
4. Exceptions Center;
5. Tier A KPIs;
6. documentación de confianza/calidad;
7. arquitectura diagramada.

## Después de Checkpoint 2

1. hardening;
2. datos faltantes/errores;
3. consulta arbitraria de activos;
4. mejorar UX;
5. agregar Tier B solo si no pone en riesgo el MVP;
6. terminar entregables PDF/presentación;
7. ensayo de demo con preguntas difíciles.

---

# 18. Definition of Done del MVP

El MVP está listo cuando:

- se puede buscar un activo no hardcodeado;
- Asset 360 muestra datos de ambas fuentes;
- estados fuente se preservan por separado;
- el motor produce ALIGNED/ATTENTION/AT_RISK/HUMAN_REVIEW;
- al menos tres reglas están demostradas;
- existe al menos un caso de estados distintos interpretado correctamente;
- existe una alerta explicable;
- existe acción + responsable;
- se visualiza confianza/calidad;
- existen al menos OAR + Interpretation Coverage + Human Review Rate;
- la matriz de mapeo es coherente con lo que hace el código;
- la RACI es coherente con las acciones de la interfaz;
- el jurado puede pedir un activo y la navegación funciona;
- existe un fallback si un dato o fuente no está disponible.

---

# 19. Riesgos del proyecto y mitigación

## Riesgo: intentar mapear demasiado
**Mitigación:** marcar `NONE` o `CONTEXTUAL`; la honestidad del mapeo suma en la rúbrica.

## Riesgo: falso positivo por estados distintos
**Mitigación:** estados con dominio/objeto explícito + Rules Engine.

## Riesgo: falta de timestamps
**Mitigación:** Tier A KPIs primero; Tier B como condicional/roadmap.

## Riesgo: depender de una API inestable
**Mitigación:** adapters desacoplados y fixtures sintéticos del sandbox.

## Riesgo: frontend bloqueado por backend
**Mitigación:** Backend publica mocks JSON inmediatamente.

## Riesgo: matriz RACI no validada
**Mitigación:** Process/Product la lleva temprano a mentoría.

## Riesgo: demo funciona solo con RE-02
**Mitigación:** rutas y componentes dinámicos por asset_id.

---

# 20. Narrativa de pitch recomendada

### Problema
Prisma y Startrack son correctos en sus dominios, pero la coordinación humana debe interpretar ambos.

### Insight
La mayor dificultad no es “juntar datos”, sino **saber cuándo datos diferentes son compatibles, cuándo representan un riesgo y cuándo no hay evidencia suficiente para concluir**.

### Solución
Operations Intelligence Layer:

1. Expected vs Actual
2. Operational State Engine
3. Alert + Explanation
4. Action + Responsible
5. Confidence / Data Quality
6. Operational Alignment Rate
7. KPI Dashboard

### Diferenciador
El sistema reconoce sus límites y crea una cola explícita de `HUMAN_REVIEW` en lugar de inventar certeza.

### Impacto
- menos comparación manual;
- mejor trazabilidad;
- priorización de excepciones;
- identificación temprana de riesgo;
- base para tiempos muertos, disponibilidad y optimización futura.

### Cierre
No reemplazamos Prisma ni Startrack. Construimos la capa que les permite trabajar como una sola operación.

---

# 21. Base documental utilizada

- `Entropy Hack_Grupo ECON_Brief del Reto_Final.docx` — definición del reto, RF/RNF, entregables, rúbrica y demo.
- `Entropy Hack Grupo ECON Equipo 5 Goat Goating Goats.docx` — recursos asignados y guía del Challenge Kit.
- `Entropy Hack_Grupo ECON_Diagramas de Procesos_Final.docx` — AS-IS y TO-BE.
- `Entropy Hack_Grupo ECON_Casos de Uso_Final.docx` — tres escenarios de referencia.
- `Entropy Hack_Grupo ECON_Diccionario de Datos_Final.xlsx` — campos Prisma y Startrack.
- `Manual de Usuario — Nexus ECON v1.0.pdf` — comportamiento de maquinaria, solicitudes y bitácoras.
- `Organigramas.docx` — estructuras de Mantenimiento, Maquinaria/Equipo y Gerencia Técnica.
- `Entropy Hack_Grupo ECON_Accesos y Manuales_Final.docx` — acceso y referencias de manuales.

