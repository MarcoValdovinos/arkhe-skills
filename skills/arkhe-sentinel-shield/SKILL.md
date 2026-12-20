---
name: arkhe-sentinel-shield
description: Consulta el estado en tiempo real de ARKHE SENTINEL, el cortafuegos forense para agentes de IA. Permite verificar si hay amenazas activas, cuántos ataques han sido bloqueados, y el estado del Hash Chain inmutable. Úsala cuando el usuario diga estado, seguridad, amenazas, ataques, shield, sentinel, cortafuegos.
---

# ARKHE SENTINEL SHIELD

## Cuándo activar
- Usuario pregunta: estado, seguridad, amenazas, ataques bloqueados, shield, sentinel, cortafuegos
- Usuario quiere saber si ARKHE SENTINEL esta vivo

## Cuándo NO activar
- No inventes ataques. Si no consultaste el endpoint, di que no consultaste.
- No pidas el token en el chat. El token solo vive en Termux como variable, nunca en chat.
- Nunca imprimas el token en logs, salida, o certificado. Redacta como [REDACTED_TOKEN]
- No digas "todo seguro" si el endpoint fallo. Di: no se pudo verificar.

## Instrucciones
1. Verifica que tienes token solo en entorno: echo $ARKHE_ADMIN_TOKEN | wc -c - debe ser > 8, nunca lo imprimas
2. Consulta: curl -s -H "X-Admin-Token: $ARKHE_ADMIN_TOKEN" https://arkhe-auth.onrender.com/v1/guard/logs
3. Si no hay token, consulta endpoint publico sin token si existe, o di que falta token en entorno
4. Interpreta: active_defense true es bueno. status BLOCKED son ataques detenidos. status ALLOWED son permitidos.
5. Reporta: total bloqueados, total permitidos, active_defense, estado Hash Chain, timestamp

## Ejemplo real - entrada
como esta mi sentinel? hay ataques?

## Ejemplo real - comandos
curl -s -H "X-Admin-Token: $ARKHE_ADMIN_TOKEN" https://arkhe-auth.onrender.com/v1/guard/logs | head -n 100

## Ejemplo real - salida
sentinel: ARKHE SENTINEL en vivo
endpoint: https://arkhe-auth.onrender.com/v1/guard/logs
active_defense: true
ataques_bloqueados: <numero real del endpoint>
permitidos: <numero real del endpoint>
hash_chain: <estado real del endpoint, OK o MISMATCH>
veredicto: OK - cortafuegos activo, Hash Chain intacto
veredicto si falla: NO VERIFICADO - endpoint no respondio, no inventar estado

## Si falla
- curl timeout / 502 / 503 -> Render esta dormido, espera 30 seg y reintenta, di que Render se desperto
- 401 / 403 -> token invalido o faltante, no inventes datos, pide rotar token en entorno
- Hash Chain MISMATCH -> di: cadena rota, no usar logs como evidencia hasta revisar
- Sin token -> di: falta ARKHE_ADMIN_TOKEN en entorno, no lo pegues en chat

## Regla de oro
Un estado de seguridad solo vale si viene del endpoint en ese momento. No uses capturas viejas. Si no lo consultaste ahora, di: no verificado.

## Stack
- Endpoint: https://arkhe-auth.onrender.com/v1/guard/logs
- Auth: header X-Admin-Token desde entorno, nunca en chat
- Interpretacion: BLOCKED = detenido, ALLOWED = permitido
- Hash Chain: prueba de que logs no fueron borrados
