# 🛡️ Homelab de Ciberseguridad

Documentación de mi aprendizaje práctico en **pfSense**, **Windows Server** y **Wazuh**, como estudiante de Ingeniería de Telecomunicaciones.

> Cada práctica incluye objetivos, pasos, problemas encontrados y lo que aprendí.

## 🎯 Objetivo

Construir un laboratorio virtual de red segura: un firewall (pfSense), un dominio (Windows Server) y un SIEM (Wazuh) que detecte lo que pasa en toda la red.

## 🗺️ Roadmap

### 1. Fundamentos
- [ ] Instalar virtualizador (VirtualBox / VMware)
- [ ] Diseñar el diagrama de red del laboratorio
- [ ] Documentar direccionamiento IP y segmentos

### 2. pfSense
- [ ] Instalación con interfaces WAN y LAN
- [ ] Configurar DHCP y DNS
- [ ] Reglas básicas de firewall
- [ ] NAT y port forwarding
- [ ] VLANs
- [ ] VPN (OpenVPN / WireGuard)

### 3. Windows Server
- [ ] Instalación de Windows Server 2022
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

## 📁 Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `01-fundamentos/` | Virtualización y redes básicas |
| `02-pfsense/` | Instalación, reglas, VLANs, VPN |
| `03-windows-server/` | AD, DNS, DHCP, GPO |
| `04-wazuh/` | Servidor, agentes, reglas, integración |
| `05-laboratorio-integrado/` | Diagrama final y pruebas |

## 🧰 Herramientas

- pfSense CE
- Windows Server 2022
- Wazuh
- VirtualBox / VMware
- Git y GitHub

## 🔗 Otros proyectos

- [orquestador-red-multimarca](https://github.com/JulianRamirezsoporte0322/orquestador-red-multimarca)

## 📬 Contacto

GitHub: [@JulianRamirezsoporte0322](https://github.com/JulianRamirezsoporte0322)

---
*Última actualización: diciembre 2026*
