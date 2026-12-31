# Acceso remoto al dashboard mediante WireGuard

## 1. Objetivo

La VPN de la universidad se utilizó para administrar Lorca por SSH. La propuesta del apartado 4.2 define un perfil distinto, limitado a consultar el dashboard por HTTPS. WireGuard terminaría en el router perimetral. No se ha instalado en Lorca.

```mermaid
flowchart LR
    A["Cliente remoto · 10.8.0.2"] -->|UDP 51820| B["Router WireGuard · 10.8.0.1"]
    B -->|TCP 443| C["Lorca · 10.151.50.203"]
```

## 2. Parámetros del túnel

| Parámetro | Router | Cliente |
|---|---|---|
| Dirección de wg0 | 10.8.0.1/24 | 10.8.0.2/32 |
| AllowedIPs del par | 10.8.0.2/32 | 10.151.50.203/32 |
| Endpoint | Se aprende al conectar | Nombre público del router y puerto UDP 51820 |

Las plantillas de [router](../vpn/wg0.conf.example) y [cliente](../vpn/cliente.conf.example) contienen marcadores. Para un despliegue habría que sustituirlos en copias fuera del repositorio. Cada equipo conserva su clave privada y registra la clave pública del otro.

## 3. Enrutamiento y acceso por nombre

La ruta /32 del cliente dirige únicamente el tráfico de Lorca por el túnel. La restricción a HTTPS se aplica en el [firewall](flujos_permitidos.md). El router debe reenviar paquetes entre wg0 y la red de servidores. Si el router no coincide con la puerta de enlace de Lorca (10.151.50.1), esta necesita una ruta a 10.8.0.0/24 vía la dirección interna del router VPN.

La consulta DNS desde el Mac por la VPN universitaria agotó el tiempo de espera. Para reproducir el acceso por nombre del apartado 4.1.3 se utilizaría la entrada local `10.151.50.203 steamfield.local` en `/etc/hosts`, con la CA del proyecto de confianza. Abrir la web de este modo no valida el DNS remoto.

## 4. Validación prevista

Desde una red externa, comprobar que el acceso directo al puerto 443 está bloqueado. Con el túnel activo, verificar que abre https://steamfield.local y que el perfil WireGuard no permite SSH. Repetir la prueba sin el túnel para descartar una ruta alternativa.

Fuentes: [WireGuard](https://www.wireguard.com/) y [Quick Start](https://www.wireguard.com/quickstart/).
