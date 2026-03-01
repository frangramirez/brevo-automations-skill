# Brevo Automations Skill

Claude Code skill para gestionar automatizaciones de Brevo (workflows) via su API interna no documentada.

## Por que existe esto

La API publica de Brevo (`api.brevo.com/v3`) **no expone endpoints para automatizaciones/workflows**. No podes crear, editar ni configurar workflows programaticamente con la API oficial.

Esta skill usa la API interna del editor de automatizaciones (`workflow-apis.brevo.com`), descubierta via ingenieria inversa del frontend de Brevo (marzo 2026). Permite:

- Clonar workflows existentes
- Crear y configurar steps (emails, delays)
- Cambiar triggers (listas, eventos)
- Renombrar workflows
- Leer la estructura completa de un workflow

## Requisitos

1. **Claude Code** con soporte para skills
2. **MCP `claude-in-chrome`** — la skill ejecuta `fetch()` desde el contexto del browser para autenticarse via cookies de sesion
3. **Sesion activa en Brevo** — una pestaña abierta en `app.brevo.com` con login activo

## Instalacion

Agregar como skill de Claude Code. La skill se invoca con:

```
/brevo-automations
```

### Opcion 1: Desde GitHub

```bash
claude skill add --from github frangramirez/brevo-automations-skill
```

### Opcion 2: Manual

1. Clonar este repo
2. Copiar `SKILL.md` a tu directorio de skills de Claude Code
3. La skill se activa automaticamente al usar `/brevo-automations`

## Como funciona

La autenticacion se hace via cookies de sesion del dominio `brevo.com`. La skill usa `javascript_tool` del MCP `claude-in-chrome` para ejecutar `fetch()` con `credentials: 'include'` desde una pestaña abierta en Brevo. No necesitas API keys ni tokens adicionales.

## Documentacion

Toda la documentacion tecnica de la API (endpoints, parametros, errores, ejemplos) esta en [`SKILL.md`](./SKILL.md).

## Disclaimer

> **API no documentada.** Los endpoints usados por esta skill son internos de Brevo y no estan documentados oficialmente. Pueden cambiar sin aviso. Usa bajo tu responsabilidad.
>
> Esta skill fue creada por ingenieria inversa del editor de automatizaciones de Brevo. No esta afiliada ni respaldada por Brevo/Sendinblue.

## Licencia

MIT
