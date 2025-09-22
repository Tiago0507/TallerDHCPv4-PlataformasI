# Taller DHCPv4

### Nombre de estudiante: Santiago Valencia García

### Código de estudiante: A00395902

### Profesor: Nicolás Javier Salazar Echeverry

### Fecha: 21 de septiembre de 2025

### Asignatura: Plataformas I

### Facultad Barberi de Ingeniería, Diseño y Ciencias Aplicadas

### Universidad Icesi. Cali, Valle del Cauca, Colombia

# Introducción

El presente informe detalla el proceso de configuración y validación de un entorno de red que implementa el servicio DHCPv4 con un agente de retransmisión (DHCP Relay). El objetivo es demostrar la asignación dinámica de direcciones IP a clientes que se encuentran en una subred distinta a la del servidor DHCP. Para ello, se realizan dos montajes prácticos: el primero utiliza un switch de capa 3 como dispositivo de enrutamiento y retransmisión, mientras que el segundo emplea un router para cumplir la misma función.

Se documentan los pasos de configuración de cada dispositivo, el análisis del tráfico de red capturado con Wireshark y la verificación del correcto funcionamiento del servicio en ambos escenarios.

# Desarrollo del Taller

## Equipos Usados en los Montajes

| **Dispositivo** | **Modelo / Serie** | **Características principales** |
| --- | --- | --- |
| **Switch Capa 3** | Cisco Catalyst 3650 (WS-C3650-24TS) | - 28 interfaces Gigabit Ethernet (24 puertos de acceso + uplinks)  - Licencia IP Services  - IOS-XE 03.07.05E  - 4 GB RAM, 2 MB NVRAM  - 1.6 GB Flash  - Soporte capa 3 completo |
| **Router** | Cisco ISR4321/K9 | - 2 interfaces Gigabit Ethernet  - 2 interfaces Serial  - IOS XE Version 03.16.04b.S (IOS 15.5(3)S4b)  - 4 GB RAM, 32 MB NVRAM  - 3.2 GB Flash  - Optimizado para entornos WAN/branch |
| **Clientes (PCs)** | Dell Optiplex 3060 Tower | - Factor de forma: Tower  - Procesadores Intel Core 8ª Gen (según configuración)  - 4–8 GB RAM típicamente  - Interfaces Ethernet 1 Gbps  - Usados como hosts clientes en la red |

## 1. Diseño de Direccionamiento IP

El primer paso para la implementación del taller es definir el esquema de direccionamiento IP que regirá la comunicación entre los componentes de la red. Se establecen dos redes lógicas principales: una para la interconexión entre el agente de retransmisión y el servidor, y otra para los clientes DHCP. La configuración elegida es la siguiente:

| **Componente** | **Rol en la Red** | **Subred** | **Dirección IP** | **Máscara y Prefijo** | **Gateway Asignado** |
| --- | --- | --- | --- | --- | --- |
| **Servidor DHCP** | Provee IPs dinámicas | Red de Interconexión | 10.0.0.2 (Estática) | 255.255.255.252 (/30) | 10.0.0.1 |
| **Relay (Switch L3 / Router)** | Interfaz lado Servidor | Red de Interconexión | 10.0.0.1 | 255.255.255.252 (/30) | N/A |
| **Relay (Switch L3 / Router)** | Interfaz lado Clientes | Red de Clientes | 192.168.10.1 | 255.255.255.0 (/24) | N/A |
| **Pool de Clientes DHCP** | Rango de IPs a asignar | Red de Clientes | 192.168.10.100 - 192.168.10.200 | 255.255.255.0 (/24) | 192.168.10.1 |

## 2. Configuración del Servidor DHCP

Para la implementación del servidor, se utiliza una máquina virtual con sistema operativo Ubuntu Server 22.04 (Jammy), gestionada a través de Vagrant.

### 2.1. Creación de la Máquina Virtual (Vagrant)

El servidor DHCP se instancia utilizando Vagrant con la siguiente configuración en el archivo `Vagrantfile`:

```bash
Vagrant.configure("2") do |config|
  config.vm.define "kea-dhcp-server" do |kea_dhcp_server|
    kea_dhcp_server.vm.box = "ubuntu/jammy64"
    kea_dhcp_server.vm.hostname = "kea-dhcp-server"
    kea_dhcp_server.vm.network "public_network", type: "dhcp"
    kea_dhcp_server.vm.provider "virtualbox" do |vb|
      vb.customize ["modifyvm", :id, "--memory", "512", "--cpus", "1", "--name", "kea-dhcp-server"]
    end
  end
end
```

Este script automatiza la creación de la máquina virtual, definiendo sus características básicas y la configuración de red inicial para facilitar su aprovisionamiento.

### 2.2. Asignación de IP Estática (Netplan)

