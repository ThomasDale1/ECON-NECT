# Rol 3 — Frontend & UX Lead

## Misión

Hacer que la integración sea **comprensible y accionable en segundos** para usuarios operativos y para el jurado.

No construir una interfaz que simplemente exponga todos los campos. Tu prioridad es traducir:

**datos → interpretación → prioridad → acción**

La rúbrica valora explícitamente que el prototipo esté pensado para quien lo usaría de verdad, no solo para mostrar datos.

---

# 1. Principio UX central

En cada pantalla debe distinguirse visualmente:

1. **Fuente** — qué dice Prisma y qué dice Startrack.
2. **Interpretación** — qué concluye el Hub.
3. **Confianza** — qué tan defendible es la conclusión.
4. **Acción** — qué debe pasar después.

Nunca ocultar los estados originales detrás del estado integrado.

---

# 2. Pantallas obligatorias

## 2.1 Command Center

### Objetivo
Responder: “¿Qué requiere atención ahora?”

### Componentes

#### KPI strip
- Operational Alignment Rate
- Interpretation Coverage
- Human Review Rate
- Operations at Risk

#### Health distribution
- ALIGNED
- ATTENTION
- AT_RISK
- HUMAN_REVIEW

#### Priority Exceptions
Tabla:

`Severity | Asset | Project | Expected | Actual | Confidence | Owner | Action`

#### Search
Buscador universal de maquinaria.

### Criterio de aceptación
El usuario llega y sabe inmediatamente qué operaciones están en riesgo.

---

## 2.2 Fleet / Assets

### Objetivo
Permitir que el jurado seleccione cualquier activo.

### Tabla recomendada

- código;
- nombre;
- clase;
- proyecto;
- Prisma status;
- Startrack status/task;
- Hub state;
- confidence;
- alerts.

### Filtros

- Hub state;
- project;
- equipment class;
- confidence;
- source completeness.

**No hardcodear RE-02.**

---

## 2.3 Asset 360 — pantalla principal

Este es el corazón del demo.

### Header

- código/activo;
- clase;
- proyecto;
- integrated state;
- confidence badge.

### Bloque 1 — Executive interpretation

Ejemplo:

> **AT_RISK — El traslado puede incumplirse**  
> Prisma reporta mantenimiento correctivo mientras Startrack mantiene un traslado pendiente. La combinación requiere validar disponibilidad antes de movilizar el equipo.

Debe verse primero, antes de los campos crudos.

### Bloque 2 — Expected vs Actual

Dos columnas claras.

#### Expected — Prisma
- request;
- project;
- period;
- assigned asset;
- request status;
- asset status.

#### Actual — Startrack
- vehicle;
- vehicle status;
- task;
- task status;
- destination;
- geofence/location;
- driver.

### Bloque 3 — Why / Evidence

Lista de reglas/evidencias:

- ✓ identidad de activo confirmada
- ✓ proyecto y destino compatibles
- ! traslado pendiente
- ! mantenimiento activo

### Bloque 4 — Confidence / Data Quality

Mostrar:

- confidence level;
- mapping type;
- critical completeness;
- missing fields;
- Human Review si aplica.

### Bloque 5 — Action + Responsible

- recommended action;
- Responsible;
- Approver;
- Consulted;
- Informed.

### Bloque 6 — Map

Solo si los datos de posición/geocerca están disponibles.

- activo;
- geocerca esperada;
- estado dentro/fuera;
- destination.

### Bloque 7 — Timeline

Solo si existen timestamps suficientes.

---

## 2.4 Exceptions Center

### Objetivo
Gestionar por excepción, no por navegación de tablas.

### Cards/rows

Cada excepción:

- severity;
- title;
- asset;
- project;
- explanation;
- confidence;
- owner;
- suggested action.

### Filtros

- AT_RISK / ATTENTION / HUMAN_REVIEW;
- maintenance;
- geofence;
- missing data;
- project mismatch;
- owner.

---

## 2.5 KPI Dashboard

No duplicar únicamente los contadores existentes de Prisma.

### Tier A
Mostrar:

- OAR;
- Interpretation Coverage;
- Human Review Rate;
- Operations at Risk;
- Critical Data Completeness;
- High-confidence Mapping Rate;
- Maintenance Conflict Rate.

### Tier B
Mostrar solo si backend entrega datos válidos:

- tiempo fuera de geocerca;
- on-time transfer;
- transfer lead time;
- request-to-assignment time.

Si un KPI no se puede calcular:

> “No disponible — el sandbox no expone el timestamp requerido.”

Eso es mejor que inventar un valor.

---

# 3. Semántica visual

Definir un sistema estable:

- `ALIGNED` — éxito/operación normal.
- `ATTENTION` — advertencia.
- `AT_RISK` — crítico.
- `HUMAN_REVIEW` — neutral/indeterminado, no rojo.

La diferencia entre AT_RISK y HUMAN_REVIEW es fundamental:

- AT_RISK = hay evidencia de riesgo.
- HUMAN_REVIEW = no hay evidencia suficiente para decidir.

