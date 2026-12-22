# SmartCrop Control
 
**Sistema integrado de sensorización agrícola, telemetría MQTT y control de actuadores sobre arquitectura distribuida.**
 
Proyecto Intermodular del ciclo formativo de grado superior **Administración de Sistemas Informáticos en Red (ASIR)**, curso 2026/27 · IES Triana.
 
**Autor:** Antonio Pilar Moya
 
---
 
## Descripción
 
**SmartCrop Control** es una solución IoT *on-premise* en red local (LAN) para **monitorizar el microclima de un cultivo o invernadero** y **accionar su riego** con trazabilidad completa. La arquitectura es distribuida y se reparte en dos nodos:
 
- **Nodo de campo (ESP32 PLUS):** lee cinco sensores, muestra información local en una pantalla **OLED I2C**, publica la telemetría en formato **JSON** mediante **MQTT** y gobierna el relé y la minibomba de riego.
- **Servidor central (Raspberry Pi 5, 8 GB, Ubuntu Server sin entorno gráfico):** ejecuta el bróker **Eclipse Mosquitto**, un suscriptor en **Python 3** que valida los datos y los guarda en **MariaDB**, y **Apache2 + PHP** para servir el panel web de cinco secciones.
 
**Problema que resuelve:** las soluciones comerciales de sensorización agrícola suelen requerir equipos propietarios, licencias anuales y servidores de terceros (*vendor lock-in*), lo que compromete la privacidad de los datos y obliga a tener Internet permanente. SmartCrop Control ofrece una alternativa **autónoma, modular y 100 % software libre** para pequeñas y medianas explotaciones.
 
---
 
## Control de cambios (diciembre 2026)
 
Durante el desarrollo se produjo un **pivote técnico autorizado por el departamento** para aprovechar el material disponible en el IES Triana, que presta parte del hardware.
 
| Aspecto | Planteamiento inicial | Arquitectura actual |
|---------|-----------------------|---------------------|
| Captación | Sensor DHT22 conectado por GPIO a la Raspberry Pi | **ESP32 PLUS** con 5 sensores (ADC / I2C) |
| Transporte | Lectura directa en la propia placa | **MQTT** (publicación/suscripción) con **Eclipse Mosquitto** en la Raspberry Pi 5 |
| Pantalla local | No incluida | **OLED I2C** en el nodo de campo |
| Actuadores | Módulo de relés conectado a la Raspberry Pi | Relé y **minibomba** gobernados por el ESP32 |
| Base de datos | MySQL con 4 tablas | **MariaDB** con 5 tablas (se añade `SENSORES`) |
| Panel web | 4 pantallas | **5 secciones**: Dashboard, Monitorización, Control, Dispositivos y Administración |
| Cortafuegos | UFW con SSH y web | UFW con 22, 80, 443 y **1883 solo para la LAN** |
 
**Motivos y consecuencias:**
 
- Resuelve la adaptación de señales analógicas (ADC) y buses I2C y **desacopla la adquisición de la capa de servidor**.
- Permite avanzar en casa con **pruebas simuladas o locales**, reservando las **validaciones físicas de campo** para el laboratorio del IES Triana.
- **VPN (WireGuard) y Cloudflare Tunnel** quedan únicamente como **mejora opcional final**. El núcleo del proyecto sigue siendo exclusivamente LAN, sin exponer puertos a Internet.
 
---
 
## Justificación y objetivos
 
### Justificación
 
- Optimizar el uso de los recursos hídricos y reducir costes operativos.
- Mantener el **control absoluto de los datos**, sin servicios cloud de pago.
- Ofrecer una solución modular y de bajo consumo basada en software libre.
 
### Objetivo general
 
Desarrollar e implementar una solución IoT distribuida y una infraestructura de servidor concentradora, formada por un nodo **ESP32 PLUS** (transporte **MQTT**) y una **Raspberry Pi 5** con Ubuntu Server (sin entorno gráfico), que permita la monitorización ambiental y la automatización del riego agrícola en red local.
 
### Objetivos específicos
 