Es necesario que el servidor DHCP posea una dirección IP estática para que el agente de retransmisión pueda localizarlo de manera predecible. La configuración se realiza a través de un archivo Netplan personalizado. A continuación, se detalla la configuración aplicada en el archivo `/etc/netplan/99-custom-config.yaml`:

```bash
network:
  version: 2
  ethernets:
    enp0s8:
      addresses:
        - 10.0.0.2/30
      gateway4: 10.0.0.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

**Explicación Detallada de la Configuración**

- `version: 2`: Especifica la versión de la sintaxis de Netplan que se está utilizando, siendo la 2 la estándar para sistemas modernos.
- `ethernets:`: Declara que se va a configurar una o más interfaces de red de tipo Ethernet.
- `enp0s8:`: Se trata del nombre de la interfaz de red específica que se configurará. Para identificarla, se seleccionó previamente el *Adaptador en modo puente* de VirtualBox, apagando la interfaz y verificando cuál pasaba al estado DOWN. Una vez identificada, se volvió a activar para garantizar la conexión con la red física del laboratorio.
- `addresses: [ - 10.0.0.2/30 ]`: Asigna a la interfaz `enp0s8` la dirección IP estática `10.0.0.2` con una máscara de subred de 30 bits (`255.255.255.252`), correspondiente a la red de interconexión definida en el diseño.
- `gateway4: 10.0.0.1`: Establece la puerta de enlace predeterminada para el servidor. Todo el tráfico destinado a redes externas será enviado a la dirección `10.0.0.1`, que corresponde a la interfaz del agente de retransmisión (Switch L3 o Router) en la misma subred.
- `nameservers: addresses: [8.8.8.8, 8.8.4.4]`: Configura los servidores DNS que utilizará el servidor para la resolución de nombres de dominio, permitiéndole tener conectividad a internet.

Esta configuración se aplica con el comando `sudo netplan apply`. Para comprobar que la configuración funciona, se usa el comando `ip a`, el cual permite evidenciar que ahora la máquina virtual tiene la dirección IP `10.0.0.2/30`.

![image.png](images/image.png)

### 2.3. Configuración del Servidor Kea DHCP

Una vez establecida la conectividad de red del servidor, se procede a configurar el demonio Kea DHCPv4. El archivo `/etc/kea/kea-dhcp4.conf` se modifica para definir los parámetros de operación del servicio.

```bash
{
"Dhcp4": {
    "interfaces-config": {
        "interfaces": [ "enp0s8" ]
    },

    "control-socket": {
        "socket-type": "unix",
        "socket-name": "/tmp/kea4-ctrl-socket"
    },

    "lease-database": {
        "type": "memfile",
        "lfc-interval": 3600
    },

    "expired-leases-processing": {
        "reclaim-timer-wait-time": 10,
        "flush-reclaimed-timer-wait-time": 25,
        "hold-reclaimed-time": 3600,
        "max-reclaim-leases": 100,
        "max-reclaim-time": 250,
        "unwarned-reclaim-cycles": 5
    },

    "renew-timer": 900,
    "rebind-timer": 1800,
    "valid-lifetime": 3600,

    "client-classes": [
        {
            "name": "voip",
            "test": "substring(option[60].hex,0,6) == 'Aastra'",
            "next-server": "192.0.2.254",
            "server-hostname": "hal9000",
            "boot-file-name": "/dev/null"
        }
    ],

    "subnet4": [
        {
            "subnet": "192.168.10.0/24",
            "pools": [
                { "pool": "192.168.10.100 - 192.168.10.200" }
            ],
            "option-data": [
                {
                    "name": "routers",
                    "data": "192.168.10.1"
                },
                {
                    "name": "domain-name-servers",
                    "data": "8.8.8.8, 8.8.4.4"
                }
            ]
        }
    ],

    "loggers": [
    {
        "name": "kea-dhcp4",
        "output_options": [
            {
                "output": "/var/log/kea-dhcp4.log"
            }
        ],
        "severity": "INFO",
        "debuglevel": 0
    }
  ]
}
}
```

**Explicación Detallada de la Configuración**

- `interfaces-config`: Especifica en qué interfaces de red debe escuchar el servidor Kea. Se configura `"interfaces": [ "enp0s8" ]` para que atienda exclusivamente las peticiones que lleguen a través de la red de interconexión.
- `lease-database`: Define cómo se almacenarán las concesiones de IPs. Se utiliza `"type": "memfile"` para un almacenamiento simple en memoria que persiste en un archivo CSV.
- `subnet4`: Es la sección principal donde se definen las redes que el servidor gestionará.
    - `"subnet": "192.168.10.0/24"`: Declara la red de clientes. Kea sabe que cualquier solicitud proveniente de esta subred (identificada por el `giaddr` que inserta el relay) debe ser gestionada por esta configuración.
    - `"pools"`: Define los rangos de direcciones IP disponibles para asignar. Se establece un único pool desde `192.168.10.100` hasta `192.168.10.200`.
    - `"option-data"`: Especifica las opciones DHCP adicionales que se entregarán a los clientes junto con su dirección IP.
        - `"routers"`: Informa al cliente cuál es su puerta de enlace predeterminada (`192.168.10.1`).
        - `"domain-name-servers"`: Proporciona a los clientes las direcciones de los servidores DNS.

Luego, se reinicia el servicio para aplicar los cambios y se valida que el servicio está corriendo con los comandos `sudo systemctl restart kea-dhcp4-server` y `sudo systemctl status kea-dhcp4-server`: 

# Montaje 1: DHCP Relay con Switch de Capa 3

| Componente | Dirección IP | Máscara/Prefijo | Gateway | Rango de IPs (si aplica) |
| --- | --- | --- | --- | --- |
| **Switch Capa 3** | 10.0.0.1 (VLAN20) | 255.255.255.252 (/30) | N/A | N/A |
| **Switch Capa 3** | 192.168.10.1 (VLAN10) | 255.255.255.0 (/24) | N/A | N/A |
| **Servidor DHCP** | 10.0.0.2 | 255.255.255.252 (/30) | 10.0.0.1 | N/A |
| **Red de Clientes** | 192.168.10.0 | 255.255.255.0 (/24) | 192.168.10.1 | 192.168.10.100 - 192.168.10.200 |

### 3.1. Imagen del Diagrama Físico del Montaje

![image.png](images/image%201.png)

### 3.2. Imagen del Diagrama de Distribución en Rack del Montaje

![image.png](images/image%202.png)

### 3.3. Configuración del Switch de Capa 3

Se aplica la siguiente configuración al switch para permitir el enrutamiento entre VLANs y la retransmisión de solicitudes DHCP. Esta configuración se aplica sobre la configuración que ya existía en el switch.

```bash
configure terminal

