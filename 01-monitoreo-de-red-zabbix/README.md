# 01 · Monitoreo de una red segmentada con Zabbix

**En una frase:** armamos una red de tres segmentos con dos routers y la vigilamos desde un punto central que avisa cuando algo se cae.

| | |
|---|---|
| **Contexto** | Proyecto académico, equipo de 4 personas (2026) |
| **Tecnologías** | GNS3, MikroTik CHR 7.8, Cisco IOSv, Debian 12, Netdata, Zabbix 6.4 |
| **Mi aporte** | Configuré las rutas en MikroTik y Cisco, y probé las alertas en Zabbix. |

## 🎯 Objetivo

Saber qué pasa en toda la red desde una sola consola, y distinguir entre un **equipo caído** y un **servicio caído**.

## 🗺️ Topología

```mermaid
flowchart LR
    subgraph G["Monitoreo · 192.168.99.0/24"]
        MON["Debian monitor<br/>.10"]
        ZBX["Zabbix<br/>.11"]
    end
    MT["MikroTik CHR<br/>.99.1 / .20.1"]
    CI["Cisco IOSv<br/>.20.2 / .30.1"]
    subgraph P["Servidores · 192.168.30.0/24"]
        SRV["Debian server<br/>.10<br/>SSH, HTTP, SNMP"]
    end
    MON --- MT
    ZBX --- MT
    MT -- "Tránsito 192.168.20.0/24" --- CI
    CI --- SRV
```

El monitoreo tiene su propio segmento. Así su tráfico no compite con el de los servidores.

## 🔧 Cómo se hizo

### 1. Rutas de ida y de vuelta

Cada router conoce solo las redes que tiene conectadas. Para las demás necesita una ruta estática.

MikroTik, hacia los servidores:

```text
/ip route add dst-address=192.168.30.0/24 gateway=192.168.20.2
```

Cisco, de vuelta hacia el monitoreo:

```text
ip route 192.168.99.0 255.255.255.0 192.168.20.1
```

Si falta la segunda ruta, el paquete llega pero la respuesta se pierde. Desde el monitor parece que el servidor está caído.

### 2. Comprobar la red

```bash
mtr -rw -c 30 192.168.30.10    # pérdida y latencia en cada salto
nmap -sV 192.168.30.10         # puertos y versiones
sudo ss -tunap                 # qué escucha el propio servidor
```

Resultado: 0 % de pérdida en los tres saltos.

### 3. Reforzar la seguridad

- **SSH en vez de Telnet** en el router Cisco, para que las credenciales viajen cifradas.
- **Puerto SSH cambiado** en el servidor. Reduce el ruido de escaneos automáticos, pero no reemplaza a las demás medidas.
- **SNMP de solo lectura**, con una comunidad distinta por equipo. En el MikroTik solo se aceptan consultas desde la IP del monitor.
- **Lista de control de acceso** en Cisco:

```text
ip access-list extended ACL-MONITOR
 10 permit ip 192.168.99.0 0.0.0.255 192.168.30.0 0.0.0.255
 20 permit ip 192.168.30.0 0.0.0.255 192.168.99.0 0.0.0.255
 30 deny   ip any any log
```

La última regla bloquea el resto y deja registro de los intentos.

### 4. De Netdata a Zabbix

Primero usamos **Netdata**. Muestra mucho detalle, pero solo del equipo donde está instalado, así que los routers quedaban fuera. **Zabbix** resolvió eso:

| Equipo | Cómo se vigila |
|---|---|
| MikroTik y Cisco | Ping y SNMP v2c |
| Debian server | Ping, HTTP, SSH y agente |
| Debian monitor | Ping y agente |
| Servidor Zabbix | Ping y HTTP |

### 5. Alertas

| Alerta | Condición | Severidad |
|---|---|---|
| Cisco no responde | `last(/Cisco-IOSv/icmpping)=0` | Alta |
| MikroTik sin SNMP | `last(/MikroTik-CHR/zabbix[host,snmp,available])=0` | Alta |
| HTTP caído | `last(/Debian-server/net.tcp.service[http,,80])=0` | Alta |
| SSH caído | `last(/Debian-server/net.tcp.service[ssh,,777])=0` | Media |

## 🧪 Prueba: apagar el servicio web

1. Detuvimos Nginx con `sudo systemctl stop nginx`.
2. El servidor siguió respondiendo ping, pero Zabbix marcó **HTTP caído**.
3. Lo iniciamos de nuevo y la alerta se cerró sola. El incidente duró 2 minutos.

**Conclusión:** si solo hubiéramos vigilado con ping, nadie se habría enterado.

También detuvimos SSH. Zabbix lo detectó y confirmamos la recuperación con `ss -tlnp`.

## 💡 Qué aprendí

- Una red puede fallar por la ruta de **vuelta** aunque la de ida esté perfecta.
- Que un equipo responda ping no significa que su servicio funcione.
- Una alerta se prueba provocando la falla, no solo configurándola.

## 🚀 Qué mejoraría

- Pasar de SNMP v2c a **SNMPv3**, porque v2c envía la comunidad en texto plano.
- Enviar avisos por correo o mensajería, sin depender de que alguien mire el panel.
- Tener un segundo servidor de monitoreo.
