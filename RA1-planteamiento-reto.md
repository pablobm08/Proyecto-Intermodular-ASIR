# RA1. Planteamiento del Reto y Análisis del Contexto

## 1. Análisis y Elección de Propuesta

### 1.1. Comparativa de las propuestas planteadas

Antes de iniciar el diseño técnico, se han analizado las dos propuestas disponibles en el entorno empresarial de Crevillent:

| Criterio | Propuesta 1: Asociación UNIFAM | Propuesta 2: Estudio CreviPlay |
| :--- | :--- | :--- |
| **Naturaleza de la entidad** | Asociación empresarial del sector textil/alfombrista (más de 15 empresas). | Estudio independiente de desarrollo de videojuegos. |
| **Situación tecnológica inicial** | Nula: carece de servidores propios, red centralizada y catálogo unificado. | Parcial: requiere entornos de compilación, repositorios pesados y pipelines de prueba. |
| **Encaje con módulos ASIR** | Muy alto y equilibrado: permite desplegar desde cero red, web corporativa/catálogo, BD relacional, backups y bastionado. | Alto en almacenamiento y control de versiones, pero menos orientado a servicios web públicos multiempresa. |
| **Viabilidad en entorno virtualizado** | Óptima para desplegar servicios ligeros y modulares en contenedores o máquinas virtuales. | Exige mayor consumo de recursos de almacenamiento y cómputo para gestionar builds binarios pesados. |

### 1.2. Elección y justificación

Se selecciona la **Propuesta 1: Infraestructura completa de TI y plataforma web centralizada para la Asociación UNIFAM**.

**Justificación:**
* **Integración total de competencias ASIR:** Al partir de una carencia total de infraestructura propia, permite diseñar y desplegar de forma coherente servicios de red (DNS, DHCP, SSH, FTP), administración de sistemas operativos, bases de datos relacionales, servidores web y políticas de seguridad y alta disponibilidad.
* **Impacto real y escalabilidad:** Centralizar los catálogos de más de 15 fabricantes bajo una única plataforma resuelve un problema real de dispersión de datos y visibilidad digital de un sector histórico en Crevillent.
* **Eficiencia técnica:** La arquitectura basada en servicios web, base de datos y servicios auxiliares de red se adapta perfectamente a un despliegue modular, reproducible y fácil de mantener.

---

## 2. Caracterización del Reto (RA1.1)

### 2.1. Título del reto
**Diseño e implementación de una infraestructura integral de TI y plataforma web centralizada de catálogo para la Asociación de Fabricantes de Alfombras de Crevillent (UNIFAM).**

### 2.2. Contexto de la organización
UNIFAM es la asociación que representa y agrupa a más de 15 empresas fabricantes de alfombras, moquetas y revestimientos textiles ubicadas en Crevillent (Alicante). Su labor principal es la representación institucional, la defensa de los intereses del sector y la promoción comercial conjunta tanto a nivel nacional como internacional.

### 2.3. Problemática identificada
Actualmente, la asociación opera sin infraestructura tecnológica propia, lo que genera los siguientes problemas operativos:
* **Ausencia de servidores y servicios centrales:** No existen servidores propios ni servicios internos configurados (resolución de nombres, direccionamiento, transferencia segura de archivos o acceso remoto administrado).
* **Fragmentación de la información comercial:** Cada empresa asociada gestiona su catálogo por separado mediante archivos PDF, hojas de cálculo o webs individuales sin un estándar común.
* **Pérdida de visibilidad digital:** No existe un portal web unificado donde clientes, distribuidores o interioristas puedan consultar y filtrar toda la oferta del sector en un único lugar.
* **Falta de seguridad y copias de respaldo:** Al no existir infraestructura centralizada, tampoco hay políticas homogéneas de control de acceso, cifrado ni respaldos automatizados.

### 2.4. Objetivos del proyecto
* **Objetivo general:** Desplegar desde cero una infraestructura de TI segura, escalable y documentada que soporte los servicios internos de UNIFAM y aloje una plataforma web centralizada para sus empresas asociadas.
* **Objetivos específicos:**
  1. Implementar los servicios de red esenciales (DNS, DHCP, SSH y SFTP/FTP seguro) para la operación y administración del entorno.
  2. Desplegar un sistema gestor de bases de datos (SGBD) centralizado para almacenar empresas, categorías, productos y usuarios.
  3. Poner en marcha una plataforma web con buscador avanzado, filtros por características técnicas y paneles de gestión por fabricante.
  4. Aplicar medidas de seguridad perimetral, cifrado de comunicaciones (HTTPS/SSH) y esquemas de alta disponibilidad/tolerancia a fallos.
  5. Automatizar las tareas de administración, monitorización y copias de seguridad periódicas mediante scripts.

