Portfolio SOC – Rubén Ortiz

Casos prácticos de analista SOC de nivel 1 y seguridad perimetral, hechos en un laboratorio propio. Cada caso incluye qué hice, los problemas que encontré y cómo los resolví, el análisis de las alertas y una nota de triaje como las de un SOC real. Las capturas son reales.

La parte de administración de sistemas (Active Directory, DNS, DHCP…) está en mi Portfolio de Sistemas.

Laboratorio
Máquina	Sistema	Función
FGT-LAB	FortiGate-VM 7.4	Firewall perimetral entre la red de la oficina y el exterior
soc-wazuh1	Ubuntu Server 24.04 + Wazuh 4.14	SIEM: recibe y analiza los logs de los equipos y del firewall
PC-ANTONIO	Windows 11 Enterprise + Sysmon + agente de Wazuh	Equipo de un empleado

Todo funciona en VMware Workstation, en una red aislada.

PC-ANTONIO ──► FortiGate ──► Red del laboratorio ──► Internet
     │              │
     └── agente ────┴── syslog ──► Wazuh (SIEM)
Casos
#	Caso	Qué demuestra
01	Phishing contra Microsoft 365	Análisis de un correo de phishing: cabeceras, SPF, DKIM y DMARC
02	Fraude del proveedor (BEC)	Investigación de un fraude por correo suplantando a un proveedor
03	Detección en Windows con Wazuh	Inicios de sesión fallidos y creación de un administrador no autorizado: triaje, contención y escalado
04	Sysmon + Wazuh	Detección de reconocimiento y de PowerShell codificado; distinguir falsos positivos
05	Firewall perimetral con FortiGate	Políticas, NAT y segmentación; análisis de los logs del firewall
06	Logs del FortiGate en Wazuh	Integración por syslog, diagnóstico por capas, fuerza bruta contra el firewall y regla de detección propia
07	Análisis de indicadores de compromiso	Hashes, IP, dominios y URL con VirusTotal, AbuseIPDB y urlscan.io; phishing real; detección de malware de Defender en el SIEM
Herramientas

SIEM y detección: Wazuh, Sysmon, Microsoft Defender, reglas y decodificadores de Wazuh
Red y perímetro: FortiGate (políticas, NAT, DHCP, syslog), tcpdump
Inteligencia de amenazas: VirusTotal, AbuseIPDB, urlscan.io, OpenPhish
Sistemas: Windows 11, Ubuntu Server, PowerShell, Linux, VMware Workstation

Formación
CFGS Administración de Sistemas Informáticos en Red (ASIR)
Cisco Networking Academy: Introducción a la Ciberseguridad y Hacker Ético
Fortinet: ruta Secure Networking (en curso)
