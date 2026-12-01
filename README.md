# SolarPulse
SolarPulse es un proyecto simulado de captación, cualificación y gestión comercial diseñado para una empresa instaladora de energía solar con capacidad comercial limitada.

Integra CRM, automatización y comunicaciones segmentadas para priorizar las oportunidades comerciales y adaptar el seguimiento a las necesidades de cada lead.

*No estar priorizado no significa haber sido rechazado.*

[Documentación completa en Notion](https://christian-calle.notion.site/SolarPulse-347eb5533c3f80218481ce95aaffb769?source=copy_link)

## El problema de negocio

La dispersión de la información entre distintas personas y herramientas puede traducirse en oportunidades perdidas, tiempo desperdiciado e imposibilidad de escalar.

Para una empresa con capacidad comercial limitada no basta con recibir muchas solicitudes: es necesario decidir cuáles requieren una atención prioritaria y con base en qué criterios.

SolarPulse aborda estos problemas mediante un proceso estructurado de cualificación y seguimiento, automatizando las tareas repetitivas y manteniendo la intervención humana cuando una decisión requiere contexto, interpretación o criterio comercial.

## Cómo funciona

SolarPulse no es una única aplicación, sino un sistema formado por varias herramientas con responsabilidades diferenciadas y coordinadas a través de Make.

### Arquitectura

- **React + Vite + CSS:** formulario web de captación y validación de datos.
- **Make:** orquestación de automatizaciones y aplicación de las reglas de negocio.
- **Airtable:** almacenamiento de datos de captación, cualificación y estado operativo.
- **HubSpot:** gestión de contactos, oportunidades y pipeline comercial.
- **Brevo:** envío de correos transaccionales y de nurturing.

<p align="center">
  <img src="docs/arquitectura.png" width="600" alt="Arquitectura de SolarPulse V1">
</p>

### Captación y cualificación

El proceso comienza con un formulario web que recoge los datos necesarios para realizar una primera cualificación del lead.

- **Identificación y deduplicación:** el email identifica a la persona y su combinación con el código postal permite distinguir oportunidades.
- **Lead scoring:** el consumo anual y la irradiación determinan una puntuación de 1 a 5. Estos mismos factores permiten calcular un ahorro económico anual estimado.
- **Creación de oportunidades:** a partir de un score de 4 se crea automáticamente un Deal en HubSpot.

La cualificación inicial no se considera definitiva: el score muestra una fotografía de un momento determinado, no una verdad inmutable.

### Pipeline comercial

Las oportunidades comerciales se gestionan en HubSpot a través de cinco etapas:

**Nuevo → Contactado → Reunión → Cierre ganado / Cierre perdido**

El comercial es responsable de actualizar las etapas según evoluciona la oportunidad. Una vez cerrada, el resultado comercial se sincroniza automáticamente con Airtable.

### Nurturing: tres rutas

SolarPulse plantea tres estrategias de comunicación adaptadas a la situación de cada grupo de leads:

| Segmento | Objetivo | Cadencia |
|---|---|---|
| Score 1–2 | **Educar:** aportar información útil sin presión comercial. | Días 3 y 7 desde la captación |
| Score 3 | **Revisar:** obtener información adicional cuando el scoring no basta para decidir. | Días 3 y 7 desde la captación |
| Score 4–5 | **Conversar:** facilitar el contacto efectivo con oportunidades ya cualificadas. | Días 2 y 5 desde la creación del Deal |

Una respuesta al nurturing puede dar lugar a la creación manual de un Deal, aunque el score inicial sea inferior a 4.

Los seis correos comparten una identidad visual y una estrategia de comunicación que evita la urgencia artificial y la presión comercial.

## Decisiones clave

### Automatización vs. intervención humana

Las tareas repetitivas y previsibles se automatizan; cuando hace falta contexto, interpretación de los datos o criterio comercial, se mantiene la intervención humana.

Ante la duda, se elige la opción cuyo posible error tenga menos consecuencias para el cliente.

### Decisiones de diseño

- **Separación de responsabilidades:** HubSpot es la fuente de verdad del pipeline comercial. Airtable no replica sus etapas intermedias, evitando mantener dos pipelines paralelos.
- **Comunicaciones adaptadas al momento del cliente:** la secuencia de score 4–5 comienza a contar sus plazos desde la creación del Deal, no desde la captación inicial.
- **Gestión de bajas:** las preferencias de comunicación se almacenan independientemente del estado del nurturing, evitando que una recalificación reactive los envíos a quien ha solicitado la baja.

## Qué contiene este repositorio

Este repositorio contiene el código del frontend de SolarPulse, desarrollado con React, Vite y CSS.

Las automatizaciones, las reglas de negocio y la gestión de datos se implementan mediante servicios externos (Make, Airtable, HubSpot y Brevo), cuya arquitectura y funcionamiento se describen en la documentación de Notion.

## Cómo ejecutarlo en local

Requisitos: Node.js (versión compatible con Vite 8) y npm.

**1. Instalar las dependencias:**

```bash
npm install
```

**2. Configurar las variables de entorno:**

Crear un archivo `.env` a partir de `.env.example` y configurar `VITE_MAKE_WEBHOOK_URL` con la URL del webhook de Make.

**3. Iniciar el servidor de desarrollo:**

```bash
npm run dev
```

La ejecución local permite visualizar el frontend. Para que el proceso de captación funcione de principio a fin, es necesario configurar los servicios externos y sus correspondientes integraciones.## Cómo ejecutarlo en local

Requisitos: Node.js (versión compatible con Vite 8) y npm.

**1. Instalar las dependencias:**

```bash
npm install
```

**2. Configurar las variables de entorno:**

Crear un archivo `.env` a partir de `.env.example` y configurar `VITE_MAKE_WEBHOOK_URL` con la URL del webhook de Make.

**3. Iniciar el servidor de desarrollo:**

```bash
npm run dev
```

La ejecución local permite visualizar el frontend. Para que el proceso de captación funcione de principio a fin, es necesario configurar los servicios externos y sus correspondientes integraciones.

## Estado y limitaciones

**V1 — Implementada y validada (14/11/2026)**

Se han realizado nueve validaciones funcionales con datos simulados, comprobando, entre otros comportamientos, la recalificación de leads, las secuencias de nurturing y la sincronización del resultado comercial.

Principales limitaciones:

- El scoring constituye una hipótesis de negocio, no un modelo estadísticamente validado.
- Parte del proceso depende de la revisión humana, especialmente la gestión de respuestas, bajas y oportunidades sin contacto efectivo.

Estas limitaciones se han aceptado para mantener un sistema sencillo, funcional y ajustado al alcance del proyecto.

**V2 — Pendiente de diseño**

Orientada a CRM Marketing / Customer Lifecycle: definición de etapas, criterios de transición, comunicaciones segmentadas y medición del proceso.