ip routing

vlan 10
 name Clientes
!
vlan 20
 name Servidor
exit

interface Vlan10
 description Gateway para Clientes
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.0.2
 no shutdown

interface Vlan20
 description Conexion al Servidor DHCP
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit

interface GigabitEthernet1/0/1
 switchport mode access
 switchport access vlan 20
 no shutdown

interface range GigabitEthernet1/0/2-12
 switchport mode access
 switchport access vlan 10
 no shutdown
exit

end
write memory
```

**Explicación Detallada de la Configuración**

- `ip routing`: Este comando es fundamental. Activa las capacidades de enrutamiento del switch, permitiéndole tomar decisiones de Capa 3 y comunicar redes diferentes.
- `vlan 10` y `vlan 20`: Se crean dos dominios de broadcast separados. La VLAN 10 se destina a los clientes y la VLAN 20 al servidor, aislando su tráfico.
- `interface Vlan10` y `interface Vlan20`: Se configuran dos Interfaces Virtuales de Switch (SVI). Estas interfaces lógicas actúan como las puertas de enlace para cada VLAN.
    - A `Vlan10` se le asigna la IP `192.168.10.1`, que servirá como gateway para los clientes.
    - A `Vlan20` se le asigna la IP `10.0.0.1` para comunicarse con el servidor DHCP.
- `ip helper-address 10.0.0.2`: Este es el comando clave del DHCP Relay. Aplicado en la SVI de los clientes (`Vlan10`), instruye al switch para que intercepte cualquier broadcast DHCP (puerto UDP 67) recibido en esa VLAN, lo encapsule en un paquete unicast y lo reenvíe a la dirección IP del servidor DHCP (`10.0.0.2`).
- `switchport mode access` y `switchport access vlan`: Estos comandos asignan los puertos físicos del switch a las VLANs correspondientes, colocando efectivamente a los dispositivos conectados en la red lógica correcta.

A continuación, se muestra la configuración final resultante tras aplicar estos comandos.

```bash
S1#show running-config
Building configuration...

Current configuration : 7735 bytes
!
! Last configuration change at 20:10:15 UTC Sat Sep 20 2025
!
version 16.3
no service pad
service timestamps debug datetime msec
service timestamps log datetime msec
service password-encryption
no platform punt-keepalive disable-kernel-core
!
hostname S1
!
!
vrf definition Mgmt-vrf
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
 exit-address-family
!
enable secret 5 $1$QuxZ$idjhbPf6RfG9.AbNMjuJ80
!
no aaa new-model
switch 1 provision ws-c3650-24ts
!
!
!
!
ip routing
!
!
!
no ip domain lookup
ip domain name ccna-lab.com
!
!
!
ipv6 unicast-routing
!
!
!
!
!
!         
!
!
crypto pki trustpoint TP-self-signed-1510866395
 enrollment selfsigned
 subject-name cn=IOS-Self-Signed-Certificate-1510866395
 revocation-check none
 rsakeypair TP-self-signed-1510866395
