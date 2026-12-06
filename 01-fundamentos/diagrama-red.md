# Inventario del homelab

**Fecha:** 2026-12-06
**Objetivo:** Documentar todas las VMs, redes y servicios del servidor Proxmox.

## Hardware

| Componente | Especificación |
|---|---|
| Hipervisor | Proxmox VE |
| CPU | AMD Ryzen 5 2600 (6 núcleos / 12 hilos) |
| RAM | 32 GB |
| NVMe | 512 GB (discos de VMs) |
| HDD | 4 TB (ISOs, backups, datos de Docker) |

## Redes

| Bridge | Segmento | Uso |
|---|---|---|
| vmbr0 | 192.168.1.0/24 | Casa: router, PC, Proxmox, WAN de pfSense, Docker host |
| vmbr1 | 192.168.10.0/24 | Laboratorio aislado detrás de pfSense |

## Máquinas virtuales

| VM | Rol | RAM | Disco | Red | IP |
|---|---|---|---|---|---|
| pfSense | Firewall | 2 GB | 16 GB | vmbr0 + vmbr1 | 192.168.10.1 (LAN) |
| Windows Server 2022 | AD / DNS / DHCP | 4 GB | 60 GB | vmbr1 | 192.168.10.10 |
| Wazuh | SIEM | 6 GB | 80 GB | vmbr1 | 192.168.10.20 |
| Windows 11 | Cliente del dominio | 4 GB | 64 GB | vmbr1 | 192.168.10.100 |
| Kali Linux | Pruebas de ataque | 4 GB | 40 GB | vmbr1 | 192.168.10.50 |
| Ubuntu Server | Víctima / laboratorios | 2 GB | 30 GB | vmbr1 | 192.168.10.30 |
| Docker host | Servicios | 6 GB | 80 GB | vmbr0 | 192.168.1.x (reservada) |

## Servicios en Docker (docker-host)

| Servicio | Función | Puerto |
|---|---|---|
| Zabbix | Monitoreo de infraestructura | (por definir) |
| GLPI | Inventario y mesa de ayuda | (por definir) |
| Uptime Kuma | Monitoreo de disponibilidad | (por definir) |
| Stirling PDF | Herramientas PDF | (por definir) |

## Perfiles de uso

| Perfil | VMs encendidas | RAM aprox. |
|---|---|---|
| Servicios 24/7 | Docker host | 6 GB |
| Lab AD + Wazuh | pfSense, Win Server, Wazuh, Win11 | 16 GB |
| Lab ataque/defensa | pfSense, Wazuh, Kali, Ubuntu, Win11 | 18 GB |

## Reglas del laboratorio
- Las máquinas de ataque y vulnerables solo van en vmbr1.
- Snapshot antes de cada práctica importante.
- No exponer ningún servicio a internet.
- No subir contraseñas ni claves al repositorio.

## Problemas encontrados y soluciones
- (Aquí iré anotando)

## Qué aprendí
- (Conceptos clave)
