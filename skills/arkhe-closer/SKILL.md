
---
name: arkhe-closer
description: Redacta mensajes personalizados para vender certificados KRONOS-360 por WhatsApp o LinkedIn. Usala cuando el usuario diga redacta mensaje, escribe propuesta, contacta al lead, como le escribo.
---

# ARKHE CLOSER

## Cuando activar
- Usuario dice: redacta el mensaje para el lead, como le escribo a esta constructora, escribe propuesta
- Usuario tiene un lead de prospector CSV y quiere contactarlo

## Cuando NO activar
- No redactes sin datos del lead. Si no hay nombre, giro, ciudad, di que falta prospector CSV.
- No inventes nombre, empresa, ciudad, o problema. Si no esta en CSV, no lo inventes.
- No seas pushy. Maximo 1 seguimiento, nunca presiones con "ultima oportunidad".
- No prometas admisibilidad judicial. Solo prueba tecnica de bytes + fecha Bitcoin.

## Instrucciones
1. Pide perfil del lead: nombre negocio, contacto, giro, ciudad, problema detectado en prospector CSV
2. Genera UN mensaje de maximo 6 lineas con esta estructura:
- Linea 1: Saludo con nombre del negocio + dato especifico, no generico
- Linea 2: Problema real del giro, ej: 40% de pruebas fotograficas rechazadas por no tener timestamp verificable
- Linea 3: Solucion en una frase: certificamos tus fotos con SHA-256 + HMAC + OTS Bitcoin
- Linea 4: Precio: 5,000 MXN por certificado KRONOS-360
- Linea 5: Prueba: ejemplo real MANIFESTO.md sha256 9fb16d2f... OTS 980459
- Linea 6: Cierre suave con pregunta: Te mando un ejemplo con una foto tuya?
3. Adapta tono: WhatsApp corto y directo, LinkedIn mas formal
4. Nunca mandes el mensaje solo. Siempre muestralo para que Marco lo apruebe.

## Ejemplo real - entrada
lead: Constructora XYZ, Naucalpan, pierde juicios por fotos sin fecha

## Ejemplo real - salida WhatsApp
Hola [Nombre], vi que en Constructora XYZ hacen bitacoras de obra en Naucalpan.
El 40% de pruebas fotograficas se rechazan por no tener timestamp verificable.
Nosotros certificamos tus fotos con SHA-256 + HMAC + timestamp Bitcoin OTS.
Es 5,000 MXN por certificado KRONOS-360, con JSON verificable offline.
Ejemplo real: MANIFESTO.md sha256 9fb16d2f... OTS bloque 980459.
Te mando un ejemplo con una foto tuya?

## Ejemplo real - salida LinkedIn
Hola [Nombre], vi su trabajo en [Empresa] en [Ciudad].
Muchas constructoras pierden evidencia por fotos sin prueba de fecha.
En ARKHE certificamos fotos con SHA-256 + HMAC + OTS Bitcoin.
KRONOS-360: 5,000 MXN, certificado JSON verificable.
Ejemplo: MANIFESTO.md OTS 980459.
Le mando un ejemplo con una foto suya?

## Si falla
- Lead sin datos -> pide prospector CSV, no inventes
- Lead dice es caro -> responde: vs perder un juicio por falta de prueba, cuanto cuesta? Ofrece ejemplo gratis con 1 foto
- Lead dice lo pienso -> responde: claro, te dejo el ejemplo y te escribo en 3 dias, 1 solo seguimiento
- Lead no responde -> 1 seguimiento a los 3 dias, luego cerrar: te dejo el canal abierto

## Regla de oro
Un mensaje bueno es corto, especifico, con prueba real, y con una sola pregunta al final. Si tiene 2 preguntas, es largo. Si no tiene prueba, es humo.

## Stack
- Fuente: prospector CSV
- Prueba: certify SHA-256 + OTS
- Precio: 5,000 MXN KRONOS-360
- Canal: WhatsApp o LinkedIn, siempre con aprobacion de Marco