!
!
crypto pki certificate chain TP-self-signed-1510866395
!
license boot level ipservicesk9
diagnostic bootup level minimal
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
!
username admin secret 5 $1$96zW$RmvLcaT1WHvsDY9718gNY/
!
redundancy
 mode sso
!
!         
!
class-map match-any system-cpp-police-topology-control
  description Topology control
class-map match-any system-cpp-police-sw-forward
  description Sw forwarding, SGT Cache Full, LOGGING
class-map match-any system-cpp-default
  description DHCP snooping, show forward and rest of traffic
class-map match-any system-cpp-police-sys-data
  description Learning cache ovfl, Crypto Control, Exception, EGR Exception, NFL SAMPLED DATA, Gold Pkt, RPF Failed
class-map match-any system-cpp-police-punt-webauth
  description Punt Webauth
class-map match-any system-cpp-police-forus
  description Forus Address resolution and Forus traffic
class-map match-any system-cpp-police-multicast-end-station
  description MCAST END STATION
class-map match-any system-cpp-police-multicast
  description Transit Traffic and MCAST Data
class-map match-any system-cpp-police-l2-control
  description L2 control
class-map match-any system-cpp-police-dot1x-auth
  description DOT1X Auth
class-map match-any system-cpp-police-data
  description ICMP_GEN and BROADCAST
class-map match-any system-cpp-police-control-low-priority
  description ICMP redirect and general punt
class-map match-any system-cpp-police-wireless-priority1
  description Wireless priority 1
class-map match-any system-cpp-police-wireless-priority2
  description Wireless priority 2
class-map match-any system-cpp-police-wireless-priority3-4-5
  description Wireless priority 3,4 and 5
class-map match-any non-client-nrt-class
class-map match-any system-cpp-police-routing-control
  description Routing control
class-map match-any system-cpp-police-protocol-snooping
  description Protocol snooping
!
policy-map port_child_policy
 class non-client-nrt-class
  bandwidth remaining ratio 10
policy-map system-cpp-policy
 class system-cpp-police-data
  police rate 200 pps
 class system-cpp-police-sys-data
  police rate 100 pps
 class system-cpp-police-sw-forward
  police rate 1000 pps
 class system-cpp-police-multicast
  police rate 500 pps
 class system-cpp-police-multicast-end-station
  police rate 2000 pps
 class system-cpp-police-punt-webauth
 class system-cpp-police-l2-control
 class system-cpp-police-routing-control
  police rate 1800 pps
 class system-cpp-police-control-low-priority
 class system-cpp-police-wireless-priority1
 class system-cpp-police-wireless-priority2
 class system-cpp-police-wireless-priority3-4-5
 class system-cpp-police-topology-control
 class system-cpp-police-dot1x-auth
 class system-cpp-police-protocol-snooping
 class system-cpp-police-forus
 class system-cpp-default
!
! 
!
!         
!
!
!
!
!
!
!
!
!
!
interface GigabitEthernet0/0
 vrf forwarding Mgmt-vrf
 no ip address
 negotiation auto
!
interface GigabitEthernet1/0/1
 switchport access vlan 20
 switchport mode access
!
interface GigabitEthernet1/0/2
 switchport access vlan 10
 switchport mode access
!         
interface GigabitEthernet1/0/3
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/4
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/5
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/6
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/7
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/8
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/9
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/10
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/11
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/12
 switchport access vlan 10
 switchport mode access
!
interface GigabitEthernet1/0/13
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!         
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
!
interface GigabitEthernet1/0/23
!
interface GigabitEthernet1/0/24
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface Vlan1
 description VLAN de gestion
 no ip address
 ipv6 address 2001:DB8:ACAD:A::A/64
!
interface Vlan10
 description Gateway para Clientes
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.0.2
!
interface Vlan20
 description Conexion al Servidor DHCP
 ip address 10.0.0.1 255.255.255.252
!
ip forward-protocol nd
ip http server
ip http authentication local
ip http secure-server
!
!         
ip access-list extended AutoQos-4.0-wlan-Acl-Bulk-Data
 permit tcp any any eq 22
 permit tcp any any eq 465
 permit tcp any any eq 143
 permit tcp any any eq 993
 permit tcp any any eq 995
 permit tcp any any eq 1914
 permit tcp any any eq ftp
 permit tcp any any eq ftp-data
 permit tcp any any eq smtp
 permit tcp any any eq pop3
ip access-list extended AutoQos-4.0-wlan-Acl-MultiEnhanced-Conf
 permit udp any any range 16384 32767
 permit tcp any any range 50000 59999
