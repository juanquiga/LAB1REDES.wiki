# Implementación de la Solución

## Topología Diseñada

La red fue estructurada de la siguiente manera:

- PC conectada a un switch.
- Access Point conectado al switch.
- Laptop y Smartphone conectados de forma inalámbrica.
- Switch conectado al router principal.
- Router principal conectado a un segundo router que simula el ISP.
- Conexión hacia Cloud-PT.
- Switch externo conectado a un servidor.

## Redes Utilizadas
Nosotros hicimos uso de dos redes principales, siendo la primera la del cliente, que en este caso es la de la familia Perez(LAN doméstica); y, por otro lado, tenemos la red del servidor, que como bien se menciona en el problema planteado, en este caso sería Disney Plus (LAN del servidor). Cabe aclarar que también está la red WAN, la cual simula el enlace entre los routers(router 3 y router 4)

## Configuración Realizada

Ahora, para la configuración de la IP de cada dispositivo, se asigno la siguiente ip al router 3, que es el que hace parte de la red de la familia Perez:
<img width="1035" height="723" alt="image" src="https://github.com/user-attachments/assets/8dcc3ae9-f4ed-4e66-9b9e-cce25dc9234f" />
Esta ip del router, es el gateway del pc, es decir, La IP de la interfaz LAN del router es el default gateway del PC.
<img width="1030" height="727" alt="image" src="https://github.com/user-attachments/assets/77d0928c-eb82-4df8-b41d-11c905d9cf9e" />
Esto mismo sucede con los dispositivos que se conectan de manera inalambrica, pues el gateway es el mismo.
Ahora, al router 4, se le asigno una IP muy diferente, para poder diferenciarlos:
<img width="1035" height="721" alt="image" src="https://github.com/user-attachments/assets/71032b44-e0fa-4c7b-b593-674086c41609" />
Por lo cual, la direccion IP ´de la interfaz  LAN del router es el default gateway del servidor, como se muestra a continuación.
<img width="1025" height="727" alt="image" src="https://github.com/user-attachments/assets/0fbe538c-5a64-44db-896d-c047c83dc8ed" />
Por ultimo, la red WAN, tambien tiene sus respectivas direcciones IP, las cuales son las que enlazan a los routers.
<img width="1035" height="728" alt="image" src="https://github.com/user-attachments/assets/77de26f4-c0cd-482c-9412-a187c7cd20af" />
<img width="1036" height="726" alt="image" src="https://github.com/user-attachments/assets/a86957ac-a18f-4cc7-8893-b09124add8f4" />
Es de suma importancia que se activaron ambos routers mediante la interfaz gráfica dándole on a port status. Y también es importante mencionar que, según lo mostrado, se configuraron rutas estaticas con tal de permitir la comunicacion entre las redes.
También, se activo el servicio http, para que el servidor pudiese responder a las peticiones web
<img width="1042" height="726" alt="image" src="https://github.com/user-attachments/assets/1355654a-a150-4145-9912-5dced156fa71" />

En resumen:

- Asignación de direcciones IP a cada dispositivo.
- Configuración de default gateway.
- Activación de interfaces en routers.
- Habilitación del servicio HTTP en el servidor.
 
La estructura permite separar la red interna de la red externa simulada.