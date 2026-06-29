# Voicebox local setup

## Proyecto

```bash
cd "/Users/minimacm4/Documents/IA/Voice Clone/voicebox"
```

## Servicios

Backend FastAPI:

```bash
backend/venv/bin/uvicorn backend.main:app --host 127.0.0.1 --port 17493
```

Frontend web:

```bash
cd app
bun run dev --host 127.0.0.1 --port 4174
```

Abrir:

- App: http://127.0.0.1:4174/
- API docs: http://127.0.0.1:17493/docs
- Health: http://127.0.0.1:17493/health

## Estado validado en esta maquina

- Python 3.12 instalado con Homebrew: `/opt/homebrew/bin/python3.12`
- Venv del backend creado en `backend/venv`
- Backend validado con MLX/MPS en Apple Silicon
- CORS habilitado para `http://127.0.0.1:4174` y `http://localhost:4174`
- Transcripcion validada con Whisper Base
- Share button agregado al reproductor global de audio
- El modal `Create Voice` abre por defecto en `Upload` para evitar el error inmediato de microfono en el browser integrado

## Dependencias sensibles

Si la transcripcion falla por dependencias MLX, revisar que esten estas:

```bash
backend/venv/bin/pip install --no-deps mlx-lm==0.31.1
backend/venv/bin/pip install sounddevice==0.5.3
```

## Flujo recomendado

1. Abrir la app local.
2. Crear un perfil con `Create Voice`.
3. Usar varias muestras limpias de la misma persona.
4. Completar `Reference Text` con el texto exacto del audio.
5. Elegir `Spanish`.
6. Probar `Qwen3-TTS 1.7B` como motor base.
7. Generar una prueba corta antes de pasar a textos largos.

Los modelos se descargan desde Hugging Face en el primer uso del motor elegido.
