# Navegación por la Red – Familia Pérez

## 1. Introducción

En el presente laboratorio se diseñó e implementó una red doméstica utilizando Cisco Packet Tracer, con el fin de permitir a la familia Pérez acceder al sitio web disneyplus.com desde diferentes dispositivos dentro del hogar.

La solución integra una red de área local (LAN), una red inalámbrica (WLAN) y una red de área amplia (WAN) simulada mediante el dispositivo Cloud-PT, así como un servidor remoto que representa el servicio en la nube.

El propósito fue demostrar técnicamente la comunicación de datos entre dispositivos locales y un servidor externo.

---

## 2. Descripción de la Topología

La topología implementada corresponde a una estructura en estrella extendida y se compone de tres segmentos principales:

### Red Local (LAN)
- PC conectada a un switch.
- Switch conectado al router principal.
- Access Point conectado al switch.
- Dispositivos inalámbricos (Laptop y Smartphone) conectados al Access Point.

### Red WAN
- El router doméstico se conecta a un segundo router que simula la red del proveedor de servicios.
- La comunicación hacia Internet se representa mediante el dispositivo Cloud-PT.

### Centro de Datos
- El segundo router se conecta a un switch.
- El switch se conecta al servidor que representa el servicio de Disney+.

Esta estructura permite separar claramente la red interna del hogar de la red externa simulada.

---

## 3. Elementos de Red Utilizados

- PC (dispositivo cableado)
- Laptop (dispositivo inalámbrico)
- Smartphone (dispositivo inalámbrico)
- Switch
- Access Point
- Router doméstico
- Router del proveedor (ISP)
- Cloud-PT
- Server-PT

Cada dispositivo cumple una función específica dentro del proceso de comunicación.

---

## 4. Tipos de Red Implementados

- LAN: Red cableada dentro del hogar.
- WLAN: Red inalámbrica mediante Access Point.
- WAN: Red de área amplia simulada a través del dispositivo Cloud-PT.

---

## 5. Arquitectura de Red

Se implementó una arquitectura Cliente-Servidor.

Los dispositivos finales (PC, Laptop y Smartphone) actúan como clientes, mientras que el Server-PT funciona como servidor con el servicio HTTP habilitado.

---

## 6. Protocolos Utilizados

Durante la comunicación se emplearon los siguientes protocolos:

- HTTP
- TCP
- IP
- Ethernet
- WiFi

Estos protocolos permiten el transporte adecuado de la información desde los dispositivos del hogar hasta el servidor remoto.

---

## 7. Validación de la Comunicación

La verificación del funcionamiento se realizó mediante:

- Pruebas con el comando ping para comprobar conectividad.
- Acceso al servidor mediante navegador web.
- Uso del modo simulación para observar el recorrido de los paquetes.

Se evidenció el correcto envío y recepción de datos entre la red local y el servidor remoto.

---

## 8. Dificultades Presentadas

Durante el desarrollo se presentaron inconvenientes relacionados con:

- Configuración inicial de direcciones IP.
- Definición del gateway predeterminado.
- Activación de interfaces en los routers.

Estos problemas fueron solucionados mediante revisión y ajuste de la configuración.

---

## 9. Conclusión

La solución implementada permitió integrar una red doméstica con servicios en la nube de manera funcional.

El uso de dos routers facilitó la simulación de una separación real entre la red local y la red del proveedor de Internet.

Las pruebas realizadas confirmaron el correcto funcionamiento de la comunicación de datos bajo el modelo OSI y el conjunto de protocolos TCP/IP.