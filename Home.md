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

c.


## Preguntas diseño estructurado

* Cuantas subnets necesitaron?

* Cuantos dispositivos/interfaces una subnet dada requiere?

* Cuantos dispositivos/interfaces hacen parte de la subnet?

* Que partes de tu network usan direcciones privadas y que partes usan direcciones publicas?

* Dónde deberían conservarse las direcciones?

* Cómo se asignarán las direcciones de dispositivos/interfaces?


## Resultado y Analisis

corregir

La tabla de direccionamiento de la topología de red se completaría con la siguiente información:
-----------------------------------------------------------------------------------------------

| Dispositivo       | Interfaz | Dirección IP    | Máscara de subred | Gateway predeterminada |
|-------------------|----------|-----------------|-------------------|------------------------|
| Router 1          | Gig0/0   | 129.14.0.1      | 255.255.0.0       | -                      |
| Router 1          | Serial0/0| 11.131.5.1      | 255.255.255.252   | -                      |
| PC0               | VLAN 55  | 129.14.55.7     | 255.255.255.0     | 129.14.0.1             |
| PC1               | VLAN 40  | 129.14.40.8     | 255.255.255.0     | 129.14.0.1             |
| PC2               | VLAN 20  | 129.14.20.9     | 255.255.255.0     | 129.14.0.1             |
| PC3               | VLAN 35  | 129.14.35.10    | 255.255.255.0     | 129.14.0.1             |
| PC4               | VLAN 55  | 129.14.55.11    | 255.255.255.0     | 129.14.0.1             |
| PC5               | VLAN 40  | 129.14.40.12    | 255.255.255.0     | 129.14.0.1             |
| PC6               | VLAN 20  | 129.14.20.13    | 255.255.255.0     | 129.14.0.1             |
| PC7               | VLAN 35  | 129.14.35.14    | 255.255.255.0     | 129.14.0.1             |
| PC8               | VLAN 55  | 129.14.55.15    | 255.255.255.0     | 129.14.0.1             |
| PC9               | VLAN 40  | 129.14.40.16    | 255.255.255.0     | 129.14.0.1             |
| PC10              | VLAN 20  | 129.14.20.17    | 255.255.255.0     | 129.14.0.1             |
| PC11              | VLAN 35  | 129.14.35.18    | 255.255.255.0     | 129.14.0.1             |
| Smartphone        | VLAN 20  | 129.14.35.19    | 255.255.255.0     | 129.14.0.1             |
| Tablet Estudiante | VLAN 20  | 129.14.35.20    | 255.255.255.0     | 129.14.0.1             |
| Laptop Profesor   | VLAN 40  | 129.14.35.21    | 255.255.255.0     | 129.14.0.1             |
| Laptop Estudiante | VLAN 20  | 129.14.35.22    | 255.255.255.0     | 129.14.0.1             |
| Laptop Técnico    | VLAN 55  | 129.14.35.23    | 255.255.255.0     | 129.14.0.1             |
| Servidor DHCP     | VLAN 55  | 129.14.35.24    | 255.255.255.0     | 129.14.0.1             |
| SW1               | VLAN 99  | 129.14.99.2     | 255.255.255.0     | 129.14.0.1             |
| SW2               | VLAN 99  | 129.14.99.3     | 255.255.255.0     | 129.14.0.1             |
| SW3               | VLAN 99  | 129.14.99.4     | 255.255.255.0     | 129.14.0.1             |
| SW4               | VLAN 99  | 129.14.99.5     | 255.255.255.0     | 129.14.0.1             |
| Servidor DNS      | LAN      | 209.174.54.5    | 255.255.255.0     | 11.131.5.1             |
-----------------------------------------------------------------------------------------------



## Retos



## Conclusiones, recomendaciones y referencias