- **Sistemas:** configurar y endurecer Ubuntu Server (usuarios, permisos y servicios).
- **Servicios de red y web:** desplegar Apache para el panel de administración y cifrar el acceso con **HTTPS (SSL/TLS)**.
- **Mensajería IoT:** desplegar y asegurar el bróker **Eclipse Mosquitto** para recibir la telemetría JSON y coordinar las órdenes de actuación.
- **Bases de datos:** diseñar una base de datos relacional para el histórico de lecturas y crear usuarios con **mínimo privilegio**.
- **Hardware e IoT:** programar el ESP32 PLUS (cinco sensores, OLED I2C, relé y minibomba) y el suscriptor en Python 3 que valida e inserta los datos en MariaDB.
- **Seguridad y alta disponibilidad:** configurar **UFW**, automatizar **copias de seguridad** con Cron sobre el SSD y documentar la fase de pruebas y validación.
 
---
 
## Arquitectura y tecnologías
 
El sistema se estructura en **cinco capas independientes**:
 
| Capa | Descripción |
|------|-------------|
| **1. Sensores de campo** | Temperatura lineal, humedad de suelo (sonda capacitiva), luz, presión barométrica y sonido/humedad ambiental |
| **2. Nodo de control (ESP32 PLUS)** | Lectura por ADC / I2C, pantalla OLED I2C, cliente MQTT y control local de relé y minibomba |
| **3. Red local (Wi-Fi + MQTT)** | Transporte de cargas JSON dentro de la LAN, sin salir a Internet |
| **4. Servidor local (Raspberry Pi 5)** | Ubuntu Server headless, Mosquitto, suscriptor Python 3, MariaDB, Apache2 + PHP y UFW |
| **5. Aplicación web LAN** | Panel responsive de cinco secciones, accesible desde PC, tablet o móvil |
 
Flujo de órdenes de control: **Web → Raspberry Pi 5 → MQTT → ESP32 PLUS → riego**.
 
### Tecnologías y módulos de ASIR relacionados
 
| Área / Módulo ASIR | Tecnologías y configuración | Aplicación en el proyecto |
|--------------------|-----------------------------|---------------------------|
| **Hardware** (FH) | Raspberry Pi 5 (8 GB), ESP32 PLUS, 5 sensores, OLED I2C, módulo de relé de 2 canales, minibomba de agua, cableado Dupont | Adquisición de datos, visualización local y accionamiento del riego |
| **Sistemas Operativos** (ISO / ASO) | **Ubuntu Server ARM64** sin entorno gráfico, Bash, Cron, microSD de 32 GB + **SSD externo de 2 TB** | Administración de usuarios y servicios; el SSD se reserva para copias de seguridad y almacenamiento persistente |
| **Redes y Servicios** (PAR / SRI) | **IP estática** (`X.X.X.X/X`, pendiente de fijar en la LAN), **SSH**, **MQTT (Eclipse Mosquitto)**, Apache2 | Direccionamiento en la LAN, administración remota, mensajería y servidor web |
| **Seguridad** (SAD) | **UFW**, OpenSSL (HTTPS), contraseñas con hash, roles Administrador / Operador | Filtrado del tráfico, cifrado y control de acciones críticas |
| **Bases de Datos** (GBD / ASGBD) | **MariaDB** (`smartcrop_db`) | Usuarios, dispositivos, sensores, lecturas y auditoría con integridad referencial |
| **Web y Scripts** (IAW) | **PHP 8.x**, HTML5 / CSS3 / JavaScript, **Python 3** | Panel web, API local y suscriptor MQTT → JSON → MariaDB |
 
### Seguridad de red (UFW)
 
| Puerto | Servicio | Alcance |
|--------|----------|---------|
| 22/TCP | SSH | Administración remota |
| 80/TCP | HTTP | Redirige el tráfico a HTTPS |
| 443/TCP | HTTPS (SSL/TLS) | Panel web |
| 1883/TCP | MQTT | **Solo desde la subred LAN** |
 
El acceso al panel queda restringido a la red local. No se exponen puertos hacia Internet.
 
---
 
## Funcionalidades principales
 
El panel web se organiza en **cinco secciones**:
 
- **Dashboard:** resumen del cultivo con las cinco lecturas actuales, indicadores de estado y acceso rápido al riego.
- **Monitorización:** gráficas históricas consultadas desde MariaDB, con selector de sensores y de rango temporal.
- **Control:** interruptores ON/OFF para relé y minibomba. Solo el rol *Administrador* puede accionarlos; el *Operador* tiene modo consulta.
- **Dispositivos:** estado de los nodos (ESP32 PLUS y Raspberry Pi 5), topics MQTT y correspondencia con la pantalla OLED.
- **Administración:** gestión de usuarios, configuración de alertas y registro de auditoría (quién, qué actuador, qué nodo y cuándo).
 