ip access-list extended AutoQos-4.0-wlan-Acl-Scavanger
 permit tcp any any range 2300 2400
 permit udp any any range 2300 2400
 permit tcp any any range 6881 6999
 permit tcp any any range 28800 29100
 permit tcp any any eq 1214
 permit udp any any eq 1214
 permit tcp any any eq 3689
 permit udp any any eq 3689
 permit tcp any any eq 11999
ip access-list extended AutoQos-4.0-wlan-Acl-Signaling
 permit tcp any any range 2000 2002
 permit tcp any any range 5060 5061
 permit udp any any range 5060 5061
ip access-list extended AutoQos-4.0-wlan-Acl-Transactional-Data
 permit tcp any any eq 443
 permit tcp any any eq 1521
 permit udp any any eq 1521
 permit tcp any any eq 1526
 permit udp any any eq 1526
 permit tcp any any eq 1575
 permit udp any any eq 1575
 permit tcp any any eq 1630
 permit udp any any eq 1630
 permit tcp any any eq 1527
 permit tcp any any eq 6200
 permit tcp any any eq 3389
 permit tcp any any eq 5985
 permit tcp any any eq 8080
!
!
!         
!
control-plane
 service-policy input system-cpp-policy
!
banner motd ^CATENCION:ACCESO NO AUTORIZADO PROHIBIDO!^C
!
line con 0
 password 7 00071A150754
 login
 stopbits 1
line aux 0
 stopbits 1
line vty 0 4
 password 7 06160E325F59060B01
 login local
 transport input telnet ssh
line vty 5 15
 login
!
!
wsma agent exec
!
wsma agent config
!
wsma agent filesys
!
wsma agent notify
!
!
ap dot11 airtime-fairness policy-name Default 0
ap group default-group
ap hyperlocation ble-beacon 0
ap hyperlocation ble-beacon 1
ap hyperlocation ble-beacon 2
ap hyperlocation ble-beacon 3
ap hyperlocation ble-beacon 4
end