### 2.5. Identificación y mapa de interesados (Stakeholders)

| Grupo de interés | Clasificación | Rol en el proyecto | Necesidades y expectativas | Nivel de influencia |
| :--- | :--- | :--- | :--- | :--- |
| **Junta Directiva de UNIFAM** | Primario (Interno) | Patrocinador y toma de decisiones | Modernizar la imagen de la asociación, controlar el portal y reducir costes operativos. | Alto |
| **Empresas asociadas (+15 fabricantes)** | Primario (Interno) | Usuarios gestores de contenido | Disponer de un panel sencillo y seguro para subir y actualizar sus propios catálogos sin depender de terceros. | Alto |
| **Equipo técnico / Administrador ASIR** | Primario (Interno) | Diseño, despliegue y mantenimiento | Contar con requisitos claros y una arquitectura modular fácil de administrar y respaldar. | Alto |
| **Clientes, distribuidores e interioristas** | Secundario (Externo) | Usuarios finales del portal web | Encontrar, comparar y filtrar productos de distintos fabricantes de forma rápida desde cualquier dispositivo. | Medio |
| **Instituciones públicas y ferias sectoriales** | Secundario (Externo) | Colaboradores y promotores | Contar con un escaparate digital oficial de referencia del sector alfombrista de Crevillent. | Bajo |

---

## 3. Análisis del Contexto (RA1.2)

### 3.1. Contexto empresarial
UNIFAM funciona como una entidad asociativa sin ánimo de lucro financiada mediante cuotas de sus empresas asociadas y apoyo institucional. Agrupa principalmente a pequeñas y medianas empresas (pymes) industriales de carácter familiar con décadas de experiencia en fabricación textil, combinando procesos artesanales con maquinaria industrial moderna.

### 3.2. Contexto tecnológico
El punto de partida es una digitalización asimétrica: mientras algunas empresas asociadas disponen de sitios web propios, la asociación como entidad carece de CPD, servidores propios, base de datos centralizada y servicios de red gestionados. Esto obliga a partir de una arquitectura limpia (*greenfield*), lo que evita problemas de migración de sistemas heredados pero exige construir toda la base desde cero.

### 3.3. Contexto del mercado
El sector de la alfombra y la moqueta afronta una fuerte competencia internacional (especialmente de fabricantes asiáticos y del norte de Europa con gran presencia digital). Las tendencias actuales del mercado exigen catálogos digitales accesibles 24/7, fichas técnicas detalladas (materiales, medidas, certificaciones ignífugas/acústicas) y canales B2B ágiles para arquitectos, decoradores y grandes superficies.

### 3.4. Contexto social y geográfico
Crevillent es históricamente conocida como la *"Ciudad de la Alfombra"*, siendo este sector uno de los pilares económicos, culturales y de empleo de la comarca del Baix Vinalopó (Alicante). Digitalizar y unificar la oferta de UNIFAM refuerza la marca territorial, impulsa la competitividad del tejido industrial local y favorece el relevo generacional mediante herramientas tecnológicas actuales.

### 3.5. Análisis DAFO

| **FORTALEZAS (Internas)** | **DEBILIDADES (Internas)** |
| :--- | :--- |
| • Gran prestigio y tradición histórica del sector en Crevillent.<br>• Respaldo de más de 15 fabricantes consolidados.<br>• Calidad y especialización técnica del producto local.<br>• Apoyo institucional y asociativo ya estructurado. | • Carencia total de infraestructura de TI propia en la asociación.<br>• Información comercial dispersa en múltiples formatos incompatibles.<br>• Presupuesto tecnológico limitado.<br>• Bajo nivel de homogeneización digital entre asociados. |
| **OPORTUNIDADES (Externas)** | **AMENAZAS (Externas)** |
| • Creciente demanda B2B online en arquitectura e interiorismo.<br>• Posicionamiento conjunto bajo una marca sectorial fuerte.<br>• Uso de software libre y contenedores para reducir costes de licencias.<br>• Acceso a ayudas públicas para digitalización de pymes y asociaciones. | • Fuerte competencia internacional con plataformas digitales muy avanzadas.<br>• Posibles ciberataques o brechas de datos si no se asegura la plataforma.<br>• Resistencia al cambio digital por parte de empresas más tradicionales.<br>• Dependencia de mantenimiento técnico continuo tras el despliegue. |

---

## 4. Definición del Alcance (RA1.3)

