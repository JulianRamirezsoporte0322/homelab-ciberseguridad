# 🛡️ Homelab de Ciberseguridad

Documentación de mi aprendizaje práctico en **pfSense**, **Windows Server**, **Wazuh** y servicios con **Docker**, como estudiante de Ingeniería de Telecomunicaciones.

> Cada práctica incluye objetivos, pasos, problemas encontrados y lo que aprendí.

## 🎯 Objetivo

Construir un laboratorio virtual sobre Proxmox: un firewall (pfSense), un dominio (Windows Server), un SIEM (Wazuh) y un conjunto de servicios de monitoreo e inventario en Docker, para practicar defensa y ataque controlado en una red aislada.

## 🖥️ Infraestructura

| Componente | Especificación |
|---|---|
| Hipervisor | Proxmox VE |
| CPU | AMD Ryzen 5 2600 (6 núcleos / 12 hilos) |
| RAM | 32 GB |
| NVMe | 512 GB (discos de VMs) |
| HDD | 4 TB (ISOs, backups, datos de Docker) |

| Red | Segmento | Uso |
|---|---|---|
| vmbr0 | 192.168.1.0/24 | Casa y servicios Docker |
| vmbr1 | 192.168.10.0/24 | Laboratorio aislado detrás de pfSense |

Más detalle en [`01-fundamentos/inventario-homelab.md`](01-fundamentos/inventario-homelab.md) y [`01-fundamentos/diagrama-red.md`](01-fundamentos/diagrama-red.md).

## 🗺️ Roadmap

### 1. Fundamentos
- [ ] Instalar y configurar Proxmox VE
- [ ] Crear bridge aislado vmbr1 para el laboratorio
- [ ] Diseñar el diagrama de red del laboratorio
- [ ] Documentar direccionamiento IP y segmentos
- [ ] Documentar inventario de VMs

### 2. pfSense
- [ ] Instalación con interfaces WAN y LAN
- [ ] Configurar DHCP y DNS
- [ ] Reglas básicas de firewall
- [ ] NAT y port forwarding
- [ ] VLANs
- [ ] VPN (OpenVPN / WireGuard)

### 3. Windows Server
- [ ] Instalación de Windows Server 2022 (con drivers VirtIO)
- [ ] Active Directory y creación de dominio
- [ ] Usuarios, grupos y unidades organizativas
- [ ] DNS y DHCP
- [ ] Políticas de grupo (GPO)
- [ ] Unir equipos cliente al dominio

### 4. Wazuh
- [ ] Instalar servidor Wazuh (all-in-one)
- [ ] Desplegar agente en Windows Server
- [ ] Desplegar agente en cliente Windows
- [ ] Revisar y entender alertas
- [ ] Reglas personalizadas
- [ ] Recibir logs de pfSense por syslog

### 5. Integración y pruebas
- [ ] Simular fuerza bruta contra RDP y verificar alerta
- [ ] Escaneo con Nmap y detección en Wazuh
- [ ] Documentar lecciones aprendidas

### 6. Servicios con Docker
- [ ] VM Ubuntu Server con Docker y Docker Compose
- [ ] Uptime Kuma
- [ ] Zabbix
- [ ] GLPI
- [ ] Stirling PDF
- [ ] Zabbix monitoreando pfSense y el laboratorio

### 7. Laboratorios de ciberseguridad
- [ ] VM Windows 11 unida al dominio
- [ ] Ubuntu Server como víctima con agente Wazuh
- [ ] Kali Linux: escaneo y ataques controlados
- [ ] Documentar detecciones en Wazuh

## 📁 Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `01-fundamentos/` | Proxmox, redes, diagrama e inventario |
| `02-pfsense/` | Instalación, reglas, VLANs, VPN |
| `03-windows-server/` | AD, DNS, DHCP, GPO |
| `04-wazuh/` | Servidor, agentes, reglas, integración |
| `05-integracion-pruebas/` | Simulaciones de ataque y detecciones |
| `06-docker/` | Zabbix, GLPI, Uptime Kuma, Stirling PDF |
| `07-labs-ciberseguridad/` | Windows 11, Ubuntu víctima, Kali |

## 🧰 Herramientas

- Proxmox VE
- pfSense CE
- Windows Server 2022 y Windows 11
- Wazuh
- Ubuntu Server y Kali Linux
- Docker y Docker Compose
- Zabbix, GLPI, Uptime Kuma, Stirling PDF
- Git y GitHub

## 🔗 Otros proyectos

- [orquestador-red-multimarca](https://github.com/JulianRamirezsoporte0322/orquestador-red-multimarca)

## 📬 Contacto

GitHub: [@JulianRamirezsoporte0322](https://github.com/JulianRamirezsoporte0322)

---
*Última actualización: diciembre 2026*
