# Sticky AI — una vida dentro de tu celular

Mascota virtual Stickman para **Android nativo (Kotlin)**. Vive en el celular: se mueve sola, tiene
necesidades, emociones y memoria, piensa en globos con emojis, habla y escucha, y puede caminar
**sobre otras apps** mediante una ventana flotante.

> **Estado honesto:** este código se escribió sin acceso a Android SDK ni a internet, así que
> **no se pudo compilar ni probar aquí y no hay APK incluido**. Al compilarlo por primera vez puede
> aparecer algún error menor de sintaxis: se corrige en minutos. Abajo tienes 2 formas de obtener el APK.

## Cómo obtener el APK

### Opción A — Android Studio (la más simple)
1. Instala Android Studio (gratis) y abre la carpeta `StickyAI`.
2. Espera a que termine el *Gradle Sync* (descarga todo solo).
3. Menú **Build → Build APK(s)**. El archivo queda en `app/build/outputs/apk/debug/app-debug.apk`.
4. Pásalo a tu celular (cable, Drive, etc.) y ábrelo. Android pedirá permitir «instalar apps desconocidas».

### Opción B — Sin instalar nada (GitHub Actions)
1. Crea un repositorio en GitHub y sube todo el contenido de esta carpeta.
2. Ve a la pestaña **Actions → Build APK → Run workflow**.
3. Al terminar, descarga el artefacto `StickyAI-debug-apk` (contiene `app-debug.apk`).

### Opción C — Terminal
Con JDK 17 y Android SDK 34 instalados: `gradle assembleDebug` (o `./gradlew assembleDebug` tras ejecutar `gradle wrapper`).

## Primer uso
1. Abre Sticky AI: ya camina, se sienta, duerme, piensa… sin hacer nada.
2. Toca a la mascota (reacciona), arrástrala (se asusta y cae), o escríbele y pulsa **💬 Hablar**.
3. Activa **Mascota flotante** → Android te llevará a conceder «Mostrar sobre otras apps».
   Toca a la mascota flotante para ver los botones 🎤 / 🙈 (esconder 5 min) / ✖ (cerrar).
4. Pulsa **🎤** para hablarle (te pedirá permiso de micrófono). Mientras escucha verás un indicador rojo.

## Conectar la IA (opcional pero recomendado)
Ajustes → *Inteligencia artificial*:
- **Compatible con OpenAI**: URL `https://api.openai.com/v1`, modelo p. ej. `gpt-4o-mini` (sirve también OpenRouter, Groq, etc. cambiando URL y modelo).
- **Anthropic (Claude)**: URL `https://api.anthropic.com`, modelo p. ej. `claude-haiku-5-5`.
- Pega tu API key y pulsa **Guardar y probar conexión**. La clave se guarda cifrada (EncryptedSharedPreferences / Android Keystore); no está en el código.
- Solo se aceptan URLs `https://`.

Sin API key la mascota funciona igual (necesidades, movimiento, pensamientos, órdenes, aprender nombre y gustos),
pero conversa con **reglas simples**, no con IA. No hay ninguna IA local simulada.

## Cómo «piensa» (arquitectura)
- `PetCore.kt` — cerebro compartido. Siete necesidades (diversión, aburrimiento, energía, curiosidad, sueño,
  felicidad, tranquilidad) cambian con el tiempo y las interacciones. Cada pocos segundos puntúa las acciones
  según necesidades + personalidad y elige por sorteo ponderado: coherente, no aleatorio. Si estuvo cerrada,
  al volver «le pasó el tiempo». Sin interacción se aburre; con poca energía se sienta o duerme.
- Con IA configurada, el LLM responde en JSON (texto, emoción, acción sugerida, datos a recordar). El cuerpo manda:
  si está agotado no obedece una orden de correr. Las llamadas espontáneas están limitadas por la
  *frecuencia de conversaciones* (batería y costo).
- `StickView.kt` — dibuja el Stickman con Canvas (sin librerías): caminar, correr, saltar, sentarse, dormir, mirar,
  pensar, hablar, reaccionar, ser arrastrado; ojos y boca según emoción; globos de pensamiento y de diálogo.
- `OverlayService.kt` — servicio en primer plano con ventana `TYPE_APPLICATION_OVERLAY`. Se pausa con la pantalla apagada.
  Saluda al desbloquear, reacciona al cargador y a batería baja.
- `Memory.kt` — `memory.json` local (nombre, nombre del usuario, gustos, experiencias, últimas 40 frases, necesidades).
- `VoiceIO.kt` — TextToSpeech y SpeechRecognizer del sistema (voz, tono y velocidad configurables).
- Órdenes por texto o voz: «duérmete», «corre», «salta», «siéntate», «camina», «mírame», «quédate quieto»,
  «escóndete», «cállate», «te llamarás X». También aprende «me llamo X» y «me gusta X».

## Límites reales de Android (lo que NO hace)
- **No puede ver ni controlar otras apps** (WhatsApp, YouTube…). Solo dibuja su propia ventana encima.
  Por eso no «mira los elementos que aparecen» en otras apps; reacciona a lo que Android le deja saber
  sin permisos peligrosos: desbloqueo, cargador, batería baja, hora del día.
- Su ventana (≈170×230 dp) **intercepta los toques en ese rectángulo**; el resto de la pantalla funciona normal.
- Se mueve por el «suelo» de la pantalla y se asoma a los bordes; no trepa por las paredes.
- **Micrófono en segundo plano:** Android 14 restringe mucho el audio fuera de la app. La escucha con
  la app abierta es la fiable; desde la mascota flotante depende del fabricante. Nunca escucha sin que pulses 🎤
  (o actives «escucha continua», que muestra indicador rojo y aparece en la notificación).
- Algunos fabricantes (Xiaomi, Huawei, Samsung…) matan servicios en segundo plano: excluye Sticky AI del ahorro de batería.
- Si la API está en HTTP plano (p. ej. Ollama en tu red) no funciona: Android bloquea tráfico no cifrado.

## Etapas implementadas
1. Stickman animado + movimiento autónomo + emociones + globos ✔
2. Decisiones por necesidades/personalidad, memoria, conversación con IA configurable ✔
3. Voz (TTS), escucha, órdenes ✔
4. Ventana flotante sobre otras apps ✔
5. Optimización (frames lentos en reposo, pausa con pantalla apagada) ✔ · **APK: pendiente de compilar (ver arriba)**

## Ideas siguientes
Más animaciones (bailar, bostezar), minijuegos, sonidos, escuchar por palabra de activación (requiere más permisos), widget.