S1#
```

### 3.4. Imágenes del Montaje

En el switch de capa 3 se utilizó el primer puerto para conectar el servidor DHCP, mientras que los puertos 2 y 3 se destinaron a los PC clientes. Estos, a su vez, se enlazaron al patch panel a través de los puertos 1 (servidor DHCP), 2 (cliente 1) y 7 (cliente 2).

![image.png](images/image%203.png)

En el patch panel se utilizaron los siguientes puertos: puerto 1 para el servidor DHCP, puerto 2 para el cliente 1 y puerto 7 para el cliente 2.

![image.png](images/image%204.png)

### 3.5. Prueba de Funcionamiento (Wireshark)

Luego de completar el montaje y aplicar las configuraciones, se procede a verificar el funcionamiento del servicio DHCP.

Para determinar en qué interfaces se realiza la captura en Wireshark, los equipos se conectan inicialmente a Internet con el fin de identificar cuál interfaz obtiene una nueva dirección IP. De esta manera, se establece en qué interfaz debe realizarse la captura. Posteriormente, los equipos se reconectan a los puertos asignados para el laboratorio DHCP: puerto 1 para el servidor, puerto 2 para el cliente 1 y puerto 7 para el cliente 2. Este procedimiento se aplica tanto al servidor (en el PC físico, no en la máquina virtual) como a los clientes.

La captura de paquetes en Wireshark se inicia antes de conectar definitivamente todos los dispositivos, de modo que queden registrados los intercambios desde el inicio de la comunicación. Una vez iniciada la captura, los dispositivos se conectan de forma simultánea, obteniéndose los resultados mostrados a continuación. Finalmente, se aplica un filtro por el protocolo DHCP.

**Perspectiva del Servidor**

![image.png](images/image%205.png)

En la captura del servidor, se observa el proceso completo de asignación de IPs para dos clientes. El flujo, conocido como DORA, se desarrolla de la siguiente manera para cada cliente:

1. **DHCP Discover:** El servidor recibe un paquete `Discover`. Crucialmente, la dirección IP de origen de este paquete es `10.0.0.1` (la del switch relay), no `0.0.0.0`. El switch ha reenviado la solicitud original del cliente. Dentro del paquete DHCP, el campo `giaddr` (Gateway IP Address) está establecido en `192.168.10.1`. Este campo le informa al servidor de qué subred proviene la solicitud original, permitiéndole seleccionar el pool de direcciones correcto.
2. **DHCP Offer:** El servidor responde con un paquete `Offer` destinado a la dirección IP del relay (`10.0.0.1`). Este paquete contiene una oferta de dirección IP para el cliente (ej. `192.168.10.100`), junto con la máscara de subred y las opciones configuradas.
3. **DHCP Request:** El servidor recibe un `Request` del cliente, nuevamente reenviado por el relay (`10.0.0.1`). Este paquete confirma que el cliente acepta la dirección IP ofrecida.
4. **DHCP ACK (Acknowledgement):** Finalmente, el servidor envía un paquete `ACK` al relay, confirmando la concesión de la dirección IP. El relay se encargará de entregar este último mensaje al cliente final, completando el proceso.

El proceso se repite de forma idéntica para el segundo cliente, que recibe otra IP del pool (ej. `192.168.10.101`).

**Perspectiva del Cliente**

![image.png](images/image%206.png)

![image.png](images/image%207.png)

1. **DHCP Discover:** Al conectarse, el cliente, que no tiene dirección IP (`0.0.0.0`), envía un paquete `Discover` a la dirección de broadcast (`255.255.255.255`), preguntando por algún servidor DHCP disponible.
2. **DHCP Offer:** El cliente recibe un paquete `Offer`. Aunque el servidor está en otra red, la dirección IP de origen de este paquete es `192.168.10.1` (la del relay). El relay ha recibido la oferta del servidor y la ha reenviado al cliente dentro de su propia subred. El paquete contiene la oferta de una dirección IP (ej. `192.168.10.101`).
3. **DHCP Request:** El cliente responde con un `Request`, también en broadcast, solicitando formalmente la dirección IP que le fue ofrecida.
4. **DHCP ACK:** El cliente recibe el `ACK` final desde la dirección del relay (`192.168.10.1`). En este punto, el cliente configura su interfaz de red con la IP, la máscara y la puerta de enlace recibidas, y ya tiene conectividad.

### 3.6. Screenshots de Verificación

Desde el primer cliente se observa que obtiene la dirección IP `192.168.10.100`, la cual corresponde al rango definido previamente.

![image.png](images/image%208.png)

En el segundo cliente se identifica la dirección IP `192.168.10.101`, asignada correctamente dentro del rango establecido en la configuración inicial.

![image.png](images/image%209.png)

# Montaje 2: DHCP Relay con Router

El segundo montaje sustituye el switch de capa 3 por un router, demostrando que la funcionalidad de DHCP Relay es un estándar de enrutamiento.

| **Componente** | **Dirección IP** | **Máscara/Prefijo** | **Gateway** | **Rango de IPs (si aplica)** |
| --- | --- | --- | --- | --- |
| **Router** | Gi0/0/0: 10.0.0.1 | 255.255.255.252 (/30) | N/A | N/A |
| **Router** | Gi0/0/1: 192.168.10.1 | 255.255.255.0 (/24) | N/A | N/A |
| **Servidor DHCP** | 10.0.0.2 | 255.255.255.252 (/30) | 10.0.0.1 | N/A |
| **Red de Clientes** | 192.168.10.0 | 255.255.255.0 (/24) | 192.168.10.1 | 192.168.10.100 - 192.168.10.200 |

### 4.1. Imagen del Diagrama Físico del Montaje

![image.png](images/image%2010.png)

### 4.2. Imagen del Diagrama de Distribución en Rack del Montaje

![image.png](images/image%2011.png)

### 4.3. Configuración del Router

Al igual que en el switch de capa 3, no se elimina la configuración predeterminada del router; en su lugar, se aplica la nueva configuración por encima de la existente. Esta configuración se implementa directamente sobre las interfaces físicas del router.

```bash
configure terminal

interface GigabitEthernet0/0/0
 description Conexion al Servidor DHCP
 no ip address
 ip address 10.0.0.1 255.255.255.252
 no shutdown

interface GigabitEthernet0/0/1
 description Gateway para la Red de Clientes
 no ip helper-address 192.168.100.10
 no ip address
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.0.2
 no shutdown
exit

end
write memory
```

**Explicación Detallada de la Configuración**

- `interface GigabitEthernet0/0/0`: Se configura la interfaz física conectada al servidor DHCP. Se le asigna la dirección IP `10.0.0.1` para pertenecer a la red de interconexión. Los comandos `no ip address` se utilizan para eliminar cualquier configuración IP preexistente en las interfaces y garantizar un estado limpio.
- `interface GigabitEthernet0/0/1`: Corresponde a la interfaz conectada a la red de clientes.
    - Se le asigna la dirección IP `192.168.10.1`, que actuará como la puerta de enlace para el cliente.
    - Nuevamente, se utiliza el comando `ip helper-address 10.0.0.2` para instruir al router que reenvíe las solicitudes DHCP al servidor, cumpliendo la misma función que en el switch de capa 3.

A continuación, se muestra la configuración final resultante tras aplicar estos comandos.

```bash
Router#show running-config
Building configuration...

