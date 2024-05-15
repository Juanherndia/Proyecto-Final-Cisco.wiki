# Proyecto Final Redes y Comunicación de Datos – 2024-1

## Tabla de Contenidos
- 1. Introducción
     - Roles
     - Enfoque
     - Objetivos
     - Comparación
- 2. Herramientas 
- 3. Metodología
     - a. Selección de Topologías
     - b. Conexión de Dispositivos
     - c. Configuración y verificación del funcionamiento de la topología 
- 4. Preguntas diseño estructurado
- 5. Resultado y Análisis
- 6. Retos
- 7. Conclusiones, recomendaciones y referencias

## Roles

1. Rosario: Configuración de VLANs y Subredes
2. Juan Camilo: Documentación
3. Natalia: Tabla de direccionamiento para la topología, Desarrollo web y servidores

## Introducción
Este proyecto se enfoca en ampliar el conocimiento sobre los conceptos fundamentales de las redes LAN, WLAN, VLAN, IPv4 y Subneteo, así como en la creación y configuración de redes de área Campus y la interconexión WAN e IPv4 en entornos simulados mediante Packet Tracer. Se explorará detalladamente la configuración de servicios esenciales como DHCP y DNS, además del análisis del flujo de datos de diversos servicios a lo largo de la red. Este estudio proporcionará una comprensión práctica y detallada de los principios y operaciones de las redes informáticas, con aplicaciones específicas en la configuración y gestión de infraestructuras de red. Con este enfoque, los estudiantes podrán integrar y aplicar de manera efectiva los conocimientos adquiridos en la asignatura para diseñar y gestionar redes complejas en entornos simulados.

### Objetivos:
* Desarrollar un esquema de direccionamiento IPv4 para una topología de red propuesta mediante un diseño estructurado de red.
* Configurar y simular redes de área hogar, oficina y empresarial en Cisco Packet Tracer, utilizando tecnologías LAN y WLAN, así como la interconexión WAN e IPv4.
* Implementar servicios de direccionamiento IPv4, como DHCP y DNS, para garantizar la conectividad y la resolución de nombres en la red.
* Configurar servicios de enrutamiento, como EIGRP, para facilitar la comunicación entre redes IPv4 dentro de la topología.
* Implementar el servicio de traducción de direcciones de red (NAT) para permitir la comunicación entre redes privadas y públicas.
* Desarrollar y configurar un servicio de navegación basado en HTTP para el acceso a contenido web dentro de la red.
* Implementar aplicaciones de seguimiento remoto de pacientes, utilizando sockets para la comunicación entre dispositivos y servidores.
* Evaluar los resultados de la experimentación, plantear conclusiones utilizando el juicio de ingeniería y sustentar los resultados obtenidos, presentando documentación explicativa de la solución alcanzada.

## Comparación

* Los diseños de conexión LAN

Cabe aclarar que ambos diseños de conexión LAN presentan características y consideraciones únicas que se evalúan en función de los requisitos específicos y las limitaciones del entorno que se trabaje o maneje. El diseño de conexión LAN tradicional, como se observa en el primer caso, utiliza un enfoque de red plana donde todos los dispositivos están conectados a través de un solo dominio de difusión. Este diseño es relativamente simple de implementar y administrar, pero puede resultar en congestión de la red y una seguridad reducida debido a la falta de segmentación. Por otro lado, el diseño de conexión LAN jerárquica, representado en el segundo caso, emplea una estructura en capas con switches de acceso, distribución y núcleo. Este enfoque segmenta la red en dominios de difusión más pequeños, lo que mejora el rendimiento, la escalabilidad y la seguridad al limitar el alcance de las transmisiones de difusión y proporcionar puntos de control de acceso más granulares. Sin embargo, este diseño puede ser más complejo de configurar y mantener, y puede requerir una inversión inicial más alta en hardware. En última instancia, la elección entre estos diseños dependerá de factores como el tamaño y la complejidad de la red, los requisitos de rendimiento y seguridad, así como los recursos disponibles para la implementación y gestión.

