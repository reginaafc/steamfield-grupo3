# Configuración de red del equipo anfitrión

## 1. Entorno de trabajo

El servidor STEAMFIELD se ha desplegado sobre una máquina virtual
Oracle VirtualBox con Ubuntu Server 26.04.1 LTS.

La máquina virtual utiliza un adaptador de red en modo puente,
lo que permite conectarla directamente a la red local.

Hostname: ubuntu-carmen

## 2. Interfaces de red

La interfaz principal es enp0s3, que se encuentra activa.

| Interfaz | Dirección | Estado |
|---|---|---|
| lo | 127.0.0.1/8 | UNKNOWN |
| enp0s3 | 192.168.1.40/24 | UP |
| docker0 | 172.17.0.1/16 | DOWN |
| br-2368b58f3722 | 172.18.0.1/16 | UP |
| br-082c19d30e17 | 172.19.0.1/16 | UP |
| br-e704e09040c3 | 172.20.0.1/16 | UP |


La interfaz enp0s3 utiliza una dirección IPv4 privada perteneciente
a la red 192.168.1.0/24.

## 3. Tabla de rutas

La puerta de enlace predeterminada es 192.168.1.1,
a través de la interfaz enp0s3.

La ruta predeterminada permite acceder a redes externas.

También existen rutas directamente conectadas para la red
local 192.168.1.0/24 y para las redes virtuales creadas por Docker.

Entre las redes Docker observadas se encuentran:

- 172.18.0.0/16
- 172.19.0.0/16
- 172.20.0.0/16

## 4. Configuración DNS

Ubuntu utiliza systemd-resolved como servicio de resolución DNS.

El archivo /etc/resolv.conf muestra el resolvedor local
127.0.0.53.

Los servidores DNS externos configurados en la interfaz enp0s3 son:

- 80.58.61.250
- 80.58.61.254

## 5. Justificación de IP fija o reserva DHCP

La dirección 192.168.1.40 se obtiene actualmente mediante DHCP.

Es recomendable configurar una reserva DHCP en el router
utilizando la dirección MAC de la interfaz enp0s3.

De esta forma, el servidor conservará la misma dirección IP
después de reiniciar la máquina virtual.

La estabilidad de la dirección es importante porque los
dispositivos IoT y los certificados TLS de STEAMFIELD utilizan
la dirección del servidor para establecer las conexiones.

Un cambio inesperado de IP podría provocar problemas de
conectividad y de validación de certificados.

## 6. Verificación del despliegue

El despliegue se ha realizado utilizando:

- Docker Engine 29.10.2.
- Docker Compose 5.8.1.
- Python 3.14.4.

Se ha comprobado el funcionamiento de los servicios API,
PostgreSQL, MQTT, NTP y dashboard.

El dashboard ha respondido correctamente mediante HTTPS,
obteniéndose HTTP/2 200.

El simulador ha conseguido conectar los dispositivos
central-reactor-01 y central-security-01 al broker MQTT.

## 7. Resultados de las pruebas

### Pruebas de integración

36 pruebas superadas, 0 fallidas y 2 advertencias,
ejecutadas con el simulador detenido durante la prueba.

### Pruebas de firmware

77 de 77 comprobaciones correctas.

## 8. Incidencias y resolución

Durante el despliegue se detectó un conflicto entre Apache2
y Docker debido a la ocupación del puerto TCP 80.

Se liberó el puerto deteniendo el servicio Apache2.

También se identificó un problema de permisos de lectura
de la clave privada TLS utilizada por Nginx, que se corrigió
manteniendo permisos restrictivos.

Finalmente, se detectó que ejecutar las pruebas de integración
con el simulador activo podía interferir con algunos resultados.
Al repetirlas con el simulador detenido, las 36 pruebas
finalizaron correctamente.

## 9. Evidencias

Las evidencias visuales y las salidas completas de los
comandos se incorporarán a los subdirectorios correspondientes
de evidencias/ del repositorio común. Los archivos que contengan
secretos, contraseñas o claves privadas quedan excluidos.
