# Fase 1 - HTTP HTTPS TCP UDP
- IP es la direccion, puerto es la puerta, protocolo es como se habla
- TCP confiable y en orden, confirma paquetes; UDP rapido sin confirmacion
- HTTP puerto 80 texto plano; HTTPS puerto 443 cifrado
- curl -I https://example.com dio HTTP/2 200 cifrado puerto 443
- curl -I http://example.com dio HTTP/1.1 200 OK texto plano puerto 80
- CCTV: panel DVR HTTP 80 HTTPS 443, video RTSP 554; DNS usa UDP puerto 53
