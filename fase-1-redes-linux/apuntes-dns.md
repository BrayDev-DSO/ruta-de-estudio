# Fase 1 - DNS
DNS traduce nombres a IP: nombre entra, IP sale
Registro A es IPv4, registro AAAA es IPv6
DNS usa el puerto 53
ping google.com resolvio a 192.178.56.174, 0% de perdida
nslookup google.com: servidor 8.8.8.8, respuesta 192.178.52.206
Google tiene muchos servidores, la IP puede cambiar
Diagnostico: ping 8.8.8.8 OK y ping google.com falla = problema DNS
