# 📝 `Weekly News Letter` Crew AI Agents 🖋️
### 🖋️ App de Streamlit : Agentes de Crew AI NewsLetter Writer para obtener las `Noticias Semanales Recientes` basadas en un `Tema` específico.
### 🤖 Elige tu LLM : `llama3` de META, `Mixtral` de MISTRAL, `Gemma` y `Gemma2` de GOOGLE.

## NEWS LETTER : Búsqueda de DuckDuckGo & CREW AI
- Asistente News Letter Writer para ayudar a generar una actualización de Noticias Semanales impulsada por LLM basada en tu tema.

![CrewAi App WorkFlow](news_screen.JPG)

## 📝 Streamlit Ai Crew :

- `CrewAi` : Framework para Agentes, Tareas y Herramientas (Agentes/Tareas 2x2)
- `Callbacks` : Para renderizar el procesamiento de los Agentes y los resultados finales
- `DuckSearchTools` : Obtiene la información de la última semana desde la Clase de Búsqueda de DuckDuckGo
- `Groq API` : para Inferencia
- `Available LLM` : `llama3` de META, `Mixtral` de MISTRAL, `Gemma` y `Gemma2` de GOOGLE.

## CREW AI AGENT :
- Un asistente de investigación avanzado aprovechando herramientas impulsadas por LangChain en una configuración multi-agente impulsada por CrewAI.
- LangChain es un framework que permite a los desarrolladores crear fácilmente aplicaciones impulsadas por LLM sobre sus datos; contiene módulos de producción para indexación, recuperación y orquestación de prompts/agentes.
- Un caso de uso central es la construcción de una interfaz de QA generalizada que permite la síntesis de conocimientos sobre preguntas complejas.
- Conectar un pipeline RAG de LangChain como herramienta en una configuración de agente de CrewAI permite flujos de investigación aún más sofisticados/avanzados.

## ✈️ Ejecutar la App
- Haz un Fork o Clona el Repo
- Obtén y coloca tu `GROQ_API` en `.streamlit/secrets.toml`
- Ejecuta : `streamlit run blog_app.py`
