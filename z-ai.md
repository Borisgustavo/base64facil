# Z.AI API Documentation

## API Endpoint

```
https://api.z.ai/api/paas/v4
```

## Authentication

La API de Z.AI usa autenticación HTTP Bearer estándar.

```
Authorization: Bearer ZAI_API_KEY
```

### Tu API Key

```
TU_API_KEY_AQUI
```

> **Nota**: Reemplaza `TU_API_KEY_AQUI` con tu API key real de [Z.AI API Keys Page](https://platform.z.ai/)

## Modelos Disponibles

- `glm-4.7` (modelo principal recomendado)

## Ejemplos de Uso

### cURL

```bash
curl -X POST "https://api.z.ai/api/paas/v4/chat/completions" \
-H "Content-Type: application/json" \
-H "Accept-Language: es-ES,es" \
-H "Authorization: Bearer TU_API_KEY_AQUI" \
-d '{
    "model": "glm-4.7",
    "messages": [
        {
            "role": "system",
            "content": "Eres un asistente de IA útil."
        },
        {
            "role": "user",
            "content": "Hola, ¿quién eres?"
        }
    ],
    "temperature": 1.0,
    "stream": true
}'
```

### Python SDK

#### Instalación

```bash
pip install zai-sdk
```

#### Ejemplo

```python
from zai import ZaiClient

# Inicializar cliente
client = ZaiClient(api_key="TU_API_KEY_AQUI")

# Crear solicitud de chat
response = client.chat.completions.create(
    model="glm-4.7",
    messages=[
        {
            "role": "system",
            "content": "Eres un asistente de IA útil."
        },
        {
            "role": "user",
            "content": "Hola, ¿quién eres?"
        }
    ]
)

# Obtener respuesta
print(response.choices[0].message.content)
```

### Python con OpenAI SDK

```bash
pip install --upgrade 'openai>=1.0'
```

```python
from openai import OpenAI

client = OpenAI(
    api_key="TU_API_KEY_AQUI",
    base_url="https://api.z.ai/api/paas/v4/"
)

completion = client.chat.completions.create(
    model="glm-4.7",
    messages=[
        {"role": "system", "content": "Eres un asistente creativo e inteligente"},
        {"role": "user", "content": "Hola, preséntate."}
    ]
)

print(completion.choices[0].message.content)
```

### Node.js con OpenAI SDK

```bash
npm install openai
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
    apiKey: "TU_API_KEY_AQUI",
    baseURL: "https://api.z.ai/api/paas/v4/"
});

async function main() {
    const completion = await client.chat.completions.create({
        model: "glm-4.7",
        messages: [
            { role: "system", content: "Eres un asistente de IA útil." },
            { role: "user", content: "Hola, preséntate." }
        ]
    });

    console.log(completion.choices[0].message.content);
}

main();
```

## Parámetros del Chat Completion

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `model` | string | Modelo a usar (ej: `glm-4.7`) |
| `messages` | array | Array de mensajes del chat |
| `temperature` | number | Control de aleatoriedad (0-2), default: 1.0 |
| `stream` | boolean | Si usar streaming, default: false |

### Estructura de Mensajes

```json
{
    "role": "system|user|assistant",
    "content": "contenido del mensaje"
}
```

## Códigos de Estado HTTP

| Código | Descripción |
|--------|-------------|
| 200 | Éxito |
| 401 | No autenticado (API key inválida) |
| 429 | Demasiadas solicitudes (Rate limit) |
| 500 | Error interno del servidor |

## Enlaces Útiles

- [Documentación Oficial](https://docs.z.ai/)
- [API Keys](https://platform.z.ai/)
- [Playground](https://platform.z.ai/playground)

## Notas

- La API key debe mantenerse segura y no compartirse públicamente
- Usa variables de entorno para almacenar la API key en producción
- El endpoint base es compatible con el SDK de OpenAI
