# 🛡️ Route-Based VPN (VTI) con IPsec e IKEv1 en Cisco

## 👤 Perfil del Autor
- **Ingeniero/Desarrollador:** Edgardy Olivero Flores
- **Especialidad:** Seguridad Informática y Redes

## 🗺️ Arquitectura de Red
![Diagrama de Topología](Topologia.png)

## ⚙️ Resumen Técnico
Este repositorio documenta el diseño y despliegue de una **VPN Site-to-Site basada en enrutamiento (Route-Based VPN)** utilizando interfaces **VTI (Virtual Tunnel Interfaces)** sobre infraestructura Cisco vIOS.

A diferencia del modelo tradicional basado en políticas (Crypto Maps), la arquitectura VTI crea una interfaz lógica dedicada (`Tunnel0`) que soporta enrutamiento IP nativo. Esto permite dirigir el tráfico hacia el túnel mediante tablas de enrutamiento convencionales, simplificando drásticamente la escalabilidad y habilitando el soporte futuro para protocolos de enrutamiento dinámico sobre el canal seguro.

### 🔐 Diseño Criptográfico
Para garantizar la confidencialidad, integridad y autenticidad de los datos, se implementó la siguiente suite de seguridad:
* **Fase 1 (ISAKMP / IKEv1):** * Cifrado: AES-256
  * Integridad: SHA-256
  * Intercambio de Claves: Grupo Diffie-Hellman 14
  * Autenticación: Pre-Shared Key (PSK)
* **Fase 2 (IPsec):** * Protocolo: ESP (Encapsulating Security Payload)
  * Cifrado: AES-256
  * Integridad: HMAC-SHA-256
  * Operación: Modo Túnel

## 🛠️ Flujo de Despliegue
La configuración se estructuró de manera modular a través de la CLI de Cisco:
1. **Preparación Perimetral:** Configuración de direccionamiento público/privado y ruteo estático hacia la nube del ISP.
2. **Negociación ISAKMP:** Definición de políticas de intercambio y asociación del *Keyring* contra el peer remoto.
3. **Protección IPsec:** Creación del `transform-set` criptográfico y encapsulación dentro de un *IPsec Profile*.
4. **Instanciación del Túnel VTI:** Creación de la interfaz lógica punto a punto, definición de los *endpoints* públicos y aplicación del perfil de protección.
5. **Enrutamiento de Tráfico:** Inserción de rutas estáticas para inyectar el tráfico de las redes privadas (LAN) dentro del túnel VTI.

## 🔍 Auditoría y Diagnóstico
Para validar la correcta formación del túnel y la encriptación de los paquetes, se utilizan las siguientes herramientas de diagnóstico en la consola:

```ios
! Verificar que la negociación IKEv1 culminó exitosamente (Estado: QM_IDLE)
show crypto isakmp sa

! Confirmar la inyección y extracción de tráfico cifrado (Contadores encaps/decaps)
show crypto ipsec sa

! Obtener un resumen estructurado del túnel
show crypto session

! Validar que la interfaz lógica esté UP/UP
show ip interface brief
