# Brevo Automations — API Interna (no documentada)

## Uso

```
/brevo-automations
```

Gestionar automatizaciones de Brevo (crear, editar, agregar steps) via API interna no documentada. La API publica de Brevo **no tiene endpoints** para automatizaciones — esta skill usa la API interna del editor.

---

## Prerequisitos

- Pestaña de Chrome abierta en `app.brevo.com` con sesion activa
- MCP `claude-in-chrome` habilitado
- Las llamadas se hacen desde el contexto de la pagina via `javascript_tool` usando `credentials: 'include'` para auth via cookies

---

## API Base

```
https://workflow-apis.brevo.com/v1/workflow/{workflowId}
```

---

## Endpoints

### POST /v1/workflow/cloneScenario

Duplica un workflow completo (trigger + todos los steps). Crea nuevas copias de los templates SMTP.

```javascript
fetch('https://workflow-apis.brevo.com/v1/workflow/cloneScenario', {
  method: 'POST',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    id: 37,                    // ID del workflow a clonar
    new_editor: true           // Siempre true
  })
})
```

**Response:** La pagina se recarga mostrando la lista con el nuevo workflow "[COPY]Nombre #ID".
El nuevo workflow hereda:
- Todos los steps (emails + delays) con la misma estructura
- El trigger (misma lista) — hay que cambiarlo despues
- Nuevos template IDs (Brevo crea copias de los SMTP templates)
- Steps incompletos (`is_complete: false`) se copian tal cual
- Estado `inactive`

**Workflow tipico post-clone:**
1. Clonar con POST /cloneScenario
2. Obtener el nuevo ID con GET (buscar el mas reciente)
3. Renombrar con PUT /metadata
4. Cambiar trigger con PUT /update/trigger
5. Actualizar emails con PUT /step

---

### PUT /v1/workflow/update/trigger

Cambia el trigger (lista, evento) de un workflow.

```javascript
fetch('https://workflow-apis.brevo.com/v1/workflow/update/trigger', {
  method: 'PUT',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    trigger_point_id: 1,
    workflow_id: 40,               // ID del workflow
    trigger_point_type: "start_workflow",
    internal_action_id: 1,
    source: "contacts",
    event_name: "added_to_lists",
    filter_data: [{
      id: 148,                     // ID de la nueva lista
      name: "Lead Magnet - Responsable Inscripto"
    }],
    step_id: "__trigger__1"        // Siempre este valor
  })
})
```

**Response exitosa:** workflow se actualiza, la UI refleja el cambio al recargar.

---

### PUT /v1/workflow/{id}/metadata

Renombra un workflow.

```javascript
fetch('https://workflow-apis.brevo.com/v1/workflow/40/metadata', {
  method: 'PUT',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    workflowId: "40",              // String, no numero
    workflow_name: "Lead Magnet - Responsable Inscripto",
    new_editor: true
  })
})
```

---

### GET /v1/workflow/{id}

Obtiene la estructura completa de una automatizacion.

```javascript
fetch('https://workflow-apis.brevo.com/v1/workflow/37', {
  method: 'GET',
  credentials: 'include'
}).then(r => r.json())
```

**Response:**
```json
{
  "id": 37,
  "name": "Automatización #37",
  "status": "inactive",
  "triggers": [
    {
      "trigger_point_type": "start_workflow",
      "event_name": "added_to_lists",
      "filter_data": [{"id": 147, "name": "Lead Magnet - Monotributo"}],
      "is_complete": true
    }
  ],
  "actions": {
    "2": { "id": 2, "next": 3, "prev": 0, "type": "send_email", ... },
    "3": { "id": 3, "next": 6, "prev": 2, "type": "add_delay", ... }
  }
}
```

**Estructura de actions:** Objeto (no array), keys = step IDs. Cada step tiene:
- `id`: ID del step
- `next`: ID del siguiente step (0 = exit)
- `prev`: ID del step anterior (0 = trigger)
- `type`: "send_email" | "add_delay" | otros
- `is_complete`: boolean
- `send_email`: config de email (si type = send_email)
- `add_delay`: config de delay (si type = add_delay)

---

### POST /v1/workflow/{id}/step

