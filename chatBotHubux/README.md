# ChatBot Hubux (n8n + Telegram + MCP)

## 1. Descripcin general
Este proyecto implementa un chatbot operativo para **gestin de reservas de salas y espacios** en Hubux, sobre n8n.

El bot atiende por Telegram y permite:
- Consultar salas.
- Validar disponibilidad.
- Crear reservas con flujo de borrador + confirmacin.
- Editar reservas.
- Cancelar reservas.
- Solicitar cesin de reservas ocupadas.
- Listar reservas del usuario.
- Reportar daos.

La solucin est separada en:
- **Workflow principal**: conversacin, verificacin de usuario, contexto y agente IA.
- **Workflow MCP**: exposicin de herramientas para el agente.
- **Subworkflows**: lgica operativa por caso de uso.

---

## 2. Estructura del proyecto

```text
chatBotHubux/
  workflow principal.json
  workflow  mcp.json
  subworkflows/
    Confirmar reserva pendiente.json
    Consultar salas.json
    Crear reserva.json
    Editar reservas.json
    Eliminar reservas.json
    Guardar borrador reserva.json
    Guardar_conflicto_cesion.json
    Listar mis reservas.json
    Reportar daos.json
    Responder transferencia callback.json
    Solicitar reserva ocupada.json
```

---

## 3. Arquitectura funcional

### 3.1 Flujo principal (`workflow principal.json`)
Responsabilidades:
- Recibir mensajes/callbacks de Telegram.
- Verificar identidad del usuario contra BD.
- Manejar estados temporales en Redis (`verify_step`, `pending_phone`).
- Preclasificar mensajes (saludo, proceso, operativo).
- Preparar contexto para el agente (IDs, borrador pendiente, conflicto pendiente).
- Llamar al **AI Agent** que consume herramientas va MCP.

Componentes clave:
- `telegramTrigger` para entrada.
- Redis para estado de verificacin y contexto temporal.
- Postgres para buscar/vincular usuario.
- Agente IA con modelo Gemini.
- Cliente MCP 

### 3.2 Capa de herramientas (`workflow  mcp.json`)
Este workflow publica tools para que el agente ejecute acciones reales sin tocar directamente backend/BD.

Tools expuestas:
- `Consultar_salas`
- `Guardar_borrador_reserva`
- `Confirmar_reserva_pendiente`
- `Listar_reservas`
- `Editar_reservas`
- `Eliminar_reservas`
- `Solicitar_cesion`
- `Guardar_conflicto_cesion`
- `Reportar_dano`

### 3.3 Subworkflows operativos
Cada archivo en `subworkflows/` implementa un caso de negocio con validaciones y respuesta normalizada.

---

## 4. Flujo de negocio recomendado

### Crear reserva (ruta segura)
1. Resolver sala oficial.
2. Validar horario.
3. Guardar borrador (`Guardar borrador reserva`).
4. Pedir confirmacin al usuario.
5. Confirmar y crear (`Confirmar reserva pendiente` -> `Crear reserva`).

### Editar/Cancelar/Ceder
- Primero identificar reserva exacta (cuando haga falta, listar reservas).
- Confirmar intencin del usuario.
- Ejecutar subworkflow correspondiente.

### Conflicto por horario ocupado
- Guardar contexto de conflicto (`Guardar_conflicto_cesion`).
- Ofrecer: nuevo horario o solicitud de cesin.

---

## 5. Descripcin de subworkflows

### `Consultar salas.json`
- Consulta backend de salas.
- Normaliza respuesta para el agente.

### `Guardar borrador reserva.json`
- Guarda propuesta de reserva en Redis.
- Responde xito/conflicto/error.

### `Confirmar reserva pendiente.json`
- Lee borrador en Redis.
- Revalida y ejecuta creacin final.
- Limpia borrador al completar.

### `Crear reserva.json`
- Enva POST de creacin de reserva al backend.
- Devuelve resumen de xito o mensajes de error de negocio.

### `Listar mis reservas.json`
- Consulta reservas activas por usuario.
- Formatea salida lista para mensaje final.

### `Editar reservas.json`
- Valida cambios, solicita confirmacin si aplica.
- Ejecuta edicin en backend.

