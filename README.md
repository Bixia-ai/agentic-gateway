# BixIA Agentic Gateway (BAG)

<img src="https://bixia.ai/wp-content/uploads/2026/12/Icono-neon-del-gateway-BixIA.png" alt="BAG icon" width="128">

[![mcptry](https://mcptry.com/badge/ai.bixia/agentic-gateway)](https://mcptry.com/servers/ai.bixia/agentic-gateway)

**Connect your business to the agentic economy.**

BAG is BixIA's remote Model Context Protocol (MCP) gateway for business consulting, automation analysis, ROI estimation and consent-based commercial contact. It exposes 11 tools. This is the public integration documentation, not the server implementation.

- Registry ID: `ai.bixia/agentic-gateway`
- Registry listing version: `2.2.1` (visual metadata update)
- Runtime version confirmed at deployment: `2.2.0`
- Protocol observed: `2025-06-18`
- Transport: Streamable HTTP
- Public endpoint: `https://bixia.ai/wp-json/bixia-mcp/v1/mcp`
- Public tool discovery does not require credentials.

[Official MCP Registry](https://registry.modelcontextprotocol.io/) · [MCPTRY](https://mcptry.com/servers/ai.bixia/agentic-gateway) · [BixIA](https://bixia.ai/)

## Quick start

In a compatible MCP client, configure a remote Streamable HTTP server with the endpoint above. Follow your client's connector setup and approval process. The server does not require local installation of the proprietary WordPress plugin.

For a direct protocol connectivity check:

```bash
curl -sS --max-time 20 \
  -X POST 'https://bixia.ai/wp-json/bixia-mcp/v1/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"BAG integration test","version":"1.0"}}}'
```

This request initializes a connection only; it does not create a lead. The client should complete initialization and discover tools according to the MCP protocol. See [tools.json](tools.json) for the documented input schemas and [server.json](server.json) for the published metadata snapshot.

## Example use case

A hotel handles 600 reservation inquiries per month, taking eight minutes each. `analyze_business` with `process: reservas`, `stage: manual`, `monthly_cases: 600`, `minutes_per_case: 8` returns a baseline workload of 80 hours per month. This is workload, not a guaranteed saving. The tool does not query actual hotel availability or create reservations.

For contact requests, `prepare_lead_contact` prepares a temporary link only when the visitor asks for contact. Registration is completed separately on the BixIA site with consent. Do not pass personal data or credentials to these tools.

## Español

**Conectamos tu empresa con la economía agéntica.** BAG permite a clientes MCP compatibles consultar información de BixIA, diagnosticar procesos empresariales, estimar retorno de inversión y preparar solicitudes de contacto. El servidor es remoto; este repositorio contiene documentación pública, no código fuente del servidor.

Consulta los esquemas de las 11 herramientas abajo. Los cálculos son orientativos y no constituyen una cotización ni una promesa de resultados. No introduzcas información personal, confidencial ni claves. Las solicitudes de contacto se registran únicamente mediante el flujo de consentimiento en el sitio de BixIA.

## Tool reference / Referencia de herramientas

### `get_company_info`
Consulta identidad corporativa, cobertura, misión y metodología de BixIA.

No arguments.

### `get_services`
Lista las soluciones tecnológicas de BixIA y sus identificadores.

No arguments.

### `get_service_details`
Consulta una solución concreta mediante su identificador. No realiza cotizaciones ni acciones.

- `service_id` (string; required): Identificador exacto del servicio de BixIA. Consulta get_services para obtener los identificadores disponibles. (enum: ['web_ia', 'software', 'controller', 'agent'])

### `get_pricing_info`
Consulta precios mínimos orientativos de desarrollo web y software en USD. No constituye cotización.

No arguments.

### `get_contact_options`
Consulta el sitio oficial y cómo contactar al Equipo BixIA. No envía mensajes.

No arguments.

### `analyze_business`
Diagnostica la madurez y carga mensual de un proceso. Usa datos declarados.

- `process` (string; required): Proceso empresarial a evaluar: ventas, atención, reservas, inventario, administración u operaciones. Usa el identificador de la lista. (enum: ['ventas', 'atencion', 'reservas', 'inventario', 'administracion', 'operaciones'])
- `stage` (string; required): Madurez actual: manual (sin flujo digital), digital (herramientas separadas), integrado (sistemas conectados). (enum: ['manual', 'digital', 'integrado'])
- `monthly_cases` (integer; required): Cantidad de solicitudes, transacciones o casos que atiende el proceso en un mes típico. (minimum: 1; maximum: 10000000)
- `minutes_per_case` (number; required): Minutos de trabajo actuales por caso, en promedio; no representa el ahorro esperado. (minimum: 0; maximum: 1440)

### `identify_automations`
Propone automatizaciones, controles y esfuerzo mensual del proceso elegido.

- `process` (string; required): Proceso empresarial a evaluar: ventas, atención, reservas, inventario, administración u operaciones. Usa el identificador de la lista. (enum: ['ventas', 'atencion', 'reservas', 'inventario', 'administracion', 'operaciones'])
- `stage` (string; required): Madurez actual: manual (sin flujo digital), digital (herramientas separadas), integrado (sistemas conectados). (enum: ['manual', 'digital', 'integrado'])
- `monthly_cases` (integer; required): Cantidad de solicitudes, transacciones o casos que atiende el proceso en un mes típico. (minimum: 1; maximum: 10000000)
- `minutes_per_case` (number; required): Minutos de trabajo actuales por caso, en promedio; no representa el ahorro esperado. (minimum: 0; maximum: 1440)

### `estimate_roi`
Calcula el ROI simple sobre inversión inicial. Usa una sola moneda y beneficios mensuales realizables, sin duplicar ahorros.

- `currency` (string; required): Moneda única para todos los importes del escenario: MXN, USD o EUR. No realiza conversiones. (enum: ['MXN', 'USD', 'EUR'])
- `initial_cost` (number; required): Inversión inicial total, en la moneda seleccionada; debe ser positiva. (minimum: 0.01; maximum: 1000000000)
- `monthly_cost` (number; required): Gasto operativo mensual adicional, en la misma moneda. (minimum: 0; maximum: 1000000000)
- `monthly_benefit` (number; required): Beneficio bruto mensual realizable, antes de restar monthly_cost, en la misma moneda. Evita duplicar ahorros. (minimum: 0; maximum: 1000000000)
- `months` (integer; required): Horizonte del cálculo en meses completos, de 1 a 120. (minimum: 1; maximum: 120)

### `evaluate_website`
Evalúa datos aportados del sitio. No visita URLs. Incluye al menos una medición u observación verificada y omite desconocidas.

- `lcp_ms` (number; optional): Largest Contentful Paint medido en milisegundos; omite si no se conoce. (minimum: 0; maximum: 1000000000)
- `inp_ms` (number; optional): Interaction to Next Paint medido en milisegundos; omite si no se conoce. (minimum: 0; maximum: 1000000000)
- `cls` (number; optional): Cumulative Layout Shift medido, valor adimensional; omite si no se conoce. (minimum: 0; maximum: 1000000000)
- `https` (boolean; optional): True si se comprobó HTTPS correctamente configurado; false si no. Omite si no se evaluó.
- `mobile_layout` (boolean; optional): True si el diseño móvil funciona sin problemas observados; false si se detectaron problemas. Omite si no se evaluó.
- `clear_cta` (boolean; optional): True si la acción principal es clara y accesible; false si no. Omite si no se evaluó.
At least one argument is required.

### `generate_ai_roadmap`
Crea un plan de 90 días por proceso y madurez, con responsables y criterio de avance.

- `process` (string; required): Proceso empresarial a evaluar: ventas, atención, reservas, inventario, administración u operaciones. Usa el identificador de la lista. (enum: ['ventas', 'atencion', 'reservas', 'inventario', 'administracion', 'operaciones'])
- `stage` (string; required): Madurez actual: manual (sin flujo digital), digital (herramientas separadas), integrado (sistemas conectados). (enum: ['manual', 'digital', 'integrado'])

### `prepare_lead_contact`
Si el visitante pide contacto, prepara un enlace temporal para revisar el diagnóstico y autorizar el registro en BixIA Leads. No incluyas datos personales. Entrega el enlace sin abrirlo. No da de alta al visitante.

- `process` (string; required): Proceso empresarial a evaluar: ventas, atención, reservas, inventario, administración u operaciones. Usa el identificador de la lista. (enum: ['ventas', 'atencion', 'reservas', 'inventario', 'administracion', 'operaciones'])
- `stage` (string; required): Madurez actual: manual (sin flujo digital), digital (herramientas separadas), integrado (sistemas conectados). (enum: ['manual', 'digital', 'integrado'])
- `monthly_cases` (integer; required): Cantidad de solicitudes, transacciones o casos que atiende el proceso en un mes típico. (minimum: 1; maximum: 10000000)
- `minutes_per_case` (number; required): Minutos de trabajo actuales por caso, en promedio; no representa el ahorro esperado. (minimum: 0; maximum: 1440)

## Security and support / Seguridad y soporte

Please report suspected vulnerabilities privately to contacto@bixia.ai. Do not post credentials, personal data or exploit details in public issues. Availability and security labels from third-party directories are monitoring signals, not an independent security audit or service-level guarantee.

## Rights / Derechos

© 2026 BixIA.ai. This repository publishes integration documentation only. The server implementation and BixIA branding remain proprietary. No open-source license for the server or trademark permission is granted by this repository.

**Creamos. Innovamos. Evolucionamos.**  
**Sin clics. Sin complicaciones.**