Otras funciones:
 
- **Autenticación y roles** con contraseñas almacenadas como hash.
- **Copias de seguridad automáticas** de la base de datos con Bash + Cron, almacenadas en el SSD de 2 TB.
- **Lecturas reales y simuladas:** cada lectura indica su origen (`mqtt` o `sim`), lo que permite probar el sistema sin el hardware de campo.
 
### Modelo de datos
 
La base de datos `smartcrop_db` tiene cinco tablas relacionadas por claves foráneas:
 
- `USUARIOS` → `DISPOSITIVOS`: un usuario registra N dispositivos.
- `DISPOSITIVOS` → `SENSORES`: un dispositivo contiene N sensores.
- `SENSORES` → `LECTURAS_SENSORES`: un sensor genera N lecturas.
- `USUARIOS` y `DISPOSITIVOS` → `REGISTRO_ACTUACIONES`: cada actuación identifica a un usuario y a un dispositivo.
 
---
 
## Planificación
 
El proyecto se desarrolla en **7 fases (épicas)** entre **septiembre de 2026 y junio de 2027**, gestionadas en Jira:
 
| Fase | Épica | Fechas | Contenido principal |
|:----:|-------|--------|---------------------|
| **1** | Elección de idea y viabilidad | 15/09/2026 – 22/09/2026 | Definición de la necesidad, viabilidad técnica y propuesta de idea |
| **2** | Anteproyecto y planificación inicial | 23/09/2026 – 15/11/2026 | Memoria del anteproyecto, tablero Jira, repositorio y GitHub Pages |
| **3** | Diseño técnico de infraestructura y datos | 16/11/2026 – 20/12/2026 | Topología de red y UFW, modelo Entidad-Relación y tablas SQL, maquetas en Figma |
| **4** | Despliegue de SO y servicios | 08/01/2027 – 28/02/2027 | Ubuntu Server, IP estática y SSH, Apache, MariaDB, PHP, Mosquitto y reglas UFW |
| **5** | Desarrollo IoT y lógica de control | 01/03/2027 – 30/04/2027 | Programación del ESP32 PLUS, suscriptor Python, panel web y backups automáticos |
| **6** | Protocolo de pruebas y validación | 01/05/2027 – 20/05/2027 | Pruebas de conectividad (SSH, HTTP/HTTPS y MQTT), OLED, relé/minibomba, base de datos y UFW |
| **7** | Documentación final, memoria y defensa | 21/05/2027 – 15/06/2027 | Manuales, memoria final y preparación de la defensa |
 
---
 
## Estado actual
 
- **Fase 1 (Elección de idea y viabilidad):** finalizada.
- **Fase 2 (Anteproyecto):** finalizada.
- **Fase 3 (Diseño técnico):** en su tramo final, con la arquitectura distribuida, el modelo de datos de cinco tablas y el prototipo en Figma ya definidos.
- **Pruebas:** hasta disponer del hardware en el laboratorio, se trabaja con datos simulados o locales. La validación física de campo se realizará en el IES Triana.
 
---
 
## Diseño técnico
 
La documentación de diseño estará disponible en la carpeta **[`/docs`](./docs)** del repositorio:
 
- **Diagrama de topología** de la arquitectura de cinco capas.
- **Modelo Entidad-Relación** de la base de datos `smartcrop_db`.
- **Esquema de direccionamiento IP** (`X.X.X.X/X`) y políticas de UFW.
 
---
 
## Enlaces del proyecto
 
| Recurso | Enlace |
|---------|--------|
| Tablero Kanban (Jira) | [Tablero Kanban en Jira](https://iestriana-team-oqp27xh5.atlassian.net/jira/software/projects/SCRUM/boards/1) |
| Prototipo de la interfaz web (Figma) | [Simulación del panel de control en Figma](https://www.figma.com/make/8VaSUoeQfaq9c10xKLD8BL/Dise%C3%B1ar-panel-de-control-IoT?t=K7D7D8VqNrgRpoED-1) |
| Web del proyecto (GitHub Pages) | [https://antoniopilar.github.io/SmartCrop-Control/](https://antoniopilar.github.io/SmartCrop-Control/) |
| Repositorio | [github.com/AntonioPilar/SmartCrop-Control](https://github.com/AntonioPilar/SmartCrop-Control) |
 
---
 
## Autor
 
**Antonio Pilar Moya** · 2.º ASIR · IES Triana · Curso 2026/27
 