Current configuration : 1369 bytes
!
! Last configuration change at 16:44:43 UTC Sun Nov 18 2018
!
version 15.5
service timestamps debug datetime msec
service timestamps log datetime msec
no platform punt-keepalive disable-kernel-core
!
hostname Router
!
boot-start-marker
boot-end-marker
!
!
vrf definition Mgmt-intf
 !
 address-family ipv4
 exit-address-family
 !
 address-family ipv6
 exit-address-family
!         
!
no aaa new-model
!
!
!
!
!
!
!
!
!
!
!

!
!
!
!
!
!
!         
!
!
!
subscriber templating
!
multilink bundle-name authenticated
!
!
!
!
license udi pid ISR4321/K9 sn FLM2243047K
!
spanning-tree extend system-id
!
!
redundancy
 mode none
!
!
!
!
!
vlan internal allocation policy ascending
!
! 
!
!
!
!
!
!
!
!
!
!
!
!
! 
! 
! 
! 
! 
! 
!
!
interface GigabitEthernet0/0/0
 description Conexion al Servidor DHCP
 ip address 10.0.0.1 255.255.255.252
 negotiation auto
!
interface GigabitEthernet0/0/1
 description Gateway para la Red de Clientes
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.0.0.2
 negotiation auto
!
interface Serial0/1/0
 no ip address
!
interface Serial0/1/1
 no ip address
!
interface GigabitEthernet0
 vrf forwarding Mgmt-intf
 no ip address
 negotiation auto
!
interface Vlan1
 no ip address
!
ip forward-protocol nd
no ip http server
no ip http secure-server
!
!
!
!
!
control-plane
!
!
line con 0
 stopbits 1
line aux 0
 stopbits 1
line vty 0 4
 login
!
!
end