Crea un nuevo step e inserta en la cadena. Brevo re-linkea `prev/next` automaticamente.

```javascript
fetch('https://workflow-apis.brevo.com/v1/workflow/37/step', {
  method: 'POST',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    type: "add_delay",          // REQUERIDO: "send_email" | "add_delay"
    prev: 3,                    // Step ID anterior
    next: 6,                    // Step ID siguiente
    workflowId: 37,
    internal_action_id: 2,      // 1 para emails, 2 para delays
    source: "",                 // "" para delays, "messaging" para emails
    is_condition: true,         // true para delays, false para emails
    // Config segun tipo:
    add_delay: {
      wait_for: [{delay: "21", unit: "Days"}],
      delay_in_seconds: 1814400
    }
  })
})
```

**Response exitosa:**
```json
{"status": true, "step_id": 7}
```

**Para crear un step de email:**
```javascript
{
  type: "send_email",
  prev: 3,
  next: 8,
  workflowId: 37,
  internal_action_id: 1,
  source: "messaging",
  is_condition: false,
  send_email: {
    template_id: 211,         // ID del SMTP template
    subject: "Subject del email",
    from_name: "Francisco de Contablix",
    from_email: "10",         // SENDER ID (no email string!)
    preview_text: "",
    event_data: "email_no_variables",
    template_name: "nombre-referencia"
  }
}
```

**IMPORTANTE:** El POST crea el step pero puede quedar `is_complete: false` para emails. Hacer un PUT despues para completar la config.

---

### PUT /v1/workflow/{id}/step

Actualiza un step existente (config de email, delay, sender, etc).

```javascript
fetch('https://workflow-apis.brevo.com/v1/workflow/37/step', {
  method: 'PUT',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    step_id: 5,                 // REQUERIDO: ID del step a actualizar
    step_name: "send_email",    // Tipo del step (NO nombre display!)
    step_type: "",
    send_email: {
      template_id: 217,
      subject: "25% de descuento en tu monotributo por 3 meses",
      from_name: "Francisco de Contablix",
      from_email: "10",
      preview_text: "",
      utm_campaign: "",
      custom_reply_address: "",
      event_data: "email_no_variables",
      thumbnailUrl: "https://...",
      template_name: "Automatización #37_step_#5"
    },
    workflowId: 37,
    internal_action_id: 1,
    source: "messaging"
  })
})
```

**Para actualizar un delay:**
```javascript
{
  step_id: 8,
  step_name: "add_delay",     // Tipo del step
  step_type: "",
  add_delay: {
    wait_for: [{delay: "28", unit: "Days"}],
    delay_in_seconds: 2419200
  },
  workflowId: 37,
  internal_action_id: 2,
  source: "",
  is_condition: true
}
```

**Response exitosa:**
```json
{"status": true}
```

---

## Sender IDs (Contablix)

El campo `from_email` usa **Sender IDs**, no direcciones de email.

| ID | Email | Nombre |
|----|-------|--------|
| 10 | hola@contablix.ar | Francisco de Contablix |
| 2  | info@contablix.ar | Contablix / Estudio Online |

Para descubrir mas sender IDs: abrir el dropdown de remitente en el editor UI y mapear.

---

## Delay: Unidades y Conversion

| Unidad | Campo `unit` | Ejemplo 21 dias |
|--------|-------------|-----------------|
| Dias   | "Days"      | `{delay: "21", unit: "Days"}`, `delay_in_seconds: 1814400` |
| Horas  | "Hours"     | `{delay: "24", unit: "Hours"}`, `delay_in_seconds: 86400` |
| Minutos| "Minutes"   | `{delay: "30", unit: "Minutes"}`, `delay_in_seconds: 1800` |

Formula: `delay_in_seconds = delay_value * factor` (Days=86400, Hours=3600, Minutes=60)

---

## Errores Comunes

| Error | Causa | Solucion |
|-------|-------|----------|
| `Type is required and it cannot be empty` | Falta campo `type` | Agregar `type: "send_email"` o `type: "add_delay"` |
| `Invalid Next and Previous ID` | Campos `prev_step_id`/`next_step_id` | Usar `prev` y `next` (sin _step_id) |
| `Invalid step name.` | `step_name` con nombre display | Usar el tipo: `"send_email"` o `"add_delay"` |
| `is_complete: false` despues de POST | POST no guarda config de email | Hacer PUT con los datos completos |