### 4.1. Alcance funcional
* **Incluido en el proyecto:**
  * Despliegue de infraestructura base de red y servidores.
  * Portal web público con catálogo unificado de productos de todas las empresas asociadas.
  * Sistema de búsqueda y filtrado por empresa, tipo de producto, material, estilo y dimensiones.
  * Panel de administración privado para cada empresa asociada (gestión exclusiva de sus propios productos).
  * Panel de administración global para la gestión de empresas, usuarios y moderación por parte de UNIFAM.
  * Sistema automatizado de copias de seguridad y monitorización básica.
* **Excluido del proyecto:**
  * Pasarela de pago online o carrito de compra directa (el portal actúa como catálogo y contacto comercial B2B/B2C, no como tienda e-commerce transaccional).
  * Integración directa con los sistemas ERP o de facturación internos de cada fábrica.
  * Desarrollo de aplicaciones móviles nativas (se cubre mediante diseño web responsive).

### 4.2. Alcance técnico y elección de plataforma de virtualización
* **Stack tecnológico:**
  * **Sistemas Operativos:** GNU/Linux (Ubuntu Server / Debian) para servidores de infraestructura y aplicaciones.
  * **Servicios de Red:** BIND9 (DNS), ISC-DHCP-Server (DHCP), OpenSSH (administración remota) y vsftpd/SFTP (transferencia segura de archivos).
  * **Servidor Web y Aplicación:** Apache HTTP Server / Nginx con PHP y CMS/aplicación web a medida o WordPress adaptado.
  * **Base de Datos:** MariaDB / MySQL.
  * **Seguridad y Alta Disponibilidad:** Cortafuegos (UFW/iptables), certificados SSL/TLS (HTTPS), proxy inverso / balanceo de carga y scripts Bash con `cron` para backups.

* **Elección y justificación de la plataforma de virtualización: Docker**
  * Entre las tres opciones propuestas (**GNS3**, **AWS** y **Docker**), se selecciona **Docker** (junto con Docker Compose) como plataforma principal de despliegue.
  * **Justificación:**
    1. *Aislamiento y modularidad:* Permite separar cada servicio (servidor web, base de datos, proxy inverso, DNS) en contenedores independientes conectados mediante redes virtuales definidas por software, evitando conflictos de dependencias.
    2. *Eficiencia de recursos:* Al compartir el kernel del sistema anfitrión, consume una fracción de RAM y CPU en comparación con máquinas virtuales completas en GNS3, permitiendo levantar toda la arquitectura simultáneamente en equipos estándar.
    3. *Portabilidad y coste cero:* Frente a AWS (que depende de créditos limitados o costes recurrentes), Docker permite replicar el entorno idéntico en cualquier equipo local o servidor mediante ficheros `Dockerfile` y `docker-compose.yml` sin coste económico.

### 4.3. Alcance temporal
El proyecto se estructura en 5 fases alineadas con el calendario del curso académico:
1. **Fase 1 (Análisis y planteamiento):** Definición del reto, contexto, alcance y requisitos (entregable actual).
2. **Fase 2 (Diseño de arquitectura):** Diseño lógico de red, esquema entidad-relación de la BD y plan de seguridad.
3. **Fase 3 (Despliegue e implementación):** Creación de redes y contenedores Docker, configuración de servicios de red, BD y plataforma web.
4. **Fase 4 (Securización, pruebas y validación):** Bastionado, pruebas de carga, simulación de fallos y verificación de backups.
5. **Fase 5 (Documentación final y defensa):** Consolidación de la memoria técnica en web (MkDocs) y presentación final.

### 4.4. Alcance de recursos
* **Recursos humanos:** Proyecto desarrollado de forma individual por el alumno en el rol de administrador de sistemas y arquitecto de soluciones, contando con la supervisión y tutorización del docente del módulo.
* **Recursos materiales y presupuesto:** Equipamiento informático del aula/alumno y software 100 % open source (presupuesto de licencias e infraestructura igual a **0 €**).

---

## 5. Especificación de Requisitos y Matriz de Trazabilidad (RA1.4)

### 5.1. Requisitos Funcionales (RF)
* **RF-001 (Gestión de catálogo y productos):** El sistema permitirá dar de alta, editar, consultar y eliminar productos con su ficha técnica, imágenes y empresa fabricante asociada.
* **RF-002 (Búsqueda y filtrado avanzado):** Los visitantes podrán buscar productos por palabras clave y filtrar resultados por fabricante, categoría, material y medidas.
* **RF-003 (Panel de administración por empresa):** Cada empresa asociada dispondrá de credenciales propias para gestionar únicamente los productos de su catálogo sin acceso al de otras empresas.
* **RF-004 (Administración global de UNIFAM):** Existirá un rol de superadministrador capaz de gestionar altas/bajas de empresas asociadas, usuarios y supervisión general del portal.
* **RF-005 (Resolución de nombres y servicios internos):** La infraestructura resolverá nombres de dominio internos y externos mediante DNS y asignará direccionamiento de red de forma controlada.
* **RF-006 (Transferencia segura de recursos):** Las empresas o administradores dispondrán de un canal seguro (SFTP) para la carga masiva de imágenes y catálogos.

