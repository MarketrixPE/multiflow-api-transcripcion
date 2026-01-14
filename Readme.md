# 🎙️ Multiflow API Transcripción - Speech to Text

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**API de transcripción de audio a texto con Google Speech Recognition**

[📖 Documentación](#-documentación) • [🛠️ Instalación](#️-instalación) • [⚙️ Configuración](#️-configuración) • [🔗 API Reference](#-api-reference)

</div>

---

## 📋 Descripción

**Multiflow API Transcripción** es un servicio de transcripción de audio construido con Flask que convierte archivos de audio en texto utilizando Google Speech Recognition. Soporta múltiples formatos de audio y está optimizado para el procesamiento de mensajes de voz de WhatsApp.

### ✨ Características Principales

- 🎤 **Multi-formato** - Soporta WAV, OGG, MP3, MP4, M4A, AAC, FLAC
- 🔗 **Descarga por URL** - Transcribe audio directamente desde URLs
- 📤 **Upload directo** - Acepta archivos enviados por formulario
- 🌐 **Español PT-BR** - Optimizado para reconocimiento en portugués brasileño
- ⚡ **Procesamiento paralelo** - División automática de audios largos
- 🔄 **Conversión automática** - FFmpeg integrado para normalización
- 🐳 **Docker Ready** - Containerización completa

---

## 🏗️ Arquitectura

```
api_transcricao/
├── main.py                   # Aplicación Flask principal
├── requirements.txt          # Dependencias Python
├── Dockerfile               # Imagen Docker
├── ecosystem.config.js      # Configuración PM2
├── start_api.sh            # Script de inicio
└── install-python-app.sh   # Script de instalación
```

### Flujo de Procesamiento

```
┌─────────────┐    ┌───────────────┐    ┌─────────────┐    ┌─────────────┐
│   Audio     │───▶│   Descarga/   │───▶│  Conversión │───▶│  Segmentos  │
│  (URL/File) │    │   Validación  │    │   a WAV     │    │  12 seg c/u │
└─────────────┘    └───────────────┘    └─────────────┘    └──────┬──────┘
                                                                   │
┌─────────────┐    ┌───────────────┐    ┌─────────────┐           │
│   Texto     │◀───│   Unificación │◀───│   Google    │◀──────────┘
│  Transcrito │    │   de texto    │    │   Speech    │
└─────────────┘    └───────────────┘    └─────────────┘
```

---

## 🛠️ Instalación

### Requisitos Previos

- **Python** >= 3.9
- **FFmpeg** (para conversión de audio)
- **Docker** (opcional)

### Instalación Local

```bash
# Clonar repositorio
git clone https://github.com/TU_USUARIO/multiflow-api-transcripcion.git
cd multiflow-api-transcripcion

# Crear entorno virtual (opcional pero recomendado)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Instalar dependencias
pip install -r requirements.txt

# Instalar FFmpeg (Ubuntu/Debian)
sudo apt-get install ffmpeg

# Iniciar servidor
python main.py
```

### Instalación con Docker

```bash
# Construir imagen
docker build -t multiflow-api-transcripcion .

# Ejecutar contenedor
docker run -p 4002:4002 multiflow-api-transcripcion
```

---

## ⚙️ Configuración

### Variables de Entorno (Opcional)

Crear archivo `.env`:

```env
# Puerto del servidor (default: 4002)
PORT=4002

# Token de API para autenticación (opcional)
API_TOKEN=tu_token_secreto

# Configuración de log
LOG_LEVEL=INFO
```

---

## 🔗 API Reference

### Endpoint Principal

#### `POST /transcrever`

Transcribe un archivo de audio a texto.

**Request (con archivo):**
```bash
curl -X POST http://localhost:4002/transcrever \
  -F "audio=@mensaje_voz.ogg"
```

**Request (con URL):**
```bash
curl -X POST http://localhost:4002/transcrever \
  -F "url=https://example.com/audio.ogg"
```

**Response Success (200):**
```text
Hola, este es el texto transcrito del audio enviado.
```

**Response Error (400):**
```json
{
  "erro": "Nenhum arquivo de áudio ou URL enviado."
}
```

### Formatos Soportados

| Formato | Content-Type | Extensión |
|---------|--------------|-----------|
| WAV | `audio/wav` | `.wav` |
| OGG | `audio/ogg` | `.ogg` |
| MP3 | `audio/mp3`, `audio/mpeg` | `.mp3` |
| MP4 | `audio/mp4` | `.mp4` |
| M4A | `audio/m4a` | `.m4a` |
| AAC | `audio/aac` | `.aac` |
| FLAC | `audio/flac` | `.flac` |

---

## 📦 Dependencias

```txt
Flask==2.1.0              # Framework web
SpeechRecognition==3.10.0 # Reconocimiento de voz
Werkzeug==2.2.2           # Utilidades WSGI
pydub==0.25.1             # Manipulación de audio
gunicorn==20.1.0          # Servidor WSGI
ffmpeg-python==0.2.0      # Wrapper FFmpeg
python-dotenv==1.0.0      # Variables de entorno
```

---

## 🐳 Docker

### Dockerfile

```dockerfile
FROM python:3.11-slim

# Instalar FFmpeg
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 4002
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:4002", "main:app"]
```

### Docker Compose

```yaml
version: '3.8'
services:
  transcricao:
    build: .
    ports:
      - "4002:4002"
    environment:
      - TZ=America/Sao_Paulo
    restart: always
```

---

## ⚡ Rendimiento

### Optimizaciones Implementadas

- **Procesamiento paralelo** - ThreadPoolExecutor para procesar múltiples segmentos
- **Chunks de 12 segundos** - División óptima para Google Speech API
- **FFmpeg optimizado** - Parámetros ajustados para mejor calidad/velocidad
- **Cache de archivos temporales** - Limpieza automática

### Límites Recomendados

| Parámetro | Valor |
|-----------|-------|
| Tamaño máximo de archivo | 25 MB |
| Duración máxima de audio | 10 minutos |
| Workers Gunicorn | 4 |
| Timeout | 300 segundos |

---

## 📊 Logging

La API incluye logging estructurado:

```python
2024-01-15 10:30:45 [INFO] Processando arquivo de áudio enviado. Tipo: audio/ogg
2024-01-15 10:30:46 [INFO] Iniciando conversão de áudio do tipo audio/ogg para WAV
2024-01-15 10:30:47 [INFO] Processando segmento 1 de 3
2024-01-15 10:30:50 [INFO] Transcrição concluída com sucesso. Tamanho: 245 caracteres
```

---

## 🚀 Deployment en Producción

### Con PM2

```bash
# Instalar PM2
npm install -g pm2

# Iniciar con PM2
pm2 start ecosystem.config.js

# Guardar configuración
pm2 save
pm2 startup
```

### ecosystem.config.js

```javascript
module.exports = {
  apps: [{
    name: 'api-transcricao',
    script: 'gunicorn',
    args: '-w 4 -b 0.0.0.0:4002 main:app',
    interpreter: 'python3',
    env: {
      PORT: 4002,
      TZ: 'America/Sao_Paulo'
    }
  }]
};
```

---

## 🔒 Seguridad

- ✅ Validación de tipos de archivo
- ✅ Límite de tamaño de upload
- ✅ Sanitización de URLs
- ✅ Autenticación Bearer Token (opcional)
- ✅ Limpieza de archivos temporales

---

## 🤝 Contribución

1. Fork el repositorio
2. Crea tu rama (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -am 'Agregar nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo licencia MIT.

---

<div align="center">

**Desarrollado con ❤️ para Multiflow**

[⬆ Volver arriba](#️-multiflow-api-transcripción---speech-to-text)

</div>