## Herramientas:
Se utilizó el software Cisco Packet Tracer para diseñar y simular conexiones alámbricas e inalámbricas.


## Metodología

a. La topología del proyecto se centra en IPv4 debido a su amplia compatibilidad, facilidad de configuración y interoperabilidad con la infraestructura de red existente. IPv4, como el protocolo de red más utilizado, ofrece un espacio de direccionamiento adecuado y una amplia adopción en una variedad de dispositivos y sistemas. Esto simplifica la implementación y gestión de la red, garantizando una comunicación eficiente y confiable entre los dispositivos en toda la topología del proyecto.
### Topología
![topologia](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/5847ccb7-2399-4fed-8d41-c7b7ebddf473)


b.
## El proyecto fue configurado de la siguiente forma: 

# Configuración de la red doméstica:
El Home Gateway0 se conecta al ISP_MOVIS a través del puerto Fa0/0.
Se asigna al Home Gateway0 la dirección IP 200.190.3.2 con máscara de subred 255.255.255.0, con 200.190.3.1 como su Default Gateway.
Los dispositivos de la red doméstica se conectan al Home Gateway0 y reciben direcciones IP privadas dentro del rango 192.171.0.0/24.

# Configuración de la red del hospital:
Se configuran VLANs en los switches SW1 y SW2 para segmentar la red del hospital.
Los dispositivos del hospital se conectan a los switches en las VLANs correspondientes, como VLAN 20, VLAN 50, VLAN 55, etc.
Se asignan direcciones IP a los dispositivos según la VLAN a la que pertenecen, utilizando la información proporcionada en la tabla de enrutamiento.

# Conexión de los servidores:
Los servidores se conectan al switch SW0 en la LAN de servidores.
Cada servidor recibe una dirección IP dentro del rango 209.174.54.0/24, con 209.174.54.1 como Default Gateway.

# Interconexión de las redes:
Se establecen conexiones entre los routers y los ISP para proporcionar acceso a Internet.
Cada enlace entre los routers y los ISP tiene una dirección IP asignada de acuerdo con la información proporcionada en la tabla de enrutamiento.

# Configuración de los puertos y VLANs:
Se configuran los puertos de los switches para asignarlos a las VLANs correspondientes, como VLAN 20, VLAN 50, etc.
Se utilizan enlaces troncales 802.1q en algunos puertos para permitir el paso de varias VLANs a través de un solo enlace físico.


c.
# Funciona el NAT para la red hospital
![WhatsApp Image 2024-05-14 at 8 04 30 PM](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/e4f5e1d5-792e-4723-bcf1-1918c1e0c182)

# Como ingresar al controller
![WhatsApp Image 2024-05-14 at 8 04 31 PM](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/04c311ab-7a4a-482e-9cb3-7ce69eed4d57)

# Ping entre PC de Vlan distints
![WhatsApp Image 2024-05-14 at 8 04 31 PM (1)](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/8c3d0e47-4a9b-41dc-a37b-5975aafefde2)

![WhatsApp Image 2024-05-14 at 8 04 32 PM](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/5f881259-11f1-4954-8618-edf0866364a6)

# La red de casa esta funcionando
![WhatsApp Image 2024-05-14 at 8 04 31 PM (2)](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/7fdb1d64-5f52-4564-8e0e-7f03191ef6f0)

# Ping en el servidor
![WhatsApp Image 2024-05-14 at 8 04 32 PM (1)](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/a089a6ec-20bc-4c34-9a0d-e67c899fa25e)

