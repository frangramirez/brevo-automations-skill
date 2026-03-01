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
    id: {workflowId},             // ID del workflow a clonar
    new_editor: true              // Siempre true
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
    workflow_id: {workflowId},         // ID del workflow
    trigger_point_type: "start_workflow",
    internal_action_id: 1,
    source: "contacts",
    event_name: "added_to_lists",
    filter_data: [{
      id: {listId},                    // ID de la lista de Brevo
      name: "Lead Magnet - {Servicio}"
    }],
    step_id: "__trigger__1"            // Siempre este valor
  })
})
```

**Response exitosa:** workflow se actualiza, la UI refleja el cambio al recargar.

---

### PUT /v1/workflow/{id}/metadata

Renombra un workflow.

```javascript
fetch(`https://workflow-apis.brevo.com/v1/workflow/${workflowId}/metadata`, {
  method: 'PUT',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    workflowId: "{workflowId}",        // String, no numero
    workflow_name: "Lead Magnet - {Servicio}",
    new_editor: true
  })
})
```

---

### GET /v1/workflow/{id}

Obtiene la estructura completa de una automatizacion.

```javascript
fetch(`https://workflow-apis.brevo.com/v1/workflow/${workflowId}`, {
  method: 'GET',
  credentials: 'include'
}).then(r => r.json())
```

**Response:**
```json
{
  "id": 1,
  "name": "Mi Automatizacion",
  "status": "inactive",
  "triggers": [
    {
      "trigger_point_type": "start_workflow",
      "event_name": "added_to_lists",
      "filter_data": [{"id": 1, "name": "Mi Lista"}],
      "is_complete": true
    }
  ],
  "actions": {
    "2": { "id": 2, "next": 3, "prev": 0, "type": "send_email", "..." : "..." },
    "3": { "id": 3, "next": 6, "prev": 2, "type": "add_delay", "..." : "..." }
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
fetch(`https://workflow-apis.brevo.com/v1/workflow/${workflowId}/step`, {
  method: 'POST',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    type: "add_delay",          // REQUERIDO: "send_email" | "add_delay"
    prev: 3,                    // Step ID anterior
    next: 6,                    // Step ID siguiente
    workflowId: {workflowId},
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
  workflowId: {workflowId},
  internal_action_id: 1,
  source: "messaging",
  is_condition: false,
  send_email: {
    template_id: {templateId},   // ID del SMTP template (ver seccion "Templates de Email")
    subject: "Subject del email",
    from_name: "{sender_name}",
    from_email: "{senderId}",    // SENDER ID (no email string!) — ver seccion "Sender IDs"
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
fetch(`https://workflow-apis.brevo.com/v1/workflow/${workflowId}/step`, {
  method: 'PUT',
  credentials: 'include',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    step_id: 5,                 // REQUERIDO: ID del step a actualizar
    step_name: "send_email",    // Tipo del step (NO nombre display!)
    step_type: "",
    send_email: {
      template_id: {templateId},
      subject: "Tu subject de email aqui",
      from_name: "{sender_name}",
      from_email: "{senderId}",
      preview_text: "",
      utm_campaign: "",
      custom_reply_address: "",
      event_data: "email_no_variables",
      thumbnailUrl: "https://...",
      template_name: "Automatizacion_step_#5"
    },
    workflowId: {workflowId},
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
  workflowId: {workflowId},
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

## Sender IDs

El campo `from_email` usa **Sender IDs** (numeros), no direcciones de email.

<!-- Mapea tus propios Sender IDs desde la UI de Brevo:
     Abrir el editor de email > dropdown de remitente > inspeccionar el valor del select.
     Cada sender verificado en tu cuenta tiene un ID numerico unico. -->

| ID | Email | Nombre |
|----|-------|--------|
| `{id}` | `tu-email@tudominio.com` | `{sender_name}` |
| `{id}` | `otro-email@tudominio.com` | `{otro_nombre}` |

**Como descubrir tus Sender IDs:** Abrir el editor de un email en Brevo > dropdown de remitente > inspeccionar el valor del `<option>` seleccionado. Cada sender verificado tiene un ID numerico unico.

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
var wf = await fetch(`https://workflow-apis.brevo.com/v1/workflow/${workflowId}`, {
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
var final = await fetch(`https://workflow-apis.brevo.com/v1/workflow/${workflowId}`, {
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

<!-- Para obtener tus template IDs:
     1. Hacer GET /v1/workflow/{workflowId} de un workflow existente
     2. Cada step de tipo "send_email" contiene el campo send_email.template_id
     3. Tambien podes ver los templates SMTP en Brevo > Campaigns > Templates -->

Los template IDs son especificos de cada cuenta de Brevo. Usa GET sobre un workflow existente para descubrir los IDs de tus templates, o revisalos en la seccion Campaigns > Templates de la UI.

---

## Listas de Brevo

Las listas se usan como trigger de los workflows (evento "added_to_lists"). Cada lista tiene un ID numerico.

<!-- Para descubrir tus listas:
     - UI: Brevo > Contacts > Lists
     - API publica: GET https://api.brevo.com/v3/contacts/lists
     - Tambien aparecen en el GET de un workflow existente (filter_data del trigger) -->

Para crear nuevas listas via API publica:
```bash
curl -X POST "https://api.brevo.com/v3/contacts/lists" \
  -H "api-key: $BREVO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Lead Magnet - {Servicio}", "folderId": {folderId}}'
```

Para listar las listas existentes:
```bash
curl -X GET "https://api.brevo.com/v3/contacts/lists?limit=50&offset=0" \
  -H "api-key: $BREVO_API_KEY"
```

---

## Notas

- Esta API **no esta documentada** por Brevo. Fue descubierta via ingenieria inversa del editor de automatizaciones (marzo 2026)
- La autenticacion es via cookies de sesion del dominio brevo.com
- Siempre verificar con GET despues de hacer cambios
- El editor UI puede no reflejar cambios hechos via API hasta recargar la pagina
- `internal_action_id`: 1 para emails, 2 para delays/condiciones
- **DELETE no funciona**: `DELETE /v1/workflow/{id}` devuelve 400 "No record found". Usar la UI para eliminar workflows.
