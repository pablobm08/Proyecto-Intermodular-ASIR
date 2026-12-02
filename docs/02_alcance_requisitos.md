# 2. Análisis del Contexto, Alcance y Requisitos (RA1)

## 2.1. Comparativa y elección de propuesta

| Criterio | Propuesta 1: Asociación UNIFAM | Propuesta 2: Estudio CreviPlay |
| :--- | :--- | :--- |
| **Naturaleza de la entidad** | Asociación empresarial del sector textil/alfombrista (+15 empresas). | Estudio independiente de desarrollo de videojuegos. |
| **Situación tecnológica inicial** | Nula: carece de servidores propios, red centralizada y catálogo unificado. | Parcial: requiere entornos de compilación, repositorios pesados y pipelines de prueba. |
| **Encaje con módulos ASIR** | Muy alto y equilibrado: red, web multiempresa, BD relacional, backups y bastionado. | Alto en almacenamiento y control de versiones, menos orientado a servicios web públicos. |
| **Viabilidad técnica** | Óptima para desplegar servicios ligeros y modulares en contenedores. | Exige mayor consumo de almacenamiento y cómputo para builds binarios pesados. |

**Elección:** Se selecciona la **Propuesta 1 (UNIFAM)** porque permite integrar de forma equilibrada todas las competencias de ASIR partiendo desde cero y resuelve una necesidad real de digitalización del tejido industrial de Crevillent.

---

## 2.2. Análisis del Contexto (RA1.2)
* **Contexto empresarial:** Entidad asociativa sin ánimo de lucro financiada mediante cuotas de asociados y apoyo institucional, que agrupa a pymes industriales familiares del sector textil.
* **Contexto tecnológico:** Punto de partida *greenfield* (sin infraestructura central previa), lo que evita migraciones complejas pero exige construir toda la arquitectura base desde cero.
* **Contexto del mercado:** Fuerte competencia internacional que exige catálogos digitales accesibles 24/7, fichas técnicas detalladas y canales B2B ágiles para arquitectos e interioristas.
* **Contexto social y geográfico:** Crevillent (*"Ciudad de la Alfombra"*, Alicante) tiene en este sector uno de sus principales motores económicos y de empleo local.

### Análisis DAFO

| **FORTALEZAS (Internas)** | **DEBILIDADES (Internas)** |
| :--- | :--- |
| • Prestigio y tradición histórica del sector en Crevillent.<br>• Respaldo de más de 15 fabricantes consolidados.<br>• Alta especialización técnica del producto local.<br>• Estructura asociativa institucional ya consolidada. | • Carencia total de infraestructura de TI propia.<br>• Información comercial dispersa en formatos incompatibles.<br>• Presupuesto tecnológico limitado.<br>• Nivel desigual de digitalización entre asociados. |
| **OPORTUNIDADES (Externas)** | **AMENAZAS (Externas)** |
| • Creciente demanda B2B online en arquitectura e interiorismo.<br>• Posicionamiento conjunto bajo una marca sectorial fuerte.<br>• Uso de software libre y contenedores a coste cero.<br>• Acceso a programas de digitalización empresarial. | • Competencia internacional con plataformas muy avanzadas.<br>• Riesgos de ciberataques si no se asegura la plataforma.<br>• Resistencia al cambio digital en empresas tradicionales.<br>• Necesidad de mantenimiento técnico continuo. |

---

## 2.3. Definición del Alcance (RA1.3)
* **Alcance funcional:**
  * *Incluido:* Infraestructura base de red y servidores, portal web público con catálogo unificado, buscador con filtros, paneles de administración por empresa, panel global para UNIFAM y backups automatizados.
  * *Excluido:* Pasarela de pago online (e-commerce transaccional), integración directa con ERPs internos de cada fábrica y apps móviles nativas.
* **Alcance técnico y plataforma elegida (Docker):**
  * *Stack:* Ubuntu/Debian, BIND9 (DNS), ISC-DHCP-Server, OpenSSH, SFTP, Apache/Nginx + PHP/WordPress, MariaDB/MySQL, UFW, SSL/TLS y scripts Bash con `cron`.
  * *Justificación de Docker:* Frente a GNS3 y AWS, Docker (con Docker Compose) ofrece aislamiento por servicios, consumo mínimo de RAM/CPU al compartir kernel y portabilidad total a **coste 0 €**.
* **Alcance temporal y recursos:** Desarrollo en 5 fases durante el curso académico de forma individual por el alumno, utilizando equipamiento del aula/alumno y software 100 % open source (presupuesto **0 €**).

---

## 2.4. Requisitos y Matriz de Trazabilidad (RA1.4)

### Listado de Requisitos
* **Funcionales (RF):** `RF-001` Gestión de catálogo y productos; `RF-002` Búsqueda y filtrado avanzado; `RF-003` Panel de administración por empresa; `RF-004` Administración global de UNIFAM; `RF-005` Resolución DNS y servicios de red internos; `RF-006` Transferencia segura de recursos (SFTP).
* **No Funcionales (RNF):** `RNF-001` Tiempo de carga < 2 s; `RNF-002` Diseño responsive; `RNF-003` Copias de seguridad diarias automatizadas; `RNF-004` Cifrado HTTPS/SSH y firewall perimetral; `RNF-005` Alta disponibilidad y recuperación (RTO < 15 min); `RNF-006` Despliegue reproducible con Docker.
* **De Negocio (RN):** `RN-001` Mejorar visibilidad online del sector; `RN-002` Cumplimiento RGPD/LOPDGDD; `RN-003` Solución 100 % open source (coste 0 €).

### Matriz de Trazabilidad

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
