# Flujos de la VPN y la VLAN IoT

Extracto de la matriz del apartado 5 para el [acceso remoto](vpn.md) y la [segmentación IoT](vlan_iot.md). Se describe el diseño previsto, sin afirmar que las reglas estén aplicadas en Lorca. Los identificadores remiten a la memoria y no establecen el orden de evaluación.

| ID | Origen | Destino | Servicio | Acción propuesta |
|---|---|---|---|---|
| FL-05 | Internet | Router WireGuard | UDP 51820 | Permitir |
| FL-16 | Internet | Dashboard | TCP 443 | Bloquear sin redirección pública |
| FL-17 | Cliente wg0 10.8.0.2 | 10.151.50.203 | TCP 443 | Permitir |
| FL-04 | VLAN 30 | 10.151.50.203 | UDP 123 | Permitir sincronización NTP |
| FL-01 | VLAN 30 | 10.151.50.203 | TCP 8883 | Permitir MQTTS |
| FL-10 | ESP32 | Otros ESP32 | Cualquiera | Aislar en capa 2 |
| FL-11 | VLAN 30 | Internet, dashboard o VLAN 10 | Cualquiera | Bloquear |
| FL-18 | VLAN 30 | Resto de destinos o servicios | Cualquiera | Bloquear |

Se admiten las respuestas de las conexiones autorizadas. Se deniegan las demás conexiones nuevas desde Internet, el perfil WireGuard y la VLAN 30. El SSH de administración (FL-15) corresponde a la VPN universitaria. El tráfico entre sensores se controla en la red de acceso.

Fuente: [NIST SP 800-41 Rev. 1](https://csrc.nist.gov/pubs/sp/800/41/r1/final).
