# Sistema agéntico de Contribuciones (n8n)

Proyecto integrador del curso **AI Automation Avanzado**. Es un sistema de agentes en n8n que ayuda a un
área de Control de Gestión a controlar el Impuesto Territorial (contribuciones de bienes raíces) de una
cartera inmobiliaria. Responde una pregunta: ¿se paga exactamente lo que corresponde por cada rol, a tiempo
y una sola vez?

> Esta es una **copia pública enmascarada**. Los datos son sintéticos y los identificadores de la empresa,
> los correos y los recursos de Microsoft 365 se reemplazaron por marcadores. Las credenciales nunca forman
> parte del export.

## Contenido

| Ruta | Qué es |
|---|---|
| `workflows/` | Workflows exportados de n8n, uno por hito |
| `datos_sinteticos/` | Maestro de roles ficticio con las alertas calculadas por fórmula |
| `docs/00_diseno_por_modulo.md` | Arquitectura y evolución de M1 a M11 |
| `docker-compose.yml` | n8n self-hosted |

## Levantar y probar

```bash
cp .env.example .env     # completar N8N_ENCRYPTION_KEY
docker compose up -d     # http://localhost:5678
```

1. Importar `workflows/m1_asesor_contribuciones.json`.
2. Subir `datos_sinteticos/maestro_contribuciones_ficticio.xlsx` a OneDrive y elegirlo en el nodo de Excel.
3. Cargar las credenciales de OpenAI y de Microsoft (Excel y Outlook) y reemplazar los marcadores
   `REEMPLAZAR_*`.
4. **Open chat**: "¿Qué roles tienen alertas? Prioriza lo que nos puede costar plata."

## Principios

- El modelo orquesta y redacta. **No calcula cifras**: las saca de herramientas deterministas.
- Herramientas de solo lectura. Toda alerta es una hipótesis hasta que una persona la confirma.
- Límite de 8 iteraciones por agente y log de supervisión en cada ejecución.
