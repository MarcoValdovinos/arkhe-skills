---
name: arkhe-certify
description: Genera certificados de autoría criptográfica SHA-256 para cualquier archivo, siguiendo el protocolo ARKHE ZERO (Pacto 51/49). Úsala cuando el usuario diga certifica, firma, hash, prueba de autoría, certificado.
---

# ARKHE CERTIFY

## Cuándo activar
- Usuario dice: certifica, firma este archivo, genera hash, prueba de autoría
- Usuario quiere probar que un archivo no cambió

## Cuándo NO activar
- No certifiques si el archivo no existe
- No inventes hashes
- Nunca pidas llave privada. Solo llave pública.

## Instrucciones
1. Verifica que el archivo existe: ls -lh <archivo>
2. Calcula hash: sha256sum <archivo>
3. Si existe .sig, verifica: gpg --verify <archivo>.sig <archivo>
4. Si existe .ots, verifica: ots verify <archivo>.ots
5. Genera JSON <archivo>.cert.json

## Ejemplo real - entrada
certifica MANIFESTO.md

## Ejemplo real - salida
archivo: MANIFESTO.md
sha256: 9fb16d2f37b3516ad4786171a8a9ae34bec34e00949ddc0dc9a475abb41b634d
autor: Marco Antonio Rojas Valdovinos
pacto: 51% Humano / 49% IA
gpg: Good signature from ARKHE-CI-SIGN B4556FCE61AF185A04D860C03C38B6C60B799E00
ots: BitcoinBlockHeaderAttestation(980459)
veredicto: OK - bytes intactos, firma valida, timestamp Bitcoin confirmado

## Si falla
- BAD signature -> NO usar como evidencia
- MISMATCH -> hash viejo por revision C2, verifica sidecar .sha256 directo
- No public key -> falta importar llave publica y comparar fingerprint

## Regla de oro
Un hash prueba bytes, una firma prueba llave, un OTS prueba fecha Bitcoin. No prueba autor civil ni admisibilidad judicial. Si es legal, di: consulta a un abogado.

