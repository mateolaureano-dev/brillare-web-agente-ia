# Brillare · Sitio web y agente de IA para WhatsApp

Sitio web para una empresa de decoración de eventos y gráfica de Catamarca, más un **agente de inteligencia artificial que atiende consultas por WhatsApp**, capta clientes potenciales y alimenta un panel de gestión.
Lo desarrollé de punta a punta como freelance.

**Sitio en producción:** [brillare.com.ar](https://brillare.com.ar)

![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-8E75B2?logo=googlegemini&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?logo=twilio&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?logo=firebase&logoColor=white)

<p>
  <img src="img/escritorio.png" alt="Sitio de Brillare en escritorio" width="68%">
  <img src="img/movil.png" alt="Sitio de Brillare en el celular" width="28%">
</p>

> 🔒 El código es privado porque pertenece al cliente. Acá documento el proyecto y puedo mostrar el código en una entrevista.

## El problema

Las consultas de la empresa llegan por WhatsApp y muchas se repiten (servicios, precios, plazos). Responderlas una por una lleva tiempo y es fácil que alguna quede sin seguimiento. Además, la empresa necesitaba una web profesional que mostrara sus trabajos y llevara a los clientes directo a WhatsApp.

## Mi rol

- Relevamiento con la empresa y armado de su **base de conocimiento real** (servicios, preguntas frecuentes, forma de trabajo).
- Diseño y desarrollo del sitio, del agente y del panel.
- Dominio, despliegue y puesta en marcha del número de WhatsApp del agente.

## Qué hace

**Sitio web**
- Secciones de inicio con video, servicios, galería, proceso de trabajo, testimonios, nosotros, Instagram, preguntas frecuentes y contacto.
- Pensado para WhatsApp: cada botón abre un mensaje ya redactado según el servicio.
- Fotos y videos comprimidos (WebP/AVIF y MP4) para cargar rápido en el celular.
- SEO local: datos estructurados LocalBusiness y FAQPage, sitemap y Open Graph.

**Agente de WhatsApp**
- Entiende la intención del mensaje (7 tipos de consulta) y responde desde la base de conocimiento de la empresa.
- **Deriva a una persona** cuando la consulta lo requiere.
- **Registra cada cliente potencial** y cada consulta.
- Guarda las **preguntas que no supo responder**, para completar la base de conocimiento.
- Tareas programadas de limpieza y reportes de consultas.

**Panel de gestión**
- Clientes potenciales, consultas, preguntas sin respuesta y edición de la base de conocimiento.

## Stack

- **Sitio:** Astro (estático), CSS con design tokens y scripts de optimización de medios (sharp y ffmpeg).
- **Agente:** Python 3.12 en Cloud Functions (2.ª gen), Gemini 2.5 Flash (google-genai), Pydantic y Twilio para WhatsApp.
- **Panel:** Vue 3, Vuetify, Pinia y Vite.
- **Datos y hosting:** Firestore, Secret Manager y Firebase Hosting con 2 sitios.

## Arquitectura

```mermaid
flowchart LR
    U[Cliente en WhatsApp] --> TW[Twilio]
    TW -->|webhook firmado| AG[Agente en Python<br/>Cloud Functions]
    AG --> G[Gemini 2.5 Flash]
    AG --> DB[(Firestore<br/>conocimiento, leads, consultas)]
    AG -->|respuesta| TW
    E[Equipo de Brillare] --> P[Panel Vue]
    P --> DB
    W[Sitio Astro] -->|botones a WhatsApp| U
```

## Seguridad

- **Webhook verificado:** cada mensaje entrante se valida con la firma del proveedor, así que no se aceptan llamadas falsas.
- **Límite de mensajes por número**, para evitar abusos y costos inesperados.
- **Datos por empresa:** solo el administrador de cada empresa puede leer o editar sus datos; sesiones y límites quedan cerrados al navegador.
- **Secretos protegidos:** las claves de Gemini y Twilio viven en Secret Manager, nunca en el código.

## Desarrollo asistido por IA

- **IA dentro del producto:** el agente usa Gemini con respuestas acotadas a la base de conocimiento de la empresa, para que no invente datos.
- **IA en el desarrollo:** trabajé con **Claude Code** y un `CLAUDE.md` con el modelo de datos, el flujo del agente y los pendientes, más una skill propia con la identidad de la marca. El agente se puede probar desde la consola antes de publicar cambios.

---

**Mateo Laureano Hernández** · Desarrollador Full Stack · [GitHub](https://github.com/mateolaureano-dev) · [tomcomsoftware.com](https://tomcomsoftware.com)
