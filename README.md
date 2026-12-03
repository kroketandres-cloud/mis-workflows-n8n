[README.md](https://github.com/user-attachments/files/35837531/README.md)
# Workflows n8n con IA local

Colección de flujos de automatización construidos en **n8n** que combinan modelos de IA ejecutados en local (**Ollama** para texto y **ComfyUI / Flux.2** para imagen) con servicios externos (Gmail, Google Sheets, Google Drive, SerpApi, Telegram y Matrix).

El objetivo común es automatizar procesos completos, de la entrada de datos al registro del resultado, manteniendo el procesamiento con IA en local siempre que es posible.

Los archivos `.json` son exportaciones directas de n8n, sin credenciales ni datos personales. Los valores que hay que sustituir aparecen como marcadores `TU_...`.

---

## 1. Análisis automático de licitaciones públicas

**Problema:** analizar una licitación pública exige leer el anuncio, el pliego técnico (PPT) y el pliego administrativo (PCAP), y trasladar a mano decenas de datos a una ficha de evaluación y a una hoja de seguimiento.

**Qué hace el flujo:**
1. Detecta los correos con los pliegos de una licitación y descarga los PDF adjuntos.
2. Busca la siguiente referencia pendiente en la hoja de seguimiento y crea su carpeta en Google Drive, donde guarda los documentos.
3. Extrae el texto de los PDF, identifica cada documento (Anuncio, PPT o PCAP) y los consolida.
4. Un LLM local analiza los pliegos y devuelve una ficha estructurada con unos 50 campos: importes, duración, prórrogas, garantías, solvencia, criterios de adjudicación, plazos, etc.
5. Valida y normaliza la respuesta del modelo: corrige claves mal escritas, literales en español y JSON envuelto en texto.
6. Copia una plantilla de ficha estándar, la rellena celda a celda y actualiza la hoja maestra de seguimiento.
7. Registra cada ejecución en una hoja de log.

**Decisiones de diseño:**
- **Schema cerrado:** listas de valores permitidos y reglas explícitas para los casos ambiguos, como la diferencia entre plazo de ejecución y duración o entre garantía de producto y vigencia del contrato. Así se reduce la interpretación libre del modelo.
- **"No inventes":** si un dato no aparece en los pliegos, el campo queda vacío en lugar de completarse con conocimiento general.
- **Coherencia aritmética** en las tablas que la extracción de PDF desordena (IVA excluido + IVA = IVA incluido).

**Stack:** Gmail · Google Drive · Google Sheets (API) · Ollama (Qwen3 27B)

---

## 2. News Reporter: agente de generación de contenidos

**Problema:** producir cada día una pieza propia de actualidad tecnológica, con titular, texto e imagen, sin repetir noticias.

**Qué hace el flujo:**
1. Todos los días a las 12:00 lee el RSS de la sección de Tecnología de El País.
2. Descarta las noticias ya publicadas, cruzándolas con un histórico en Google Sheets.
3. Un LLM local elige la noticia con más potencial editorial, equilibrando relevancia y engagement, y genera palabras clave de búsqueda.
4. Intenta leer el artículo completo. Si el medio lo bloquea, busca la misma noticia en otros medios mediante SerpApi y prueba las fuentes en cascada hasta encontrar una legible. Si ninguna funciona, usa la descripción del RSS.
5. Un segundo agente redacta una noticia propia de 250 a 350 palabras, con titular, y un prompt de imagen en inglés.
6. Genera la imagen en local con ComfyUI (Flux.2) a través de su API, con polling hasta que termina.
7. Envía la pieza por correo en HTML, guarda la imagen en Drive y registra la publicación en el histórico.

**Decisiones de diseño:**
- **Dos agentes con roles separados:** uno con criterio editorial para seleccionar y otro como redactor.
- **Extracción tolerante a fallos:** salida de error en la lectura del artículo, fuentes alternativas y fallback final.
- **Control de duplicados** con el histórico de publicaciones.
- **Gestor de errores:** avisa por correo si falla cualquier nodo.

**Stack:** RSS · SerpApi · Ollama (Qwen3 27B) · ComfyUI (Flux.2 Klein 9B + LoRAs) · Gmail · Google Drive · Google Sheets

---

## 3. Asistente de IA local por Matrix / Element

**Problema:** tener un asistente personal que funcione en local y se pueda usar desde el móvil, con herramientas que actúen sobre el propio equipo.

**Qué hace el flujo:**
1. Recibe los mensajes de una sala de Matrix a través de un puente propio (webhook con autenticación por cabecera).
2. Filtra para que solo responda al usuario autorizado.
3. Un agente con memoria de conversación responde en texto o usa herramientas:
   - **`generar_imagen`**: llama a un subflujo que genera la imagen en ComfyUI y la devuelve al chat.
   - **`apagar_ordenador`**: apaga el equipo, o cancela el apagado, pidiendo antes confirmación explícita.
4. Interpreta la respuesta del modelo con un parser tolerante: escapa caracteres de control y, si no hay JSON válido, cae a texto plano.
5. Devuelve el texto o la imagen a la sala de Matrix, que el usuario lee desde Element en el móvil.

**Stack:** Matrix + Element · Webhook n8n · Ollama · ComfyUI · subflujos como herramientas del agente

> Requiere el puente `matrix-agents` y los subflujos de imagen y apagado, que no están incluidos en el repositorio.

---

## 4. Asistente de IA local por Telegram

Primera versión del asistente anterior, con un bot de Telegram como canal. Incluye el agente con memoria, la herramienta de generación de imágenes en local y el filtro por usuario autorizado. Más adelante se migró a Matrix para no depender de un servicio de mensajería de terceros.

**Stack:** Telegram Bot API · Ollama · ComfyUI (subflujo de imagen)

---

## Requisitos generales

- **n8n** self-hosted (Docker).
- **Ollama** con un modelo de chat. Los flujos están probados con Qwen3 27B (`hf.co/unsloth/Qwen3.8-27B-GGUF:UD-IQ4_XS`).
- **ComfyUI** accesible desde n8n (por defecto `http://host.docker.internal:8188`) con Flux.2 Klein 9B, el encoder Qwen 3 8B y las LoRAs referenciadas en el nodo de generación de imagen. Se pueden adaptar a otros modelos.
- Credenciales de los servicios que use cada flujo: Gmail, Google Sheets y Google Drive (OAuth2), SerpApi, Telegram y Matrix.

## Cómo importar un flujo

1. En n8n: menú **⋯** → **Import from File** → selecciona el `.json`.
2. Sustituye los marcadores `TU_...`, los IDs de hojas y carpetas de Google, y los IDs de usuario o subflujo.
3. Asigna tus credenciales en cada nodo que lo pida.
