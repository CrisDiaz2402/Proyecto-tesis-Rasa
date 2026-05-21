# Chatbot RASA — Ciencias de la Computación EPN - Prototipo 2

---

## Requisitos del sistema

- Python 3.8 o 3.10 (RASA no soporta Python 3.11+)
- pip
- virtualenv o conda
- Sistema operativo: Ubuntu 20.04/22.04 o Windows 10+ o Windows con WSL2

---

## Parte 1: Instalacion desde cero

### 1. Crear entorno virtual

```bash
python3.10 -m venv venv
source venv/bin/activate        # Linux / WSL
# venv\Scripts\activate         # Windows CMD
```

### 2. Instalar dependencias

```bash
pip install --upgrade pip
pip install rasa==3.6.20
```

> Si hay conflictos con `tensorflow` o `scipy`, usar:
> ```bash
> pip install rasa==3.6.20 --use-deprecated=legacy-resolver
> ```

### 3. Verificar instalacion

```bash
rasa --version
```

### 4. Clonar o crear la estructura del proyecto

Si se parte de cero:

```bash
rasa init --no-prompt
```

Esto genera la estructura base. Luego reemplazar los archivos con los del proyecto:

```
proyecto-rasa/
├── actions/
│   └── actions.py
├── data/
│   ├── nlu.yml
│   ├── stories.yml
│   └── rules.yml
├── tests/
│   └── test_stories.yml
├── config.yml
├── credentials.yml
├── domain.yml
└── endpoints.yml
```

### 5. Entrenar el modelo

```bash
rasa train
```

El modelo entrenado se guarda en `models/`. El proceso toma entre 2 y 10 minutos dependiendo del hardware.

### 6. Levantar el servidor

En una terminal: levantar el servidor REST de RASA

```bash
rasa run --enable-api --cors "*" --port 5005
```

En otra terminal (si se usan acciones personalizadas):

```bash
rasa run actions
```

### 7. Probar la conexion

```bash
curl -X POST http://localhost:5005/webhooks/rest/webhook \
  -H "Content-Type: application/json" \
  -d '{"sender": "test", "message": "hola"}'
```

Respuesta esperada:

```json
[{"recipient_id":"test","text":"¡Hola! Soy el Asistente de Ciencias de la Computación de la EPN..."}]
```

---

## Parte 2: Levantar un proyecto ya existente

### 1. Activar el entorno virtual

```bash
source venv/bin/activate        # Linux / WSL
# venv\Scripts\activate         # Windows CMD
```

### 2. Verificar que el modelo existe

```bash
ls models/
```

Si la carpeta esta vacia o no existe, entrenar primero:

```bash
rasa train
```

### 3. Levantar los servidores

Terminal 1 — servidor principal:

```bash
rasa run --enable-api --cors "*" --port 5005
```

Terminal 2 — servidor de acciones (si se usa `actions.py`):

```bash
rasa run actions
```

> En este proyecto `actions.py` esta vacio, por lo que el servidor de acciones es opcional.

---

## Endpoints disponibles

| Endpoint | Metodo | Descripcion |
|---|---|---|
| `/webhooks/rest/webhook` | POST | Enviar mensajes al bot |
| `/model/parse` | POST | Clasificar un mensaje sin responder |
| `/status` | GET | Estado del servidor |

### Cuerpo del request (REST webhook)

```json
{
  "sender": "usuario_123",
  "message": "que materias hay en primer semestre"
}
```

---

## Reentrenar el modelo

Cada vez que se modifique `nlu.yml`, `stories.yml`, `rules.yml` o `domain.yml`:

```bash
rasa train
```

Para validar los datos antes de entrenar:

```bash
rasa data validate
```

---

## Ejecutar pruebas

```bash
rasa test
```

Los resultados se generan en `results/`.

---

## Intents definidos

| Intent | Descripcion |
|---|---|
| `greet` | Saludo inicial |
| `goodbye` | Despedida |
| `preguntar_perfil` | Perfil y campo laboral de la carrera |
| `preguntar_plan_estudios` | Duracion, materias y semestres |
| `preguntar_requisitos_ingreso` | Requisitos para ingresar a la EPN |
| `preguntar_requisitos_graduacion` | Creditos, ingles, practicas |
| `preguntar_practicas` | Horas de practicas preprofesionales |
| `preguntar_documentos` | Formularios y documentos de graduacion |
| `preguntar_contacto` | Ubicacion, horario y correo |
| `out_of_scope` | Preguntas fuera del dominio |

---

## Notas tecnicas

- El canal habilitado es REST (`credentials.yml`). No se usa Telegram, Slack ni ningun otro canal.
- El `FallbackClassifier` tiene umbral de `0.70`. Mensajes con confianza menor activan `utter_default`.
- El `DIETClassifier` y `TEDPolicy` estan configurados con 100 epocas. Reducir a 50 si el entrenamiento es muy lento.
- `session_expiration_time` esta en 60 minutos.
- Modelo de lenguaje: espanol (`language: es`), sin transformers preentrenados.
