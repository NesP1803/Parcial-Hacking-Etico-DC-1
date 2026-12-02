# Hacking Ético – DC-1 VulnHub

## Link Video DC-1 

https://youtu.be/8zokYQfTK8g
## Descripción del proyecto

Este repositorio documenta una práctica de pruebas de penetración (pentesting) realizada sobre la máquina virtual DC-1 de VulnHub, como parte del parcial del tercer corte de la asignatura Ética del Hacking.

La práctica comprende el reconocimiento de red, la enumeración de servicios, la identificación de vulnerabilidades, la explotación de una aplicación web y el escalamiento de privilegios hasta obtener acceso administrativo al sistema y recuperar la bandera final.

## Información académica

| Campo | Información |
|---|---|
| Institución | Universitaria Tecnológica de Santander |
| Programa | Ingeniería de Sistemas |
| Asignatura | Ética del Hacking |
| Grupo | E196 |
| Actividad | Parcial del tercer corte |
| Fecha | 1 de diciembre de 2026 |

### Integrantes

- Nelson Enrique Sierra Perez
- Angel David Rey

## Objetivo general

Realizar una prueba de penetración en un entorno virtual controlado sobre la máquina DC-1, aplicando técnicas de hacking ético para identificar vulnerabilidades, evaluar su impacto y establecer medidas de mitigación.

## Herramientas utilizadas

| Herramienta | Función |
|---|---|
| VirtualBox | Virtualización del entorno de laboratorio |
| Kali Linux | Sistema operativo de auditoría |
| DC-1 | Máquina virtual vulnerable |
| ARP Scan | Descubrimiento de dispositivos en la red |
| Nmap | Escaneo de puertos y servicios |
| cURL | Inspección de encabezados HTTP |
| Metasploit Framework | Evaluación y explotación de vulnerabilidades |
| Meterpreter | Administración de la sesión obtenida |
| LinEnum | Enumeración local del sistema Linux |
| GTFOBins | Consulta de riesgos asociados a binarios Unix |

## Entorno de laboratorio

La práctica se desarrolló mediante una red virtual de tipo solo anfitrión (Host-Only), permitiendo la comunicación entre las máquinas virtuales.

| Componente | Configuración |
|---|---|
| Máquina auditora | Kali Linux |
| Máquina objetivo | DC-1 |
| Dirección IP de Kali Linux (eth1) | 192.168.56.103 |
| Dirección IP de DC-1 | 192.168.56.104 |
| Segmento de red | 192.168.56.0/24 |
| Plataforma | Oracle VirtualBox |

## Metodología

### 1. Reconocimiento de red

Identificación de los dispositivos activos dentro del segmento de red virtual y verificación de la conectividad entre Kali Linux y DC-1.

### 2. Enumeración de servicios

Mediante Nmap se identificaron los siguientes puertos y servicios disponibles en la máquina objetivo:

| Puerto | Servicio | Versión |
|---|---|---|
| 22/TCP | SSH | OpenSSH 6.0p1 |
| 80/TCP | HTTP | Apache 2.2.22 |
| 111/TCP | RPCBind | 2-4 |
| 58079/TCP | RPC Status | 1 |

### 3. Identificación de vulnerabilidades

El análisis del servicio HTTP permitió identificar las siguientes tecnologías:

- Drupal 7.
- Apache 2.2.22.
- PHP 5.4.45.
- Debian GNU/Linux.

Se identificó la vulnerabilidad Drupalgeddon2, registrada como CVE-2018-7600, relacionada con la ejecución remota de código en versiones vulnerables de Drupal.

### 4. Explotación

Se utilizó Metasploit Framework para validar la vulnerabilidad identificada y establecer una sesión Meterpreter sobre la máquina objetivo.

El acceso inicial se obtuvo bajo el usuario www-data, correspondiente al servicio web.

### 5. Enumeración local

Se utilizó LinEnum para recopilar información sobre el sistema operativo, usuarios, grupos, permisos y configuraciones potencialmente inseguras.

La enumeración permitió identificar:

- Debian GNU/Linux 7 (Wheezy).
- Kernel Linux 3.2.0-6-486.
- Usuario inicial www-data.
- Configuraciones inseguras de permisos y privilegios.

### 6. Escalamiento de privilegios

Se identificó una configuración insegura asociada al binario find y sus privilegios especiales, permitiendo obtener acceso elevado al sistema.

### 7. Obtención de la bandera final

Como resultado del escalamiento de privilegios, se consiguió acceder al directorio administrativo /root y recuperar el archivo thefinalflag.txt, cumpliendo el objetivo principal del laboratorio.

## Resultados obtenidos

- Identificación de la máquina objetivo.
- Reconocimiento de puertos y servicios activos.
- Identificación de Drupalgeddon2.
- Obtención de una sesión Meterpreter.
- Enumeración del sistema operativo.
- Escalamiento de privilegios.
- Recuperación de la bandera final.
- Cumplimiento del objetivo principal de la práctica.

## Recomendaciones de seguridad

- Actualizar Drupal a una versión con soporte vigente.
- Actualizar el sistema operativo y sus componentes.
- Aplicar el principio de mínimo privilegio.
- Auditar los permisos SUID de los ejecutables.
- Deshabilitar servicios innecesarios.
- Implementar controles de acceso y segmentación de red.
- Realizar evaluaciones periódicas de vulnerabilidades.
- Implementar mecanismos de monitoreo y detección de intrusiones.

## Referencias

- VulnHub: https://www.vulnhub.com/
- Kali Linux: https://www.kali.org/
- Nmap: https://nmap.org/
- Metasploit: https://www.metasploit.com/
- LinEnum: https://github.com/rebootuser/LinEnum
- GTFOBins: https://gtfobins.github.io/
- CVE-2018-7600: https://nvd.nist.gov/vuln/detail/CVE-2018-7600
- Drupal Security Advisory: https://www.drupal.org/sa-core-2018-002

## Aviso legal y ético

Este proyecto fue desarrollado exclusivamente con fines educativos, dentro de un entorno virtual controlado y autorizado. Las técnicas y herramientas empleadas no deben utilizarse sobre sistemas de terceros sin autorización expresa.

---

**Ingeniería de Sistemas – Ética del Hacking – 2026**
