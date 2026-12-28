# 02 · Detección NOC y SOC con Zabbix y Wazuh

**En una frase:** combinamos una herramienta de disponibilidad y una de seguridad para saber si un incidente es una **falla** o un **ataque**.

| | |
|---|---|
| **Contexto** | Proyecto académico, equipo de 4 personas (julio de 2026) |
| **Tecnologías** | FortiGate VM, Zabbix 6.4, Wazuh 4.7, Debian 12, Nginx, Kali Linux |
| **Mi aporte** | Instalé el agente de Wazuh, ejecuté las pruebas y documenté los resultados. |

> [!IMPORTANT]
> Las pruebas se hicieron en máquinas virtuales propias y aisladas, con fines educativos.

## 🎯 Objetivo

Una falla se arregla reiniciando el servicio. Un acceso no autorizado exige aislar el equipo y cambiar credenciales. Queríamos tener evidencia para **no confundir uno con otro**.

## 🗺️ Topología

```mermaid
flowchart LR
    ADM["Equipo de administración"]
    FW["FortiGate<br/>10.0.2.1 / 10.0.3.1"]
    subgraph LAN["LAN · 10.0.2.0/24"]
        KALI["Kali<br/>pruebas controladas"]
        DEB["Debian<br/>Nginx, SSH y agentes"]
    end
    subgraph DMZ["DMZ · 10.0.3.0/24"]
        WAZ["Wazuh<br/>seguridad"]
        ZBX["Zabbix<br/>disponibilidad"]
    end
    ADM --- FW
    FW --- LAN
    FW --- DMZ
    KALI -. "prueba" .-> DEB
    DEB -. "eventos 1514 y 1515" .-> WAZ
    ZBX -. "consulta 10050" .-> DEB
```

Los servidores de monitoreo están en otra zona, separados del equipo atacado.

## 🔧 Qué vigila cada herramienta

| Qué se vigila | Herramienta | Severidad |
|---|---|---|
| Que el equipo responda | Zabbix, ping | Crítica |
| Que el sitio web funcione | Zabbix, HTTP | Alta |
| Accesos SSH fallidos y correctos | Wazuh | Alta |
| Cambios en `/etc` | Wazuh, integridad de archivos | Crítica |
| Cambios en `/var/www/html` | Wazuh, integridad de archivos | Alta |

## 🧪 Tres pruebas controladas

### Prueba 1 · Fuerza bruta contra SSH

- **Qué pasó:** muchos intentos fallidos seguidos de un acceso correcto.
- **Qué vio Wazuh:** 26 fallos y 1 éxito, reunidos en una sola alerta crítica (regla 40112), relacionada con las técnicas [T1110](https://attack.mitre.org/techniques/T1110/) y [T1078](https://attack.mitre.org/techniques/T1078/) de MITRE ATT&CK.
- **Qué vio Zabbix:** nada, porque el servicio nunca dejó de funcionar.

**Por qué importa:** con solo monitoreo de disponibilidad, el acceso habría pasado inadvertido.

### Prueba 2 · Caída del servicio web

- **Qué pasó:** detuvimos Nginx con el equipo encendido.
- **Qué vio Zabbix:** HTTP caído, mientras el ping seguía bien. El incidente duró 3 minutos.
- **Respuesta:** reiniciar el servicio.

### Prueba 3 · Cambio no autorizado en el sitio web

- **Qué pasó:** se creó un archivo en `/var/www/html`.
- **Qué vio Wazuh:** la creación, en menos de 20 segundos (regla 554), con las huellas SHA-256 del archivo como evidencia. Al borrarlo, registró la eliminación (regla 553).

## 🧭 Cómo decidir la respuesta

| Zabbix | Wazuh | Qué es | Qué hacer |
|---|---|---|---|
| Alerta | Sin alerta | Probable falla de operación | Revisar registros y reiniciar el servicio |
| Sin alerta | Alerta | Probable incidente de seguridad | Aislar, investigar y cambiar credenciales |
| Alerta | Alerta | Ataque con impacto en el servicio | Contener primero y conservar la evidencia |

La última fila es nuestra conclusión de diseño: no la probamos en el laboratorio.

## 🐛 El problema que encontramos

La alerta «SSH caído» estuvo activa más de una hora, aunque SSH funcionaba. La causa: Zabbix revisaba el puerto **777**, que veníamos usando en el laboratorio anterior, y aquí el servicio estaba en el **22**. Corregimos el puerto y la alerta falsa desapareció.

## 💡 Qué aprendí

- Disponibilidad y seguridad responden preguntas distintas, y se necesitan las dos.
- Una alerta mal configurada confunde tanto como no tener alertas.
- Antes de usar una alerta como evidencia, hay que comprobar que mide lo correcto.

## 🚀 Qué mejoraría

- Bloquear automáticamente la IP de origen cuando se detecte fuerza bruta.
- Usar llaves SSH en lugar de contraseñas.
- Reunir las alertas de ambas herramientas en un solo panel, porque la correlación la hicimos a mano.
- Vigilar también el FortiGate y los propios servidores de monitoreo.
