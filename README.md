#Ciberseguridad Industrial: Explotación de Protocolo Modbus TCP
⚠️ Disclaimer

Este proyecto ha sido desarrollado con fines estrictamente académicos y educativos. El objetivo es demostrar las debilidades de los protocolos industriales antiguos para mejorar su defensa.

    No utilices estos scripts en redes reales o entornos de producción sin autorización explícita.

    El autor no se hace responsable del mal uso de esta información.



Este repositorio contiene la **Prueba de Concepto (PoC)** completa para demostrar vulnerabilidades críticas en infraestructuras industriales (OT). Se simula un ataque a una planta química virtual utilizando técnicas de **ARP Spoofing (Man-in-the-Middle)** e **Inyección de Comandos Modbus**, logrando desbordar tanques y manipular el proceso físico sin autorización.

---

##  Estructura del Repositorio

A continuación se describe el contenido de este proyecto:

### Documentación
* **`credenciales.txt`**: Contiene los usuarios, contraseñas (root/user) y el **orden estricto de encendido** de las máquinas virtuales para evitar errores de red.
* **`guia_para_el_ataque.txt`**: Guía paso a paso detallada de todo el procedimiento realizado, desde la configuración de red hasta la ejecución de los scripts.
* **`repositorio_original_video.txt`**: Enlaces para descargar las máquinas virtuales (GRFICSv2) y el enlace a **mi video demostrativo** de la práctica.

### Scripts de Ataque (Python + Scapy)
* **`ataque.py`**: Script de **ARP Spoofing**. Intercepta el tráfico entre el PLC y el Router/HMI, permitiendo espiar la red (MitM).
* **`inyector.py`** (Bazooka): Script de **Inyección Modbus**. Fuerza el cierre de las válvulas de salida y abre las de entrada al 100%, causando un desbordamiento físico en la simulación.

### Archivos de Configuración del PLC (OpenPLC)
Archivos necesarios para corregir y levantar el servidor OpenPLC en la máquina virtual:
* **`server.js`**: Archivo parcheado para evitar errores de *SerialPort* en el servidor web.
* **`simplified_te.st`**: Código lógico (ST) que controla la planta química (Tennessee Eastman).
* **`node-v9.11.2-linux-x86.tar.xz`**: Binarios de Node.js requeridos para ejecutar el servidor.

---

## scenario del Ataque

El laboratorio simula una red ICS (Industrial Control System) con la siguiente arquitectura:

| Dispositivo | IP | Rol |
| :--- | :--- | :--- |
| **Workstation** | `192.168.95.5` | Atacante (Kali/Linux) con Scapy. |
| **PLC OpenPLC** | `192.168.95.2` | Controlador lógico que maneja las válvulas. |
| **ScadaBR** | `192.168.90.5` | HMI (Pantalla de supervisión del operador). |
| **Simulación 3D** | `192.168.95.10` | Renderizado físico del tanque químico. |

### Vulnerabilidades Explotadas
1.  **Falta de Autenticación en Modbus TCP:** El protocolo no verifica quién envía los comandos. Cualquiera con acceso a la red puede escribir en los registros (Coils/Registers).
2.  **Falta de Cifrado (ARP):** La red confía ciegamente en las direcciones MAC, permitiendo la suplantación de identidad.

---

## Instalación y Corrección del PLC

Si descargas la VM original de GRFICSv2, el PLC suele fallar. Sigue estos pasos usando los archivos de este repo para arreglarlo:

1.  Transfiere `node-v9...`, `server.js` y `simplified_te.st` a la máquina virtual del PLC.
2.  Ejecuta en la terminal del PLC:

```bash
# 1. Descomprimir Node
tar -xvf node-v9.11.2-linux-x86.tar.xz

# 2. Reemplazar el servidor parcheado
cp server.js OpenPLC_v2/server.js

# 3. Cargar la lógica química
cp simplified_te.st OpenPLC_v2/st_files/openplc.st

# 4. Compilar (Seleccionar opción 1 - Blank)
cd OpenPLC_v2
sudo ./build.sh

# 5. Iniciar el Servidor
sudo /home/user/node-v9.11.2-linux-x86/bin/node server.js
