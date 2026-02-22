DESAFÍO: NAVEGACIÓN POR LA RED – FAMILIA PÉREZ

1. Introducción

En este laboratorio se diseñó e implementó una red doméstica completa en Cisco Packet Tracer que permite a la familia Pérez navegar por el sitio web disneyplus.com desde diferentes dispositivos.

La solución integra una red LAN, una WLAN y una red WAN simulada mediante Cloud-PT, además de un servidor remoto que representa el centro de datos de Disney+.



2. Análisis del Problema

La familia Pérez necesita:
	•	Conectividad cableada e inalámbrica.
	•	Acceso a Internet.
	•	Comunicación con un servidor remoto.
	•	Validación técnica del flujo de datos.



3. Topología Implementada

Se implementó una topología en estrella extendida compuesta por:

Red LAN:
	•	PC conectada a Switch.
	•	Switch conectado al Router principal.
	•	Access Point conectado al Switch.
	•	Smartphone y Laptop conectados vía WLAN.

Red WAN:
	•	Router doméstico conectado a un segundo router.
	•	Conexión hacia Cloud-PT que simula Internet.

Centro de Datos:
	•	Router conectado a Switch.
	•	Switch conectado al Server.

Esta estructura permite separar la red interna de la red pública simulando un entorno real.



4. Elementos de Red

PC – Dispositivo cableado.
Laptop – Dispositivo inalámbrico.
Smartphone – Dispositivo inalámbrico.
Switch – Conecta dispositivos dentro de la LAN.
Access Point – Permite conexión WLAN.
Router doméstico – Interconecta LAN y WAN.
Router ISP – Simula proveedor de Internet.
Cloud-PT – Simula la red WAN.
Server – Representa el servicio Disney+.



5. Tipos de Red

LAN – Red local cableada.
WLAN – Red inalámbrica.
WAN – Red de área amplia simulada mediante Cloud-PT.



6. Arquitectura

Se utilizó arquitectura Cliente-Servidor.

Clientes:
	•	PC
	•	Laptop
	•	Smartphone

Servidor:
	•	Server-PT con servicio HTTP activo.


7. Protocolos Utilizados

HTTP – Navegación web
TCP – Transporte confiable
IP – Direccionamiento
Ethernet – Comunicación cableada
WiFi – Comunicación inalámbrica


8. Validación Técnica

Se verificó la comunicación mediante:
	•	Comando ping entre dispositivos.
	•	Acceso web al servidor.
	•	Modo simulación para observar encapsulamiento.

Se comprobó el funcionamiento correcto del modelo OSI en la transmisión de datos.



9. Desafíos Encontrados
	•	Configuración inicial de interfaces.
	•	Enrutamiento entre routers.
	•	Asignación correcta de gateway.

Los problemas se resolvieron revisando direccionamiento IP y estado de interfaces.



10. Conclusión

La implementación demuestra cómo una red doméstica puede integrarse con servicios en la nube utilizando una arquitectura estructurada.

El uso de routers separados para LAN y WAN permitió simular de forma más realista la conexión a Internet.

La validación confirmó el correcto funcionamiento de los protocolos del modelo OSI y TCP/IP.