---

## Workflow Tipico: Crear Automatizacion Completa

### Paso 1: Interceptar la sesion

```javascript
// Desde javascript_tool en una pestaña de Brevo
// Las cookies de sesion se envian automaticamente con credentials: 'include'
```

### Paso 2: Obtener estado actual

```javascript
var wf = await fetch('https://workflow-apis.brevo.com/v1/workflow/{ID}', {
  credentials: 'include'
}).then(r => r.json());
```

### Paso 3: Crear steps (orden importa!)

Crear de "adentro hacia afuera" — los steps intermedios primero, porque POST requiere `prev` y `next` existentes.

```
// Si la cadena actual es: A → B → EXIT
// Y quiero: A → NEW1 → NEW2 → B → EXIT
//
// 1. POST NEW2 con prev=A, next=B  → Cadena: A → NEW2 → B → EXIT
// 2. POST NEW1 con prev=A, next=NEW2 → Cadena: A → NEW1 → NEW2 → B → EXIT
```

### Paso 4: Configurar emails via PUT

```javascript
// Despues de POST, hacer PUT para cada email step con los datos completos
```

### Paso 5: Verificar

```javascript
var final = await fetch('https://workflow-apis.brevo.com/v1/workflow/{ID}', {
  credentials: 'include'
}).then(r => r.json());
// Recorrer cadena: empezar en step con prev=0, seguir .next hasta next=0
```

---

## Templates de Email

Los emails de automatizacion usan templates SMTP de Brevo. Al crear un step de email:
- Podes referenciar un template SMTP existente directamente con `template_id`
- Si lo haces desde la UI, Brevo crea una **copia** del template (nuevo ID)
- Desde la API, podes apuntar al template original sin crear copia

### Templates SMTP relevantes (Lead Magnet Monotributo)

| Template ID | Nombre | Email |
|-------------|--------|-------|
| 210 | lead-mono-bienvenida | Email 1 |
| 211 | lead-mono-contenido-cruzado | Email 2 |
| 212 | lead-mono-historia | Email 3 |
| 213 | lead-mono-cupon | Email 4 |
| 215 | Copia de #210 (automatizacion) | Email 1 en workflow |
| 216 | Copia de #212 (automatizacion) | Email 3 en workflow |
| 217 | Copia de #213 (automatizacion) | Email 4 en workflow |

---

## Listas de Brevo (Lead Magnets)

| Servicio | Lista ID | Nombre |
|----------|----------|--------|
| monotributo | 147 | Lead Magnet - Monotributo |
| responsable-inscripto | 148 | Lead Magnet - Responsable Inscripto |
| ecommerce | 149 | Lead Magnet - E-commerce |
| ingresos-brutos | 150 | Lead Magnet - Ingresos Brutos |
| convenio-multilateral | 151 | Lead Magnet - Convenio Multilateral |
| cripto | 152 | Lead Magnet - Cripto |
| economia-conocimiento | 153 | Lead Magnet - Economia del Conocimiento |
| sociedades | 154 | Lead Magnet - Sociedades |

Para crear nuevas listas via API publica:
```bash
curl -X POST "https://api.brevo.com/v3/contacts/lists" \
  -H "api-key: $BREVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Lead Magnet - [Servicio]", "folderId": 1}'
```
(folderId 1 = carpeta "Suscripciones")

---

## Notas

- Esta API **no esta documentada** por Brevo. Fue descubierta via ingenieria inversa del editor de automatizaciones (marzo 2026)
- La autenticacion es via cookies de sesion del dominio brevo.com
- Siempre verificar con GET despues de hacer cambios
- El editor UI puede no reflejar cambios hechos via API hasta recargar la pagina
- `internal_action_id`: 1 para emails, 2 para delays/condiciones
- **DELETE no funciona**: `DELETE /v1/workflow/{id}` devuelve 400 "No record found". Usar la UI para eliminar workflows.