# Funciona el NAT para la red hospital
![WhatsApp Image 2024-05-14 at 8 04 30 PM (1)](https://github.com/Juanherndia/Proyecto-Final-Cisco/assets/145281367/50544398-23fc-42ba-8680-d7435ee405a3)

## Preguntas diseño estructurado

* ¿Se requiere asignación dinámica y/o estática?¿Dónde?
Se requiere tanto asignación dinámica como estática. La asignación dinámica se utiliza en la red doméstica y en la red del hospital para asignar direcciones IP a los dispositivos automáticamente a través de DHCP. Por otro lado, la asignación estática se utiliza en dispositivos específicos, como servidores y dispositivos IoT, donde se asignan direcciones IP de forma manual. 
Se requiere asignación dinámica mediante DHCP en la red doméstica y en la red del hospital para asignar direcciones IP a los dispositivos automáticamente. Se utiliza asignación estática en servidores y routers para garantizar que tengan direcciones IP predefinidas y permanentes.

* ¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? 
La traducción de direcciones se realiza de forma dinámica mediante NAT en los routers ISP_MOVIS y ISP_CLARO para proporcionar acceso a Internet a los dispositivos de las redes internas, en el Home Gateway0 para proporcionar acceso a Internet a los dispositivos de la red doméstica.

* ¿En qué terminales se deben configurar los servicios requeridos?(Hint. DHCP, NAT. Recuerde quelas direcciones IP de las interfaces de los nodos intermedios y los servidores de la LAN Servers se asignan de forma manual).
Los servicios requeridos, como DHCP y NAT, se configuran en los routers y servidores mediante la línea de comandos (CLI) para garantizar un control preciso y una configuración detallada.

* Cuantas subnets necesitaron?
Se necesitaron múltiples subnets para las diferentes redes en el proyecto, incluyendo la red doméstica, la red del hospital, las VLANs y las subnets utilizadas para la conexión WAN.

* Cuantos dispositivos/interfaces una subnet dada requiere?
El número de dispositivos/interfaces requeridos en una subnet específica se configura según el número esperado de dispositivos que se conectarán a esa subnet y las políticas de direccionamiento de la red, pero por ejemplo los dispositivos PC1, PC2 y Wireless Patient2 están en la VLAN 20. Cada uno de estos dispositivos tiene una dirección IP dentro del rango 172.19.20.0/24, con una máscara de subred /24, esta subnet puede soportar hasta 254 direcciones IP disponibles para dispositivos/interfaces.

* Cuantos dispositivos/interfaces hacen parte de la subnet?

Subnet VLAN 20 (Hospital):
Dispositivos/interfaces: PC1, PC2, Wireless Patient2, Smartphone_Patient1
Total: 4 dispositivos/interfaces

Subnet VLAN 50 (Hospital):
Dispositivos/interfaces: PC3, PC4, Wireless Host_Doctor
Total: 3 dispositivos/interfaces

Subnet VLAN 60 (Hospital):
Dispositivos/interfaces: IP Phone0
Total: 1 dispositivo/interface

Subnet VLAN 55 (Hospital - Servidores):
Dispositivos/interfaces: DHCP_Server, Printer0
Total: 2 dispositivos/interfaces

Subnet SOHO:
Dispositivos/interfaces: Tracker, IoT1, IoT2, IoT3, Laptop1, PC_OF1, Printer_OF, Home Gateway0
Total: 8 dispositivos/interfaces

Subnet Servidores (LAN Servers):
Dispositivos/interfaces: Servidor DNS, Servidor Web, Servidor Tracker, SW0
Total: 4 dispositivos/interfaces

Sumando todos los dispositivos/interfaces en todas las subnets, obtenemos:
Total de dispositivos/interfaces = (4 + 3 + 1 + 2 + 8 + 4) = 22 dispositivos/interfaces

* Que partes de tu network usan direcciones privadas y que partes usan direcciones publicas?
Tenemos que: 
Las redes internas, incluyendo la red doméstica, del hospital, VLANs y subnets internas, utilizan direcciones IP privadas asignadas mediante DHCP.
Las conexiones a Internet a través de los routers ISP_MOVIS, ISP_NET y ISP_CLARO utilizan direcciones IP públicas estáticas configuradas manualmente en los routers.

Por ende las redes doméstica, del hospital, VLANs y subnets internas utilizan direcciones IP privadas, mientras que la conexión a Internet a través de los routers ISP_MOVIS, ISP_NET y ISP_CLARO utiliza direcciones IP públicas.

* Dónde deberían conservarse las direcciones?
Las direcciones IP privadas se conservan dentro de la red interna y se asignan dinámicamente mediante DHCP, mientras que las direcciones IP públicas se utilizan en la conexión a Internet a través de los routers ISP.


* Cómo se asignarán las direcciones de dispositivos/interfaces?
Las direcciones IP se asignarán dinámicamente a través de DHCP en la red doméstica y en la red del hospital para la mayoría de los dispositivos.
Las direcciones IP estáticas se asignarán manualmente a dispositivos específicos que requieran configuración permanente, como servidores y dispositivos IoT.

## Resultado y Análisis

Como resultado tenemos que el proyecto de red ha sido completado con éxito, logrando configurar una topología compleja que abarca una amplia gama de dispositivos y servicios de red. Se ha logrado implementar una infraestructura robusta que cumple con los objetivos planteados, centrándose en la configuración detallada de redes LAN, WLAN, VLAN, IPv4, y Subneteo.

Configuración de Dispositivos: Se ha configurado una variedad de dispositivos de red, incluyendo routers, switches, PCs, impresoras, servidores, teléfonos IP, entre otros. Cada dispositivo ha sido asignado a su respectiva VLAN y se le ha proporcionado una dirección IP única dentro de su subred.

Interconexión WAN: Se ha logrado establecer una conexión WAN entre los routers de los proveedores de servicios de Internet (ISP), permitiendo la comunicación entre las diferentes sedes de la organización y el acceso a Internet desde cualquier ubicación.

Servicios Esenciales Configurados: Se han configurado servicios esenciales como DHCP y DNS, lo que facilita la asignación dinámica de direcciones IP y la resolución de nombres en la red. Estos servicios son fundamentales para garantizar la conectividad y el funcionamiento adecuado de los dispositivos.

Implementación de NAT: Se ha implementado la traducción de direcciones de red (NAT) en los routers de los ISP, permitiendo que los dispositivos internos accedan a Internet utilizando direcciones IP privadas. Esto mejora la seguridad de la red al ocultar las direcciones IP internas de la red privada.

Segmentación de la Red en VLANs: La segmentación de la red en VLANs permite separar el tráfico de diferentes departamentos o funciones, mejorando así la seguridad y el rendimiento de la red.

Seguridad de la Red: Aunque se han implementado algunas medidas de seguridad como la segmentación de la red en VLANs, la configuración de servicios esenciales como DHCP y DNS, y la implementación de NAT, aún pueden existir vulnerabilidades en la red que podrían ser explotadas por posibles ataques. Se recomienda realizar una evaluación de seguridad exhaustiva y considerar la implementación de medidas adicionales como firewalls y sistemas de detección de intrusiones (IDS).

Podemos concluir que el proyecto ha logrado cumplir con los objetivos planteados, proporcionando una infraestructura de red sólida y bien estructurada.

La tabla de direccionamiento de la topología de red se completaría con la siguiente información:
-----------------------------------------------------------------------------------------------
| Dispositivo         | Interfaz | Dirección IP   | Máscara de subred | Gateway predeterminada |
|---------------------|----------|----------------|-------------------|------------------------|
| Router_Hospital     | S0/2/0   | 161.130.4.2    | 255.255.255.252  | -                      |
| Router_ISP_Movis    | S0/0/1/0| 11.131.5.1      | 255.255.255.252  | -                      |
| Router_ISP_Net      | S0/3/0   | 11.131.5.2      | 255.255.255.252  | -                      |
| Router_ISP_Claro    | S0/2/1   | 11.131.5.9      | 255.255.255.252  | -                      |
| PC1                 | VLAN 20  | 172.19.20.7     | 255.255.255.0    | 172.19.20.1            |
| PC2                 | VLAN 20  | 172.19.20.8     | 255.255.255.0    | 172.19.20.1            |
| PC3                 | VLAN 50  | 172.19.50.7     | 255.255.255.0    | 172.19.50.1            |
| PC4                 | VLAN 50  | 172.19.50.8     | 255.255.255.0    | 172.19.50.1            |
| IP_Phone0           | VLAN 60  | 172.19.60.7     | 255.255.255.0    | 172.19.60.1            |
| Printer0            | VLAN 55  | 172.19.55.7     | 255.255.255.0    | 172.19.55.1            |
| Wireless_Host_Doctor| VLAN 50  | 172.19.50.9     | 255.255.255.0    | 172.19.50.1            |
| Wireless_Patient2   | VLAN 20  | 172.19.20.9     | 255.255.255.0    | 172.19.20.1            |
| Smartphone_Patient1 | VLAN 20  | 172.19.20.10    | 255.255.255.0    | 172.19.20.1            |
| SW1                 | VLAN 99  | 172.19.99.2     | 255.255.255.0    | 172.19.99.1            |
| SW2                 | VLAN 99  | 172.19.99.3     | 255.255.255.0    | 172.19.99.1            |
| MLS                 | VLAN 99  | 172.19.99.4     | 255.255.255.0    | 172.19.99.1            |
| DHCP_Server         | VLAN 55  | 172.19.55.24    | 255.255.255.0    | 172.19.99.1            |
| Tracker             | SOHO     | 192.171.0.7     | 255.255.255.0    | 192.171.0.1            |
| IoT1                | SOHO     | 192.171.0.8     | 255.255.255.0    | 192.171.0.1            |
| IoT2                | SOHO     | 192.171.0.9     | 255.255.255.0    | 192.171.0.1            |
| IoT3                | SOHO     | 192.171.0.10    | 255.255.255.0    | 192.171.0.1 
| Laptop1             | SOHO     | 192.171.0.11    | 255.255.255.0    | 192.171.0.1            |
| PC_OF1              | SOHO     | 192.171.0.12    | 255.255.255.0    | 192.171.0.1            |
| Printer_OF          | SOHO     | 192.171.0.13    | 255.255.255.0    | 192.171.0.1            |
| Home Gateway0       | SOHO     | 200.190.3.2     | 255.255.255.0    | 200.190.3.1            |
| Servidor DNS        | LAN      | 209.174.54.5    | 255.255.255.0    | 209.174.54.1 
-----------------------------------------------------------------------------------------------


Video Guía: https://youtu.be/fjSaUp3rvTs?si=91ZPXUKxXhswGz56

## Retos
Durante la implementación del proyecto de red, se nos presentaron algunas dificultades, como fue la integración de los dispositivos y la configuración de los servicios en la topología de red de manera eficiente y segura. Uno de los problemas más destacados fue la dificultad para hacer funcionar adecuadamente los sockets en la configuración de la red. A pesar de nuestros esfuerzos por resolver este inconveniente, nos dimos cuenta de que su implementación no era viable en el tiempo asignado para el proyecto. Ante esta situación, tomamos la decisión de buscar alternativas y ajustar nuestra estrategia para cumplir con los objetivos del proyecto de la mejor manera posible.

Aunque el uso de sockets habría sido una solución ideal para ciertos aspectos de la red, como la comunicación entre dispositivos y la transferencia de datos, pudimos adaptarnos y encontrar otras formas de lograr funcionalidades similares utilizando tecnologías y protocolos disponibles en la infraestructura existente. Esto demuestra la importancia de la flexibilidad y la capacidad de adaptación en entornos de proyectos tecnológicos, donde es fundamental encontrar soluciones efectivas incluso ante obstáculos inesperados.


## Conclusiones, recomendaciones y referencias

Podemos concluir con que el proyecto de implementación de la red LAN/WLAN/VLAN e IPv4 en Packet Tracer ha sido una experiencia educativa valiosa que nos ha proporcionado una base sólida en redes, recomendamos aprender de los errores que cometimos y aprender mucho para cuando se realice el proyecto.