### 5.2. Requisitos No Funcionales (RNF)
* **RNF-001 (Rendimiento y tiempo de respuesta):** El tiempo de carga de las páginas del catálogo será inferior a 2 segundos en condiciones normales de operación.
* **RNF-002 (Diseño adaptable / Responsive):** La interfaz web se adaptará correctamente a ordenadores de escritorio, tabletas y teléfonos móviles.
* **RNF-003 (Copias de seguridad automatizadas):** El sistema ejecutará backups automáticos diarios de la base de datos y de los archivos multimedia con retención mínima de 7 días.
* **RNF-004 (Seguridad en las comunicaciones y accesos):** Todo el tráfico web viajará cifrado mediante HTTPS (TLS), el acceso administrativo remoto usará SSH con autenticación segura y el firewall bloqueará puertos no necesarios.
* **RNF-005 (Alta disponibilidad y recuperación):** Los servicios críticos (web y base de datos) contarán con políticas de reinicio automático, redundancia/balanceo básico y un tiempo de recuperación ante fallos (RTO) inferior a 15 minutos.
* **RNF-006 (Portabilidad y reproducibilidad):** Toda la infraestructura podrá desplegarse de forma automatizada mediante ficheros declarativos (Docker Compose) y scripts de aprovisionamiento.

### 5.3. Requisitos de Negocio (RN)
* **RN-001 (Visibilidad online del sector):** Unificar la oferta de las más de 15 empresas de UNIFAM en un único escaparate digital profesional.
* **RN-002 (Cumplimiento normativo RGPD/LOPDGDD):** Garantizar la protección de datos personales de usuarios y representantes de empresas conforme a la legislación vigente.
* **RN-003 (Sostenibilidad económica):** Basar toda la solución en tecnologías de código abierto sin costes recurrentes de licencias de software.

### 5.4. Cobertura por módulos de ASIR
* **ASGBD:** Diseño lógico/físico de la base de datos relacional, gestión de usuarios/privilegios en MariaDB/MySQL, optimización de consultas e índices y copias de seguridad lógicas.
* **ASO:** Administración de servidores Linux, gestión de permisos y usuarios del sistema, automatización mediante scripts Bash y tareas programadas (`cron`), y gestión de contenedores.
* **IAW:** Despliegue y configuración del servidor web, implantación de la aplicación/CMS de catálogo, gestión de sesiones y optimización de carga.
* **Servicios de Red e Internet:** Configuración de servidores DNS, DHCP, proxy inverso HTTP/HTTPS y transferencia de archivos (SFTP/FTP).
* **Seguridad y Alta Disponibilidad:** Bastionado de servidores, reglas de cortafuegos, certificados digitales SSL/TLS, políticas de backup/restauración y esquemas de redundancia/alta disponibilidad.

### 5.5. Matriz de Trazabilidad de Requisitos

| ID | Descripción del Requisito | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad y AD | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **RF-001** | Gestión de catálogo y productos | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Búsqueda y filtrado avanzado | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-003** | Panel de administración por empresa | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-004** | Administración global de UNIFAM | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-005** | Resolución de nombres y servicios internos | Funcional | - | ✓ | - | ✓ | - | Planificado |
| **RF-006** | Transferencia segura de recursos (SFTP) | Funcional | - | ✓ | - | ✓ | ✓ | Planificado |
| **RNF-001** | Tiempo de carga inferior a 2 segundos | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | Diseño adaptable (Responsive) | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-003** | Copias de seguridad diarias automatizadas | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-004** | Cifrado HTTPS/SSH y filtrado perimetral | No funcional | - | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RNF-005** | Alta disponibilidad y recuperación rápida | No funcional | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RNF-006** | Despliegue reproducible con Docker | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RN-001** | Mejorar visibilidad online del sector | Negocio | - | - | ✓ | ✓ | - | Planificado |
| **RN-002** | Cumplimiento normativo RGPD/LOPDGDD | Negocio | ✓ | - | ✓ | - | ✓ | Planificado |
| **RN-003** | Solución 100 % open source (coste 0 €) | Negocio | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
