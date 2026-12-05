# 💪 IRON CHAT - LUNA v2.2 🏋️

**Chatbot con IA especializado en fitness, nutrición y motivación.**

![CI](https://github.com/josemanueb/IRON-CHAT-LUNA/actions/workflows/test.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![License](https://img.shields.io/badge/License-GPLv3-blue)
![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-lightgrey)

---

## ✨ Características

| Función | Descripción |
|---------|-------------|
| 🤖 **IA local** | Qwen2.5 1.5B / TinyLlama 1.1B / Qwen 2.5 3B / Llama 3.2 3B (GGUF Q4_K_M) — sin internet necesaria |
| 🧠 **Memoria** | Recuerda los últimos 5 mensajes de la conversación |
| 🔊 **TTS real** | espeak-ng (Linux) / pyttsx3 (Windows) — voz femenina española, velocidad ajustable ⚡ |
| 🎨 **Cara animada** | Robot que se balancea al hablar |
| 🖼️ **26 dibujos ASCII** | Mancuerna, pesa, musculo, flexión, sentadilla y más |
| ⏱️ **Temporizador** | Cuenta atrás para descanso entre series (30s/60s/90s/120s/personalizado) |
| 🏋️ **Rutinas rápidas** | Push, Pull, Piernas, Full Body, Cardio, Calistenia |
| 🥗 **Dietas** | Planes de volumen, definición y alimentación saludable |
| 📊 **Progreso SQLite** | Guarda peso, medidas corporales y ve tu evolución con deltas ▲▼ |
| 🌙 **3 Temas** | Oscuro, Claro y Naturaleza — alterna con /tema o Ctrl+T |
| 🎵 **Música** | Reproduce MP3 motivacionales desde la carpeta `musica/` con volumen independiente |
| ⏰ **Recordatorios** | Programa avisos con /recordatorio |
| 📝 **Notas rápidas** | Bloc de notas para tus entrenos |
| 📤 **Exportar chat** | Guarda el historial en tu escritorio (Ctrl+D) |
| 📚 **Ejercicios** | Guía de técnica para sentadilla, press banca, peso muerto, etc. |
| 🔐 **Firma digital** | Verificación de integridad SHA256 |
| 🐉 **Sin AVX** | Compilado para CPUs antiguas (Intel Core i3 M 380) |

---

## 🖥️ Requisitos

- **CPU**: Cualquiera (compatible sin AVX)
- **RAM**: 8 GB (mínimo 4 GB)
- **Disco**: ~1 GB libres (modelo Qwen2.5 1.5B)
- **SO**: Linux (Deepin, Ubuntu, Debian) o Windows 10/11
- **Python**: 3.10 – 3.12

---

## 🚀 Instalación

### Linux

```bash
# 1. Clonar el repositorio
git clone https://github.com/josemanueb/IRON-CHAT-LUNA.git
cd IRON-CHAT-LUNA

# 2. Crear entorno virtual
python3 -m venv venv
source venv/bin/activate

# 3. Instalar dependencias
pip install --upgrade pip
pip install llama-cpp-python pygame Pillow

# 4. Instalar TTS (espeak-ng)
sudo apt install -y espeak-ng

# 5. Descargar el modelo (recomendado: Qwen2.5 1.5B — ~900MB, español nativo):
#    wget https://huggingface.co/MaziyarPanahi/Qwen2.5-1.5B-Instruct-GGUF/resolve/main/Qwen2.5-1.5B-Instruct.Q4_K_M.gguf -P models/
#
#    Alternativas:
#    wget https://huggingface.co/MaziyarPanahi/Llama-3.2-1B-Instruct-GGUF/resolve/main/Llama-3.2-1B-Instruct.Q4_K_M.gguf -P models/
#    wget https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF/resolve/main/qwen2.5-3b-instruct-q4_k_m.gguf -P models/
#    wget https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q4_K_M.gguf -P models/

# 6. Ejecutar
python3 main.py
```

### Windows

Ejecuta `install_windows.ps1` como administrador o manualmente:

```powershell
python -m venv venv
venv\Scripts\activate
pip install llama-cpp-python pygame Pillow pyttsx3
python main.py
```

---

## 📁 Estructura del proyecto

```
IRON-CHAT-LUNA/
├── main.py                 # Interfaz gráfica (Tkinter)
├── ai_module.py            # Módulo de IA (Llama.cpp) + modo offline
├── knowledge.py            # Índice de la base de conocimiento
├── conocimiento.json       # 23 categorías, 152 keywords, 10 ejercicios
├── rutinas.json            # Rutinas de entrenamiento
├── tts_module.py           # TTS multiplataforma
├── face_animation.py       # Cara animada del robot
├── ascii_art.py            # 26 dibujos ASCII de gym
├── sounds.py               # Sonidos de notificación
├── audio.py                # Reproducción de música
├── progress_tracker.py     # Seguimiento de progreso SQLite
├── config_store.py         # Configuración validada por tipo y rango
├── download_worker.py      # Descargas de modelos cancelables
├── logging_setup.py        # Logging con rotación (2 MB × 3)
├── hash_utils.py           # Firma SHA256 (normaliza CRLF/LF)
├── lang.py                 # Textos ES/EN
├── themes.py               # Temas de la interfaz
├── requirements.txt        # Dependencias Python
├── install_windows.ps1     # Instalador para Windows
├── install.sh / install.bat
├── generar_firma.py        # Generador de hash SHA256
├── verificar_firma.py      # Verificador de integridad
├── SIGNATURE.md            # Certificado de autenticidad
├── test_all.py             # 41 comprobaciones de lógica
├── test_smoke_gui.py       # Arranca la ventana real
├── test_download.py        # Prueba de descarga
├── .github/workflows/test.yml  # CI: Linux + Windows, Python 3.10–3.12
├── models/                 # Modelo GGUF (no incluido)
├── musica/                 # Tus MP3 motivacionales
└── venv/                   # Entorno virtual
```

---

## 🎮 Cómo usar

### Botones del panel derecho

| Botón | Función |
|-------|---------|
| 🗑️ LIMPIAR | Borra el chat visible |
| 🔊 TTS ON/OFF | Activa/desactiva la voz |
| 📤 EXPORTAR | Guarda el chat en el escritorio |
| ℹ️ INFO | Muestra información del proyecto |
| 🌙 MODO OSCURO | Cambia tema claro/oscuro |
| 📝 NOTAS | Abre bloc de notas de entrenamiento |
| 🏋️ RUTINA | Rutinas rápidas (Push/Pull/Piernas/Full Body) |
| 📊 PROGRESO | Añade mediciones y ve tu historial |
| 🎵 MÚSICA OFF | Reproduce MP3 de la carpeta `musica/` |
| 📂 MP3 | Abre la carpeta de música |
| ❓ AYUDA | Muestra comandos rápidos |
| 🏆 CRÉDITOS | Muestra la firma del creador |

### Comandos rápidos (desde el chat)

```
/ayuda              - Muestra ayuda
/limpiar            - Limpia el chat
/tema               - Cambia de tema (3 disponibles)
/exportar           - Exporta historial
/notas              - Abre bloc de notas
/musica             - Activa/desactiva música
/stats              - Muestra estadísticas
/dieta <tipo>       - Plan de dieta (volumen/definicion/saludable)
/recordatorio <min> '<msg>' - Programa un aviso
/ejercicio          - Guía rápida de ejercicios
```

### Atajos de teclado

```
Enter       - Enviar mensaje
Ctrl+Enter  - Enviar mensaje
Ctrl+L      - Limpiar chat
Ctrl+D      - Exportar historial
Ctrl+T      - Cambiar tema
```

### Dibujos ASCII

Escribe algo como *"dibuja una mancuerna"* o *"muestra un músculo"* y LUNA te responderá con arte ASCII.

Dibujos disponibles: `mancuerna`, `pesa`, `musculo`, `trofeo`, `fuego`, `corazon`, `hombre`, `mujer`, `flexion`, `sentadilla`, `barra`, `reloj`, `manzana`, `agua`, `pesas`, `runner`, `yoga`, `bicicleta`, `escalera`, `peso_muerto`, `gym`, `proteina`, `cuerda`, `remo`, `abdominal`, `suplemento`.

---

## 🎨 Galería ASCII

```
  __   __
 |__| |__|
  (_)_(_)
 ==o=o==
  (_)_(_)
 |__| |__|
```
*Mancuerna*

```
 .----.
 |💪|
 '----'
 .--. .--.
 |  | |  |
 '--' '--'
```
*Músculo*

```
  ______
 / GYM \
 | 💪 |
 | 🏋️ |
 \______/
```
*Gym*

```
 .------.
 |PROTEIN|
 | SHAKE |
 '------'
    ||
    ||
```
*Proteína*

```
 .--. .--.
 |🏋️| |🏋️|
 '--' '--'
  ===O
 .--.|.--.
 |🏋️||🏋️|
 '--''--'
```
*Pesas*

```
  (@)
 (@@)
(@@@)
 (@@)
  (@)
```
*Fuego*

```
 .---.
 |🏆|
 '---'
   |
  / \
```
*Trofeo*

```
 .---.
 | O |
 '---'
  / \
 /   \
```
*Sentadilla*

```
 .----.
 |\\ //|
 | \/ |
 | /\ |
 |// \\|
 '----'
```
*Abdominal*

---

## 📚 Ampliar lo que LUNA sabe (sin tocar código)

Todo el conocimiento de LUNA vive en **`conocimiento.json`**. Añadir un
consejo, una dieta nueva o un ejercicio es editar un JSON:

```json
"dieta_vegana": {
  "keywords": ["dieta vegana", "vegano", "vegetariano"],
  "response": "🥗 DIETA VEGANA:\n\nDesayuno: Batido de proteína vegetal..."
}
```

- `keywords` — palabras que activan la respuesta.
- `response` — un texto, o una **lista** de textos para que elija al azar
  (añade `"random": true`).
- `ejercicios` — guías técnicas (`"sentadilla"`, `"peso muerto"`, …).
- `respuestas_genericas` — lo que dice cuando no entiende.

Las rutinas de entrenamiento viven aparte en **`rutinas.json`**, con el mismo
formato.

Comprueba que el JSON sigue siendo válido antes de usarlo:

```bash
python knowledge.py
```

Y verifica los tests: `python test_all.py`

---

## 🧠 Modelo de IA

**Qwen2.5 1.5B** (~900 MB) — español nativo, se descarga desde la app: ☰ Menú → Descargar Modelo

También puedes colocar cualquier archivo `.gguf` en `models/` y la app lo detecta solo.

**Configuración por defecto:**
- Contexto: 2048 tokens
- Temperatura: 0.7
- Top-p: 0.9
- Hilos: nº de núcleos
- GPU: autodetección (si `llama-cpp-python` trae CUDA/Metal/Vulkan)

### Ajustes avanzados: `config.json`

Todo se puede cambiar desde `config.json`, sin tocar código. Los valores
inválidos se ignoran y se vuelve al valor por defecto, así que un archivo
corrupto nunca impide que la app arranque.

| Clave | Por defecto | Qué hace |
|---|---|---|
| `n_ctx` | `2048` | Tamaño del contexto (512–32768) |
| `max_tokens` | `500` | Tokens máximos por respuesta (64–4096) |
| `n_threads` | núcleos | Hilos de CPU |
| `n_gpu_layers` | autodetectado | `-1` = todas las que quepan, `0` = forzar CPU, `n` = n capas |
| `chat_template` | según modelo | `chatml`, `llama3` o `plain` |
| `theme`, `tts_*`, `music_volume` | — | Preferencias de la interfaz |

Ejemplo para forzar CPU en un equipo con GPU mal detectada:

```json
{ "n_gpu_layers": 0 }
```

---

## 🔊 TTS

- **Linux**: usa `espeak-ng` (se instala con `sudo apt install espeak-ng`)
- **Windows**: usa `pyttsx3` con las voces SAPI5 del sistema

---

## 🔐 Verificar integridad

```bash
python3 verificar_firma.py
```

Comprueba que los archivos del proyecto no hayan sido alterados mediante hash SHA256.

---

## ⚡ Rendimiento

Probado en:
- **CPU**: Intel Core i3 M 380 @ 2.53 GHz (2010, sin AVX)
- **RAM**: 8 GB
- **SO**: Deepin (Debian)
- **Modelo**: Llama 3.2 3B Q4_K_M (~2 GB en RAM)

---

## ✅ Calidad

- **CI** en GitHub Actions (`.github/workflows/test.yml`) sobre **Linux y Windows** con Python 3.10, 3.11 y 3.12.
- `test_all.py`: **41 comprobaciones** de lógica (config, chat, GPU, descargas, SQLite, logging).
- `test_smoke_gui.py`: construye y arranca la ventana real.
- `verificar_firma.py`: firma SHA256 del proyecto, independiente de CRLF/LF.

---

## 👤 Créditos

| Rol | Nombre |
|-----|--------|
| 👨‍💻 **Creador** | ⚡ JMbirner ⚡ |
| 🤖 **Asistente** | OpenCode |
| 📅 **Versión** | IRON CHAT v2.2 |
| 📜 **Licencia** | GPL-3.0 (ver [LICENSE](LICENSE)) |

---

## 📸 Capturas

*(Añadí aquí capturas de pantalla de la interfaz)*

---

## 🤝 Contribuir

1. Hacé fork del proyecto
2. Creá una rama (`git checkout -b feature/nueva-funcion`)
3. Hacé commit (`git commit -m 'Añade nueva función'`)
4. Hacé push (`git push origin feature/nueva-funcion`)
5. Abrí un Pull Request

---

## 📬 Contacto

- GitHub: [@josemanueb](https://github.com/josemanueb)
- Repo: [IRON-CHAT-LUNA](https://github.com/josemanueb/IRON-CHAT-LUNA)

---

<p align="center">
  <strong>💪 ¡Nunca saltes el día de pierna! 🦵🔥</strong>
</p>
