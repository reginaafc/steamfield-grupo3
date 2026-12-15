# STEAMFIELD - Grupo 3

## 1. Descripción del proyecto

STEAMFIELD es una plataforma IoT destinada a la monitorización y el control de una central energética y de la ciudad a la que abastece.

Los dispositivos ESP32 transmiten telemetría mediante MQTT. El backend procesa los datos, los almacena en PostgreSQL y permite visualizarlos mediante un dashboard web.

## 2. Objetivo del Grupo 3

El tema asignado es **Servidores y estaciones de trabajo en un entorno de redes**.

El trabajo se centra en estudiar y documentar:

- Redes virtuales de Docker.
- Direccionamiento IP y puertas de enlace.
- Reglas NAT y recorrido de paquetes.
- Configuración de red del equipo anfitrión.
- Resolución DNS interna y DNS local.
- Aislamiento y segmentación de redes.
- Propuesta de acceso remoto mediante VPN.
- Propuesta de segmentación IoT mediante VLAN.

## 3. Tecnologías utilizadas

- Ubuntu Server y Oracle VirtualBox.
- Docker Engine y Docker Compose.
- MQTT y Mosquitto.
- PostgreSQL.
- Nginx y HTTPS.
- Python.

## 4. Estructura del repositorio

- dns/: configuración del DNS local.
- documentacion/: documentación técnica.
- evidencias/despliegue/: evidencias del despliegue.
- evidencias/dashboard/: capturas del dashboard.
- evidencias/redes/: configuración de red.
- evidencias/dns/: pruebas DNS.
- evidencias/tests/: resultados de las pruebas.

## 5. Documentación

La documentación técnica se encuentra en documentacion/. Incluye la configuración de red del equipo anfitrión, el direccionamiento, las rutas y los servidores DNS utilizados.

## 6. Evidencias

Las capturas y resultados de las pruebas se organizan en evidencias/, por categorías: despliegue, dashboard, redes, DNS y tests.

## 7. Resultados de las pruebas

### Pruebas de integración

36 pruebas superadas, 0 fallidas y 2 advertencias. La ejecución definitiva se realizó con el simulador detenido para evitar interferencias durante la validación.

### Pruebas de firmware

77 de 77 comprobaciones correctas.

## 8. Seguridad del repositorio

No se deben publicar archivos .env, secretos, contraseñas, claves privadas, backups ni el archivo de contraseñas MQTT.

El archivo .gitignore contiene exclusiones para estos elementos. Antes de cada publicación se debe revisar el contenido preparado para Git.

## 9. Organización del trabajo

Este repositorio reúne la documentación, las configuraciones y las evidencias del trabajo práctico del Grupo 3.