No convertir incertidumbre en alarma.

---

# 4. Componentes reutilizables

Crear desde el inicio:

- `IntegratedStateBadge`
- `SourceBadge`
- `ConfidenceBadge`
- `ExpectedActualComparison`
- `ExplanationCard`
- `ActionOwnerCard`
- `DataQualityCard`
- `KpiCard`
- `ExceptionRow`
- `ProvenanceTooltip`
- `AssetSearch`

Esto facilita que cualquier activo use la misma UI.

---

# 5. Contrato API que debes consumir

Esperar:

### `/api/assets`
Lista para búsqueda.

### `/api/assets/{id}`
Objeto completo con:

- asset;
- expected;
- actual;
- interpretation;
- quality;
- alerts.

### `/api/alerts`
Lista de excepciones.

### `/api/kpis`
Métricas.

Backend debe darte mocks. No esperar a la integración real.

---

# 6. Estados UX que debes diseñar

No solo “loading” y “success”.

## Loading
Skeleton o indicador simple.

## Partial data
Una fuente responde y otra no.

Mostrar:

> Datos Prisma disponibles. Startrack no disponible; interpretación suspendida.

## Stale data
Si backend marca freshness problemática.

## Human Review
Mostrar por qué no existe conclusión.

## No mapping
Campo exclusivo sin equivalente.

## Empty alerts
Mensaje:

> No hay excepciones operativas detectadas con la evidencia disponible.

---

# 7. Demo flow recomendado

## Paso 1
Command Center: “No buscamos todos los datos; priorizamos excepciones.”

## Paso 2
Buscar activo solicitado por jurado.

## Paso 3
Asset 360.

## Paso 4
Mostrar Expected vs Actual.

## Paso 5
Mostrar explicación y confidence.

## Paso 6
Mostrar acción + responsable.

## Paso 7
Regresar a KPI Dashboard para impacto agregado.

Objetivo: que el jurado entienda el diferenciador sin explicación larga.

---

# 8. Caso visual clave: estados distintos pero correctos

Debe existir una pantalla que muestre simultáneamente:

- Prisma: `Ocupada`
- Startrack tarea: `Completada`
- Hub: `ALIGNED`

Explicación visible:

> “No existe conflicto. Prisma describe la disponibilidad del recurso y Startrack describe el estado de la tarea de traslado.”

Esto cubre directamente un caso del reto.

---

# 9. Caso visual clave: Human Review

Crear un ejemplo donde:

- la identidad o proyecto tenga mapping contextual bajo;
- falte un campo crítico.

Mostrar:

**HUMAN_REVIEW — No hay evidencia suficiente para confirmar la operación.**

Y debajo:

- dato faltante;
- relación dudosa;
- responsable de revisión.

Este es uno de los mayores diferenciadores del equipo.

---

# 10. KPI visual hierarchy

No hacer 12 gráficas a la vez.

Prioridad visual:

### Nivel 1
OAR + Interpretation Coverage + Human Review Rate + At Risk.

### Nivel 2
Priority Exceptions.

### Nivel 3
Quality breakdown.

### Nivel 4
KPIs logísticos/históricos si existen.

---

# 11. Texto y lenguaje

Evitar lenguaje técnico cuando haya equivalente operacional.

No:

> `rule_id R02 triggered because source status mismatch`

Sí:

> “El traslado sigue pendiente, pero el equipo está en mantenimiento correctivo. Validar disponibilidad antes de movilizarlo.”

Mantener un botón o tooltip “Ver evidencia técnica” para jueces técnicos.

---

# 12. Handoff desde Data

Necesitas:

- labels de mapping type;
- source field names;
- confidence;
- missing fields;
- canonical IDs.

No inventes relaciones desde frontend.

---

# 13. Handoff desde Process/Product

Necesitas:

- wording final de acciones;
- RACI;
- severidad;
- nombres de KPIs;
- lenguaje de negocio.

---

# 14. Definition of Done

- Command Center navegable;
- búsqueda funciona con múltiples activos;
- Asset 360 soporta arbitrary asset;
- states fuente + Hub visibles por separado;
- Expected vs Actual entendible;
- Explanation visible;
- Confidence/Data Quality visible;
- Human Review visible;
- Action + Responsible visible;
- KPI Dashboard funcional;
- partial source failure tiene UX;
- demo se puede ejecutar en menos de 5 minutos.

---

# 15. Errores a evitar

- UI centrada solo en números totales;
- esconder datos fuente;
- usar rojo para incertidumbre;
- mostrar confidence sin explicación;
- crear mapa como feature principal y olvidar reglas;
- demasiadas gráficas;
- hardcodear caso de demo;
- esperar al backend antes de desarrollar.

---

# 16. Base documental

Prioridad:

- Brief — RF-04, RF-05, rúbrica de UX/prototipo y demo en vivo.
- Casos de Uso — contenido de explicaciones.
- Diagramas TO-BE — ubicación, disponibilidad, alertas, mantenimiento.
- Manual Nexus — estructura familiar de maquinaria/solicitudes.

