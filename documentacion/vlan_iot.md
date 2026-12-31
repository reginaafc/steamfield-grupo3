# Segmentación de dispositivos IoT

## 1. Direccionamiento propuesto

El diseño del apartado 4.3 conserva la dirección de Lorca y su puerta de enlace. Los identificadores de VLAN son una propuesta. Estas redes externas a Docker se añadirían sin sustituir frontend_net, backend_net ni data_net.

| VLAN | Uso | Subred | Puerta de enlace |
|---|---|---|---|
| 10 | Administración | 10.10.0.0/24 | 10.10.0.1 |
| 20 | Servidores | 10.151.50.0/23 | 10.151.50.1 |
| 30 | Sensores ESP32 | 10.30.0.0/24 | 10.30.0.1 |

```mermaid
flowchart TD
    R["Router y firewall"] ---|Troncal 802.1Q| S["Conmutador"]
    S --- A["VLAN 10 · Administración"]
    S --- B["VLAN 20 · Lorca 10.151.50.203"]
    S --- C["VLAN 30 · Wifi de sensores"]
```

## 2. Recorrido de una medición

El ESP32 de ejemplo (10.30.0.21) enviaría los paquetes destinados a Lorca a 10.30.0.1. El router aplicaría las [reglas de la VLAN 30](flujos_permitidos.md). Tras sincronizar la hora por NTP, el sensor enviaría la medición por MQTTS al puerto 8883 de Lorca. Docker traduciría el destino a la dirección del broker, como muestra la figura 3.5 de la memoria.

Para evitar consultas DNS externas se propone asociar en el sensor el nombre del certificado del broker a 10.151.50.203. La conexión debe validar el certificado con la CA del proyecto.

## 3. Aislamiento y pruebas previstas

El tráfico entre dos sensores de la misma VLAN puede evitar el router. Se activaría el aislamiento de clientes en la wifi y, si hubiera varios puntos de acceso, se aislarían también sus puertos en el conmutador.

Se comprobaría que el sensor recibe la hora y publica una medición, pero no puede acceder al dashboard, a Internet, a administración ni a otro ESP32. La prueba entre sensores se repetiría en el mismo punto de acceso y entre puntos distintos.

Fuente: [Cisco Meraki, Wireless Client Isolation](https://documentation.meraki.com/Wireless/Operate_and_Maintain/How_Tos/Firewall_and_Traffic_Shaping/Wireless_Client_Isolation).
