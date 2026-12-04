# LangChain desde cero: tu primer agente con `create_agent`

Notebook del video **«Tu primer agente con LangChain: create_agent y herramientas»** de [@miguelcotrinaia](https://www.youtube.com/@miguelcotrinaia).

Construyes, celda por celda y con lo mínimo de código, el agente de atención de una tienda en línea:
consulta pedidos, envía correos y recuerda la conversación.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/miguelcotrinaia/langchain-desde-cero-create-agent/blob/main/agente_tienda_create_agent.ipynb)

- 🎥 Video: [VIDEO](https://www.youtube.com/watch?v=rB9-Ombf4x4)
- 📺 Playlist: [Agentes de IA desde Cero: LangChain, LangGraph y Google Cloud](https://www.youtube.com/playlist?list=PLBhMqMS_F34E)

## Lo que vas a aprender

| Paso | Qué haces | Pieza de LangChain |
|---|---|---|
| 1 | Instalar | `langchain`, `langchain-openai` |
| 2 | Importar | `init_chat_model`, `tool`, `create_agent`, `InMemorySaver` |
| 3 | Cargar tu clave de OpenAI desde un archivo | `os.environ["OPENAI_API_KEY"]` |
| 4 | Crear el modelo | `init_chat_model("gpt-5.1", model_provider="openai", temperature=0)` |
| 5 | Definir dos herramientas | el decorador `@tool`: nombre, descripción (docstring) y parámetros (tipos) |
| 6 | Darle memoria | `InMemorySaver()` |
| 7 | Armar el agente | `create_agent(model, tools, system_prompt, checkpointer)` |
| 8 | Conversar en tres mensajes sin que olvide | `agente.invoke(..., config)` con un `thread_id` por conversación |

Al final hay dos extras: una conversación nueva que empieza en blanco (otro `thread_id`) y cómo ver el bucle del agente por dentro, mensaje por mensaje.

## Cómo usarlo

1. Abre el notebook en Colab con el botón de arriba.
2. Crea un archivo `api_key.txt` con tu clave de OpenAI en una sola línea.
3. Súbelo a Colab: panel de archivos de la izquierda, carpeta `/content`.
4. Ejecuta las celdas en orden.

> **Tu clave nunca va en el código.** El notebook la lee desde `api_key.txt`, y ese archivo está en el `.gitignore`
> para que no se suba al repositorio por accidente. Cada ejecución consume tokens de tu cuenta de OpenAI.

**Requisitos:** una cuenta de OpenAI con saldo. Colab ya trae Python 3.11 o superior, que es lo que pide LangChain 1.5.
Probado con `langchain` 1.5.2, `langgraph` 1.2.25 y `langchain-openai` 1.8.6 (diciembre de 2026).
Si `gpt-5.1` no está disponible en tu cuenta, cambia el nombre del modelo en la celda 4.

## Las ideas del video

1. La cadena sigue pasos fijos y el agente decide los suyos.
2. `create_agent` une modelo, herramientas e instrucciones en un solo bucle.
3. Una herramienta tiene nombre, descripción y función. La descripción guía al modelo.
4. Instala, carga tu clave y crea el modelo con `init_chat_model`.
5. El decorador `@tool` convierte tu función y su docstring en una herramienta.
6. `InMemorySaver` guarda la conversación y `create_agent` arma el agente completo.
7. Cada conversación necesita su propio `thread_id` para recordar.
8. Pocas herramientas, con descripciones claras y una sola tarea cada una.

## Para practicar

Dibuja en una hoja un agente con **dos herramientas de tu propio trabajo**. Para cada una escribe el nombre,
la descripción en una frase y sus parámetros. Después cámbialas en el notebook y conversa con tu agente.

## Siguiente paso

- [langgraph-desde-cero-app-ia-real](https://github.com/miguelcotrinaia/langgraph-desde-cero-app-ia-real): el mismo camino con LangGraph.
- [gcp-ai-agent-starter-kit](https://github.com/miguelcotrinaia/gcp-ai-agent-starter-kit): llevar un agente con RAG y memoria a producción en Google Cloud.
- [ArkanyAI Academy](https://arkanyai.com/academy/): intensivos en vivo para construir y desplegar agentes.

## Documentación

- [Agentes y `create_agent`](https://docs.langchain.com/oss/python/langchain/agents)
- [Herramientas y `@tool`](https://docs.langchain.com/oss/python/langchain/tools)
- [Modelos e `init_chat_model`](https://docs.langchain.com/oss/python/langchain/models)
- [Memoria de corto plazo (`InMemorySaver`, `thread_id`)](https://docs.langchain.com/oss/python/langchain/short-term-memory)

---

**Miguel Ángel Cotrina** · arquitecto de soluciones de IA · *IA con criterio* · [@miguelcotrinaia](https://www.youtube.com/@miguelcotrinaia) en todas las redes