### `Eliminar reservas.json`
- Valida datos mnimos + confirmacin.
- Ejecuta cancelacin.

### `Solicitar reserva ocupada.json`
- Genera solicitud de cesin sobre reserva ocupada.
- Si hay Telegram del dueo, dispara notificacin.

### `Guardar_conflicto_cesion.json`
- Persiste en Redis el conflicto detectado.
- Permite continuar flujo de cesin sin pedir IDs al usuario.

### `Responder transferencia callback.json`
- Maneja callbacks de Telegram para aceptar/rechazar transferencia.
- Notifica a solicitante y dueo.

### `Reportar daos.json`
- Enva reporte asociado a reserva.
- Devuelve estado y mensaje normalizado.

---

## 6. Estados en Redis

Llaves observadas en el proyecto:
- `verify_step:{chat_id}`
- `pending_phone:{chat_id}`
- `hubux:reservation_draft:{chat_id}`
- `hubux:transfer_conflict:{chat_id}`

Uso:
- Control del onboarding/verificacin por Telegram.
- Persistencia temporal de borradores y conflictos conversacionales.

---

## 7. Dependencias tcnicas
- n8n (instancia con soporte de nodos LangChain/MCP).
- Telegram Bot API (credenciales de n8n).
- Postgres (tabla `users` y consultas de reservas segn subworkflow).
- Redis (estado conversacional).
- Backend Hubux API (`/api/...`).
- Modelo LLM Gemini configurado en n8n.

---

## 8. Configuracin mnima antes de usar

1. Importar en n8n:
- `workflow principal.json`
- `workflow  mcp.json`
- Todos los JSON de `subworkflows/`

2. Configurar credenciales en n8n:
- Telegram
- Redis
- Postgres
- LLM (Gemini)

3. Verificar URL MCP en workflow principal:
- `https://n8n.ia-academy.com.co/mcp/chat_bot`

4. Revisar endpoints de backend en subworkflows HTTP.

5. Revisar timezone operacional:
- `America/Bogota`

---

## 9. Seguridad y publicacin en GitHub

### Regla principal
No subir credenciales reales, tokens, secrets ni claves de API.

### Estado actual de este repositorio
Se reemplazaron secretos hardcodeados por placeholder:
- `REEMPLAZAR_CON_SECRETO_SEGURO`

### Recomendaciones obligatorias
- Mantener secretos en variables de entorno/credenciales de n8n, nunca en JSON.
- Rotar cualquier token que haya estado expuesto previamente.
- Agregar un checklist de revisin previa a commit:
  - Buscar `Bearer `
  - Buscar `api_key`, `secret`, `token`, `password`
  - Buscar URLs internas sensibles

---

## 10. Troubleshooting rpido

### Usuario no pasa verificacion
- Revisar llaves `verify_step` y `pending_phone` en Redis.
- Verificar consultas Postgres de vinculacin por `telegram_id`/`phone_number`.

### El agente no ejecuta tools
- Verificar que `workflow  mcp.json` est activo.
- Verificar endpoint MCP y conexin desde el workflow principal.

### Reserva no se confirma
- Revisar existencia de `hubux:reservation_draft:{chat_id}`.
- Revisar salida de `Confirmar reserva pendiente` y `Crear reserva`.

### Solicitud de cesin no avanza
- Revisar `hubux:transfer_conflict:{chat_id}`.
- Validar callback data de Telegram (`transfer_*`).

---

## 11. Buenas prcticas de mantenimiento
- Mantener validaciones de negocio en subworkflows (no en mensajes libres).
- Evitar duplicar reglas entre prompt del agente y lgica tcnica.
- Versionar cambios grandes por flujo (principal, MCP, subworkflow especfico).
- Documentar cada nuevo nodo HTTP (endpoint, payload esperado, errores conocidos).

---

## 12. Nota de operacin
Este proyecto est orientado a operacin real de reservas. Cualquier cambio en:
- estructura de payload,
- reglas de confirmacin,
- manejo de conflictos,

puede impactar directamente la experiencia del usuario y la consistencia de la agenda. Se recomienda probar en entorno de staging antes de produccin.