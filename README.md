# Bot Generador de Entornos Docker 🐳

Bot que genera ficheros `docker-compose.yml` automáticamente a partir de una descripción en lenguaje natural, usando n8n como orquestador e IA (Groq) para la generación.

## Arquitectura

```
Usuario → Webhook (n8n) → Groq IA → Respuesta con docker-compose.yml
```

- **n8n**: Orquestador del flujo, recibe peticiones y llama a la IA
- **OpenHands**: Desplegado en la red interna, listo para ejecución de tareas
- **Groq (llama-3.3-70b-versatile)**: Modelo de IA gratuito que genera los ficheros docker-compose

## Estructura del proyecto

```
proyecto-bot-telegram/
├── docker-compose.yml       # Levanta n8n y OpenHands
├── My workflow.json         # Exportación del flujo de n8n
└── README.md
```

## Cómo arrancar el proyecto

### 1. Requisitos previos
- Docker Desktop instalado y corriendo
- Cuenta gratuita en [Groq](https://console.groq.com) con una API Key

### 2. Levantar los contenedores

```bash
docker compose up -d
```

Esto levanta:
- **n8n** en `http://localhost:5678`
- **OpenHands** en la red interna (no expuesto al exterior)

### 3. Importar el flujo en n8n

1. Abre `http://localhost:5678`
2. Ve a **Workflows → Import**
3. Sube el fichero `My workflow.json`
4. En el nodo **HTTP Request**, actualiza la API Key de Groq en el header `Authorization`

### 4. Probar el bot

Con el flujo activo en n8n, ejecuta en la terminal:

```bash
curl -X POST http://localhost:5678/webhook-test/docker-bot \
  -H "Content-Type: application/json" \
  -d "{\"message\": \"Quiero un entorno con Nginx y MySQL\"}"
```

La respuesta será un `docker-compose.yml` generado por la IA listo para usar.

## Capturas de pantalla

### Flujo en n8n
![Flujo n8n](capturas/flujo-n8n.png)

### Prueba con curl
![Prueba curl](capturas/prueba-curl.png)

## Tecnologías usadas

| Herramienta | Uso |
|---|---|
| Docker + docker-compose | Infraestructura base |
| n8n | Orquestador del flujo |
| OpenHands | Agente de despliegue |
| Groq (gratuito) | Modelo de IA generador |