Router#
```

### 4.4. Imágenes del Montaje

El puerto GigabitEthernet0/0/0 del router se conecta al servidor DHCP, el cual a su vez está enlazado al puerto 1 del patch panel. Por su parte, el puerto GigabitEthernet0/0/1 del router se conecta al cliente DHCP, conectado al puerto 2 del mismo patch panel. En otras palabras, tanto el servidor como el cliente quedan prácticamente enlazados de forma directa a los puertos GigabitEthernet del router.

![image.png](images/image%2012.png)

Se observa que los dos primeros puertos del patch panel están en uso, correspondiendo a las conexiones hacia los puertos GigabitEthernet del router.

![image.png](images/image%2013.png)

### 4.5. Prueba de Funcionamiento (Wireshark)

Para comprobar el correcto funcionamiento, se realiza nuevamente una captura de paquetes con Wireshark, en la cual se aprecia un proceso similar al del primer montaje, pero en este caso con un único cliente. Posteriormente, se aplica el filtro por protocolo DHCP.

**Perspectiva del Servidor**

Desde la máquina virtual del servidor, la captura de Wireshark muestra la conversación que este tiene con el router, que actúa como su único punto de contacto. El servidor nunca se comunica directamente con el cliente final.

El flujo observado (DORA) es el siguiente:

1. **DHCP Discover:** El servidor no ve el broadcast original del cliente. En su lugar, recibe un paquete unicast directamente del router.
    - **IP Origen:** `10.0.0.1` (la IP del router en la red de interconexión).
    - **IP Destino:** `10.0.0.2` (la IP del servidor).
    - **Información Clave:** Dentro de este paquete, el campo `giaddr` ****(Gateway IP Address) está establecido en `192.168.10.1`. Este campo le dice al servidor que la solicitud proviene de un cliente en la subred `192.168.10.0/24`, permitiéndole al servidor Kea seleccionar el pool de direcciones correcto.
2. **DHCP Offer:** El servidor responde a la solicitud enviando una oferta de vuelta al intermediario.
    - **IP Origen:** `10.0.0.2` (el servidor).
    - **IP Destino:** `10.0.0.1` (el router).
    - **Contenido:** El paquete contiene una oferta de una dirección IP del pool (`192.168.10.101`), la máscara de subred, la puerta de enlace (`192.168.10.1`) y los servidores DNS. El servidor envía este paquete al router, confiando en que este se lo hará llegar al cliente.
3. **DHCP Request:** El servidor recibe la confirmación del cliente, nuevamente reenviada por el router.
    - **IP Origen:** `10.0.0.1` (el router).
    - **IP Destino:** `10.0.0.2` (el servidor).
    - **Contenido:** Este paquete le informa al servidor que el cliente ha aceptado la oferta y solicita formalmente la concesión de la dirección IP.
4. **DHCP ACK (Acknowledgement):** Es el último paso. El servidor confirma la concesión.
    - **IP Origen:** `10.0.0.2` (el servidor).
    - **IP Destino:** `10.0.0.1` (el router).
    - **Contenido:** Este paquete es la confirmación final. Una vez enviado, el servidor registra la concesión en su base de datos y considera el proceso terminado.

![image.png](images/image%2014.png)

**Perspectiva del Cliente**

Desde el punto de vista del PC cliente, el proceso es mucho más simple. El cliente no sabe que el servidor está en otra red. El flujo que el cliente observa en su captura de Wireshark es:

1. **DHCP Discover:** El cliente se conecta a la red. Como no tiene IP, su dirección de origen es `0.0.0.0`.
    - **IP Origen:** `0.0.0.0`
    - **IP Destino:** `255.255.255.255` (Broadcast)
    - **Acción:** El cliente envía un mensaje a toda su red local preguntando por algún servidor DHCP que pueda darle una dirección IP. El router, que está en la misma red local, escucha este mensaje.
2. **DHCP Offer:** El cliente recibe una respuesta directa de su puerta de enlace.
    - **IP Origen:** `192.168.10.1` (la IP del router en la red del cliente).
    - **IP Destino:** `255.255.255.255` (Broadcast, ya que el cliente aún no tiene IP propia).
    - **Acción:** El router le responde al cliente con una oferta que originalmente vino del servidor. Para el cliente, parece que el router mismo le está ofreciendo la IP `192.168.10.101`.
3. **DHCP Request:** El cliente acepta la oferta.
    - **IP Origen:** `0.0.0.0`
    - **IP Destino:** `255.255.255.255` (Broadcast)
    - **Acción:** El cliente anuncia a toda la red que desea aceptar la oferta de la dirección `192.168.10.101` que le hizo el servidor `192.168.10.1` (el router, desde su perspectiva).
4. **DHCP ACK (Acknowledgement):** El cliente recibe la confirmación final.
    - **IP Origen:** `192.168.10.1` (el router).
    - **IP Destino:** `192.168.10.101` (la IP que se le acaba de asignar).
    - **Acción:** El cliente recibe el `ACK` y en ese momento, configura su tarjeta de red con la dirección IP, la máscara de subred, la puerta de enlace y los DNS.

![image.png](images/image%2015.png)

### 4.6. Screenshots de Verificación

En el cliente se aprecia que obtiene la dirección IP `192.168.10.101`, la cual corresponde al rango definido previamente, lo que confirma el correcto funcionamiento del servicio.

![image.png](images/image%2016.png)

## 5. Comparación entre los Montajes

La siguiente tabla resume las principales diferencias observadas entre el montaje realizado con un switch de capa 3 y el montaje implementado con un router, tanto en la configuración aplicada como en las capturas de Wireshark:

| **Aspecto**                         | **Montaje con Switch Capa 3**                                    | **Montaje con Router**                                             |
|---------------------------------|---------------------------------------------------------------|----------------------------------------------------------------|
| Dispositivo que actúa como Relay | Switch Catalyst 3650 con IP en VLAN 10 y VLAN 20              | Router ISR4321 con interfaces Gi0/0/0 y Gi0/0/1                |
| Configuración del Relay          | `ip helper-address 10.0.0.2` en la interfaz VLAN 10           | `ip helper-address 10.0.0.2` en la interfaz Gi0/0/1            |
| Gateway para clientes            | 192.168.10.1 (interfaz VLAN 10 del switch)                    | 192.168.10.1 (interfaz Gi0/0/1 del router)                     |
| Red de interconexión             | VLAN 20 (10.0.0.1/30 en el switch)                            | Gi0/0/0 (10.0.0.1/30 en el router)                             |
| Captura en el servidor (Wireshark)| El servidor recibe paquetes con origen 10.0.0.1 y campo `giaddr` = 192.168.10.1 | El servidor recibe paquetes unicast con origen 10.0.0.1 y `giaddr` = 192.168.10.1 |
| Captura en el cliente (Wireshark)| Paquetes de oferta y ACK se observan con origen 192.168.10.1 (IP del switch en VLAN 10) | Paquetes de oferta y ACK se observan con origen 192.168.10.1 (IP del router en la red de clientes) |
| Número de clientes probados      | Dos clientes reciben direcciones consecutivas (192.168.10.100 y 192.168.10.101) | Un único cliente recibe dirección dentro del rango (192.168.10.101) |
| Diferencia principal observada   | El switch enruta internamente entre VLANs y reenvía las solicitudes al servidor. | El router cumple el mismo rol pero mediante interfaces físicas, sin VLANs. |

# Conclusión

A través de los dos montajes realizados, se ha implementado y verificado con éxito el funcionamiento de un servicio DHCPv4 centralizado para múltiples subredes mediante el uso de un agente de retransmisión (DHCP Relay). Se demostró que tanto un switch de capa 3 como un router pueden desempeñar este rol de manera efectiva. El análisis de las capturas de tráfico con Wireshark confirmó el flujo de comunicación DORA típica del protocolo DHCPv4.
