# Descripción para GitHub del workflow `cancion clima.json`

A continuación tienes una propuesta de **README.md** o descripción principal para el repositorio. Puedes copiarla directamente en tu repositorio de GitHub.

---

## 🎵 Weather Music Recommender – n8n workflow

Este workflow de **n8n** (automatización low-code) consulta el clima actual en **Villa del Rosario, Zulia (Venezuela)** usando la API gratuita de Open‑Meteo y, según el código meteorológico, genera una búsqueda musical aleatoria en **Spotify**. Finalmente, envía un mensaje con las 5 canciones encontradas a un chat de **Telegram**.

### ✨ Características

- 🌦️ Clima en tiempo real (temperatura, velocidad del viento, código del tiempo).
- 🎲 Selección aleatoria de un estilo musical relacionado con el clima (ej. reggaetón si hace sol, blues si llueve).
- 🔍 Búsqueda en Spotify de canciones coincidentes con el estilo elegido.
- 📨 Envío automático del resultado a Telegram con formato agradable (emojis, enlaces, artistas).
- ⚡ Disparo manual (ideal para probar o ejecutar bajo demanda).

### 📦 Requisitos previos

- Una instancia de **n8n** funcionando (self‑hosted o n8n.cloud).
- Cuenta de **Spotify** con una aplicación configurada para OAuth 2.0 (obtener `Client ID` y `Client Secret`).
- **Bot de Telegram** creado mediante [@BotFather](https://t.me/BotFather) y su token.
- `chat_id` del chat o usuario de Telegram donde quieres recibir los mensajes.

### 🔧 Configuración

1. **Importa el workflow** en n8n (arrastra el archivo `cancion clima.json` o pega el JSON).
2. **Credenciales**:
   - **Spotify**: configura el nodo `Search tracks by keyword` con tu autenticación OAuth2.
   - **Telegram**: en el nodo `Send a text message` añade el token de tu bot.
3. **Ajusta el `chat_id`** en el nodo `msg` (código JavaScript) y en el nodo de Telegram. Actualmente está fijo `"650470564"` – cámbialo por el tuyo.
4. **Ubicación** (opcional): modifica la latitud/longitud en el nodo `HTTP Request` (por defecto `10.3258, -72.3134`).
5. **Mapa de clima** (opcional): en el nodo `clima` puedes ampliar los códigos meteorológicos y sus búsquedas asociadas.

### 🚀 Uso

1. Guarda el workflow.
2. Haz clic en **“Execute workflow”** (disparador manual).
3. En unos segundos recibirás un mensaje en Telegram similar a:

   ```
   🎵 CANCION PARA HOY 🎵

   ☀️ Clima: soleado, 28°C
   🎵 Búsqueda: "bad bunny"

   🎧 Canciones:

   1. Tití Me Preguntó
      👤 Bad Bunny
      🔗 https://open.spotify.com/track/...

   📍 Villa del Rosario, Zulia
   ```

### 🧩 Personalización

- **Cambiar ciudad / coordenadas**: edita la URL en el nodo `HTTP Request`.
- **Modificar los géneros o artistas por clima**: edita el objeto `mapa` dentro del nodo `clima`.
- **Aumentar el límite de canciones**: cambia `tracks.slice(0, 5)` en el nodo `msg`.
- **Usar otro servicio de mensajería** (WhatsApp, Slack, etc.): reemplaza el nodo final de Telegram.

### 📁 Estructura del workflow

```
Manual Trigger → HTTP Request (Open‑Meteo) → Code (clima) → Spotify Search → Code (msg) → Telegram
```

- **HTTP Request**: obtiene `current_weather`.
- **clima**: mapea `weathercode` a emoji, descripción y array de palabras de búsqueda; elige una al azar.
- **Search tracks by keyword**: consulta Spotify usando la palabra elegida.
- **msg**: construye el mensaje bonito con hasta 5 canciones.
- **Send a text message**: envía a Telegram.

### ⚠️ Notas

- La API de Open‑Meteo no requiere clave (es gratuita y sin registro).
- El workflow está pensado para ejecución manual. Si quieres automatizarlo (ej. cada mañana), cambia el trigger a `Schedule Trigger`.
- El `chat_id` de Telegram puedes obtenerlo enviando un mensaje a `@userinfobot` o revisando las actualizaciones del webhook de tu bot.

### 🛠️ Tecnologías usadas

- [n8n](https://n8n.io/) – automatización low‑code.
- [Open‑Meteo](https://open-meteo.com/) – API de clima libre.
- [Spotify Web API](https://developer.spotify.com/) – búsqueda de pistas.
- [Telegram Bot API](https://core.telegram.org/bots) – mensajería.

---

**¿Preguntas o sugerencias?** Abre un issue o contribuye con un pull request. ¡Disfruta tu banda sonora climática! 🎶🌦️
