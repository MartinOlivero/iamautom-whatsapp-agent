# IamAutom — Agente de WhatsApp con IA

Construí tu propio agente de WhatsApp con inteligencia artificial en menos de 30 minutos.
**No necesitás saber programar**: Claude Code escribe todo el código por vos.

> Una versión de la comunidad **IamAutom**, adaptada y mantenida para builders de habla hispana.
> Basado en un proyecto open-source (ver [Créditos](#créditos)).

---

## ¿Qué es?

Es un kit que usa **Claude Code** (la herramienta de programación de Anthropic) para generar
un agente de WhatsApp completo y personalizado para tu negocio.

Vos solo respondés preguntas sobre tu negocio. Claude Code se encarga de:

- Escribir todo el código
- Configurar la conexión con WhatsApp
- Crear un "cerebro" con IA que sabe sobre tu negocio
- Dejarlo listo para que tus clientes le escriban

**La analogía:** es como contratar a un programador que te entrevista 5 minutos y te entrega
el bot funcionando. Solo que el programador es Claude y no te cobra por hora.

---

## Antes de empezar (4 cosas)

1. **Python 3.11 o superior** — el motor que corre el agente.
   - Mac: `brew install python` · Windows/Linux: [python.org/downloads](https://python.org/downloads)
2. **Claude Code** — `npm install -g @anthropic-ai/claude-code` (necesitás [Node.js](https://nodejs.org) primero).
3. **API Key de Anthropic** — la llave para usar Claude. Se saca en [platform.anthropic.com](https://platform.anthropic.com/settings/api-keys) (empieza con `sk-ant-...`).
4. **Una cuenta de WhatsApp API** — [Twilio](https://twilio.com) (sandbox gratis, ideal para probar) o [Meta Cloud API](https://developers.facebook.com) (la oficial, para producción).

---

## Inicio rápido (3 comandos)

```bash
# 1. Cloná el repositorio
git clone https://github.com/MartinOlivero/iamautom-whatsapp-agent.git
cd iamautom-whatsapp-agent

# 2. Verificá tu entorno
bash start.sh

# 3. Abrí Claude Code y construí tu agente
claude
# Adentro de Claude Code, escribí:
/build-agent
```

Claude Code te guía desde ahí. Solo respondé las preguntas.

---

## ¿Cómo funciona? (el flujo completo)

1. **Cloná el repo y corré `start.sh`** — verifica que tengas Python y Claude Code.
2. **Escribí `/build-agent` en Claude Code** — arranca el asistente de configuración.
3. **Te entrevista 5 minutos** — 10 preguntas, una por una: nombre del negocio, a qué se dedica,
   nombre y tono del agente, horarios, tus archivos (menú, precios, FAQ en la carpeta `/knowledge`),
   tu API key y tu proveedor de WhatsApp.
4. **Construye tu agente (2-5 min)** — genera todo el código: el servidor, el "cerebro" con IA,
   la memoria por cliente y la conexión con WhatsApp.
5. **Lo probás en la terminal** — un simulador de chat donde escribís como si fueras un cliente.
   ¿Algo no te gusta? Se lo decís a Claude Code y lo ajusta al instante.
6. **Deploy a producción (opcional, 10 min)** — Claude Code te guía para subirlo a
   [Railway](https://railway.app) y conectar el webhook. Después, cualquiera que te escriba
   por WhatsApp lo atiende tu agente.

---

## ¿Qué puede hacer tu agente?

| Tipo de negocio | Qué hace el agente |
|-----------------|--------------------|
| **Restaurante** | Responde sobre menú, horarios y ubicación |
| **Clínica / Salón** | Agenda citas y reservas |
| **Inmobiliaria** | Califica leads y envía info de propiedades |
| **Tienda online** | Toma pedidos por WhatsApp |
| **SaaS / Software** | Da soporte técnico post-venta |
| **Cualquier negocio** | Responde preguntas frecuentes 24/7 |

**Importante:** cada cliente tiene su propio historial (el agente recuerda conversaciones
anteriores), y **nunca inventa información**: solo responde con lo que vos le diste. Si no sabe
algo, deriva con un humano.

---

## Personalizarlo después (sin tocar código)

Abrí Claude Code y pedile cambios en lenguaje natural:

```bash
claude "El agente está muy formal. Hacelo más amigable y casual."
claude "Sumamos delivery. Actualizá al agente con esa info."
claude "Quiero que el agente pueda consultar disponibilidad de turnos."
```

---

## Stack técnico (para curiosos)

| Componente | Tecnología |
|-----------|-----------|
| IA | Claude AI (Anthropic) |
| Servidor | FastAPI + Uvicorn |
| WhatsApp | Meta Cloud API o Twilio (elegís vos) |
| Base de datos | SQLite (local) / PostgreSQL (producción) |
| Deploy | Docker + Railway |

Usa un **patrón adaptador** para los proveedores de WhatsApp: el servidor no sabe ni le importa
si estás con Meta o Twilio, solo llama a "parseá el mensaje" y "enviá la respuesta".

---

## Preguntas frecuentes

**¿Necesito saber programar?** No. Claude Code escribe todo el código; vos respondés preguntas.

**¿Cuánto cuesta?** El kit es gratis y open-source. Pagás solo el uso de la API de Claude
(muy barato para un bot) y, en producción, tu proveedor de WhatsApp. Railway tiene plan gratis
para empezar.

**¿Lo puedo usar con mi negocio real?** Sí. Después de probarlo local, lo subís a Railway y
queda atendiendo clientes 24/7.

**¿Puedo tener varios agentes?** Sí: cloná el repo una vez por negocio. Cada agente es independiente.

---

## Créditos

Este proyecto es una adaptación de la comunidad **IamAutom**, basada en el proyecto
open-source original **AgentKit**, creado por **Todo de IA** ([@soyenriquerocha](https://instagram.com/soyenriquerocha))
y publicado bajo licencia MIT. Gracias por liberar el trabajo. 🙌

Construido con [Claude Code](https://claude.com) para builders de habla hispana.

Parte de la **Biblioteca** de [IamAutom](https://comunidad.iamautom.com) — recursos para construir con IA.

---

## Licencia

**MIT** — usalo como quieras, para lo que quieras. Ver el archivo [`LICENSE`](LICENSE)
(se conserva el copyright del autor original, como exige la licencia).
