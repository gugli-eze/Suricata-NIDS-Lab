# 🛡️ Implementación de NIDS con Suricata y Análisis de Tráfico en Tiempo Real

## 📌 Descripción del Proyecto
Este proyecto consiste en el despliegue, configuración y validación de un **Sistema de Detección de Intrusiones en Red (NIDS)** basado en **Suricata**, implementado en un entorno de laboratorio virtualizado en Linux.

El objetivo principal es monitorear el tráfico de red en tiempo real, detectar actividades de reconocimiento y vectores de ataque comunes mediante **firmas/reglas personalizadas**, y registrar los eventos de seguridad para su posterior análisis e investigación dentro de un centro de operaciones de seguridad (SOC).

---

## 🛠️ Arquitectura e Infraestructura
* **Motor NIDS / Sensor:** Ubuntu Server (Suricata operando en Modo Promiscuo)
* **Máquina Atacante:** Kali Linux (Generador de vectores de prueba)
* **Hipervisor / Entorno:** Oracle VirtualBox (Red NAT dedicada)
* **Herramientas de Diagnóstico y Ataque:** `ping`, `nmap`, `curl`, `tail`

---

## 📝 Reglas de Detección Implementadas
Se redactaron e implementaron las siguientes firmas personalizadas en `/var/lib/suricata/rules/local.rules`:

1. **Detección de Reconocimiento ICMP (Ping Sweep):**
   * *Mensaje (`msg`):* `[SOC-ALERT] Escaneo ICMP/Ping Detectado`
   * *Firma:* `alert icmp any any -> any any (msg:"(SOC-ALERT) Escaneo ICMP/Ping Detectado"; itype:8; sid:1000001; rev:1;)`

2. **Detección de Escaneo de Puertos TCP SYN (Nmap):**
   * *Mensaje (`msg`):* `[SOC-ALERT] Posible Escaneo TCP SYN`
   * *Firma:* `alert tcp any any -> any any (msg:"(SOC-ALERT) Posible Escaneo TCP SYN"; flags:S; threshold: type threshold, track by_src, count 10, seconds 5; sid:1000002; rev:1;)`

3. **Detección de Inyección HTTP / Travesía de Directorios:**
   * *Mensaje (`msg`):* `[SOC-ALERT] Intento de Directory Traversal`
   * *Firma:* `alert http any any -> any any (msg:"(SOC-ALERT) Intento de Directory Traversal"; flow:to_server,established; content:"/etc/passwd"; http_uri; sid:1000003; rev:1;)`

---

## 🔍 Pruebas, Ejecución y Evidencias Visuales

### 1. Configuración de Infraestructura y Red NAT
Se configuró un segmento de Red NAT dedicado en VirtualBox y se habilitó el **Modo Promiscuo** (*Permitir todo*) en la interfaz de red de Ubuntu Server para permitir la captura completa de tráfico de Capa 2 y Capa 3.

<p align="center">
  <img src="img/01-config-red-nat.jpg" width="800" alt="Configuración Red NAT VirtualBox">
</p>

---

### 2. Verificación de Conectividad e Identificación de IPs
Validación de la asignación de direccionamiento IP en el segmento de red y prueba de conectividad bidireccional previa a la fase de inspección de tráfico.

<p align="center">
  <img src="img/02-verificacion-ping.jpg" width="800" alt="Verificación de Conectividad Ping">
</p>

---

### 3. Carga de Reglas Personalizadas en Suricata
Inspección del archivo `local.rules` con la lógica de detección activa para las tres firmas creadas.

<p align="center">
  <img src="img/03-reglas-local-suricata.jpg" width="800" alt="Reglas Creadas en Suricata">
</p>

---

### 4. Simulación de Tráfico y Vectores de Prueba (Kali Linux)
Ejecución secuencial de pruebas desde la máquina atacante Kali Linux para activar las firmas de detección:

#### A. Simulación de Tráfico ICMP (`ping`)
<p align="center">
  <img src="img/04a-ejecucion-ping-kali.jpg" width="800" alt="Ejecución de Ping desde Kali">
</p>

#### B. Simulación de Escaneo TCP SYN (`nmap`)
<p align="center">
  <img src="img/04b-ejecucion-nmap-kali.jpg" width="800" alt="Ejecución de Nmap desde Kali">
</p>

#### C. Simulación de Directory Traversal (`curl`)
<p align="center">
  <img src="img/04c-ejecucion-curl-kali.jpg" width="800" alt="Ejecución de Curl desde Kali">
</p>

---

### 5. Detección y Registro de Alertas en Tiempo Real (`fast.log`)
Monitoreo activo del archivo `/var/log/suricata/fast.log` en el servidor sensor. Se confirmó la generación instantánea de las alertas etiquetadas con `[SOC-ALERT]` correspondientes a cada evento generado.

#### A. Alerta Generada por Tráfico ICMP
<p align="center">
  <img src="img/05a-alerta-ping.jpg" width="800" alt="Alerta ICMP en log">
</p>

#### B. Alerta Generada por Escaneo Nmap
<p align="center">
  <img src="img/05b-alerta-nmap.jpg" width="800" alt="Alerta Nmap en log">
</p>

#### C. Alerta Generada por Solicitud HTTP Maliciosa
<p align="center">
  <img src="img/05c-alerta-curl.jpg" width="800" alt="Alerta Curl en log">
</p>

---

## 🎯 Conclusiones y Habilidades Adquiridas
* **Análisis de Protocolos:** Comprensión práctica del comportamiento de cabeceras en protocolos ICMP, TCP (SYN flags) y HTTP.
* **Ingeniería de Detección:** Diseño, prueba y ajuste de umbrales (`threshold`) en firmas de NIDS para evitar falsos positivos y ruido en el SOC.
* **Operaciones en Linux:** Administración de servicios del sistema, configuración de interfaces de red en modo promiscuo e inspección de logs en tiempo real.
