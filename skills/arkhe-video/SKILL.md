---
name: arkhe-video
description: Forensic video generator with ffmpeg + SHA-256 + HMAC certification. Use when the user asks to create a slideshow, promotional video, or certify a video with cryptographic integrity. Runs 100% offline, no external APIs.
---

# ARKHE VIDEO

## When to activate
- User says: create video, slideshow, promo video, certify video, forensic video
- User gives images and wants a video with proof

## When NOT to activate
- Do NOT use external video APIs. Never call Runway, Pika, Veo, Sora.
- Do NOT create video if no images exist. First say images missing.
- Do NOT certify if ARKHE_SECRET is not set. First ask to export it.
- Do NOT invent SHA-256 or HMAC. Always compute them.

## Instructions
1. Check deps: ffmpeg --version, python3 --version
2. Check secret: echo $ARKHE_SECRET | wc -c - must be > 8, never print the secret
3. Create slideshow: python3 arkhe_video.py slideshow assets/*.png -o promo.mp4 --certify
4. Create title card: python3 arkhe_video.py title "ARKHE ZERO" -o title.mp4
5. Verify: python3 arkhe_video.py verify promo.mp4
6. Report: video path, SHA-256, HMAC, certificate path

## Real example - input
create video from foto1.png foto2.png, 4 seconds each, output promo.mp4

## Real example - commands
export ARKHE_SECRET='tu-secreto-solo-en-Termux-nunca-en-chat'
python3 skills/arkhe-video/arkhe_video.py slideshow foto1.png foto2.png -o promo.mp4 --certify
python3 skills/arkhe-video/arkhe_video.py verify promo.mp4

## Real example - output
video: promo.mp4
sha256: <calculado con sha256sum promo.mp4>
hmac_signature: <calculado con ARKHE_SECRET>
protocol: ARKHE-SENTINEL-v1
author: Marco Antonio Rojas Valdovinos
pacto: 51% Humano / 49% IA
certificate: promo.mp4.cert.json
veredicto: OK - video creado local, sin nube, verificable offline

## If it fails
- ffmpeg no encontrado -> pkg install ffmpeg
- ARKHE_SECRET no configurado -> export ARKHE_SECRET='...'
- Imagen no encontrada -> lista que imagen falta, no sigas
- HMAC mismatch en verify -> NO usar video, fue alterado o secreto distinto
- Never print ARKHE_SECRET in logs, errors, or chat. Redact as [REDACTED_KEY]

## Golden rule
Never call external video APIs. Use local ffmpeg + ARKHE SENTINEL HMAC. Faster, offline, auditable, reproducible on any device.

## Stack
- ffmpeg (local, no cloud)
- SHA-256 (integrity hash)
- HMAC-SHA256 (authorship signature)
- JSON certificate (shareable, verifiable offline)
