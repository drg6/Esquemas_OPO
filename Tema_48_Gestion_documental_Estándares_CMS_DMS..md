# Tema 48.- Gestión documental, estándares. Gestión de contenidos. Tecnologías CMS y DMS de alta implantación.

## 1. Introducción
- Las AAPP generan un gran volumen de **información no estructurada** (documentos, expedientes, contenido web).
- Las Leyes 39/2015 y 40/2015 exigen gestionarla apoyándose en dos pilares:
  - **DMS (Back-Office):** Gestiona el ciclo de vida del documento y expediente con validez legal (ENI).
  - **CMS (Front-Office):** Publica información en la web y Sede Electrónica para el ciudadano.

## 2. Gestión documental
* **2.1. Concepto y Ciclo de Vida**
  - **SGD/DMS:** Sistema para gestionar el ciclo de vida del documento garantizando autenticidad e integridad.
  - **Fases:** 1. Captura/Digitalización → 2. Tramitación (workflows) → 3. Almacenamiento → 4. Archivo (preservación) → 5. Expurgo (eliminación reglada).
* **2.2. Funcionalidades (Mnemotecnia CABORT):** 
  * **C**aptura (Digitalización/OCR).
  * **A**lmacenamiento (repositorio centralizado y control de versiones).
  * **B**úsqueda (Full-text search/texto completo y metadatos).
  * **O**rganización (Expedientes y clasificación).
  * **R**etención (archivo y expurgo).
  * **T**ramitación (Workflows de aprobación y firma).
* **2.3. Documento, Expediente y Archivo en las AAPP (ENI)**
  - **Documento Electrónico:** `Contenido + Firma Electrónica + Metadatos (eMGDE)` + **CSV** (Código Seguro de Verificación para validar copias en papel).
  - **Expediente Electrónico:** Agrupación de documentos cerrada con un **Índice Electrónico firmado** (garantiza que no se añade ni quita nada).

## 3. Estándares
- **3.1. Normativos (AAPP - NTI del ENI):** Documento Electrónico, Expediente Electrónico, Digitalización Certificada y Política de Gestión de Documentos (PGDE).
- **3.2. Organizativos:** **ISO 15489** (Gestión documental) e **ISO 30300** (calidad y control de la gestión documental).
- **3.3. Funcionales:** **MoReq** (Requisitos europeos software DMS) y **OAIS** (Archivo a largo plazo mediante paquetes: *SIP* ingesta (subir), *AIP* preservación (almacenamiento), *DIP* difusión).
- **3.4. Técnicos (IT):** **CMIS** (API universal multiproveedor).

## 4. Gestión de contenidos
* **4.1. Concepto**
  - **CMS:** Permite **crear y publicar contenido web sin programar**, separando **contenido y presentación**.
* **4.2. Arquitectura Clásica y Funcionalidades AAPP**
  - **Frontend:** Parte pública que ve el ciudadano.
  - **Backend:** Panel de administración con editores visuales **WYSIWYG**.
  - **Clave en AAPP:** Roles y flujos de aprobación (autor/editor/publicador), soporte **multiidioma** y accesibilidad obligatoria (**WCAG 2.1 AA**).
* **4.3. Headless CMS**
  - Separa totalmente **backend y frontend**, exponiendo el contenido vía **APIs REST/GraphQL**.
  - *Uso AAPP (omnicanalidad):* Editar una vez y publicar a la vez en Web Municipal, App Ciudadana y Kioscos.

## 5. Tecnologías CMS y DMS de alta implantación 
* **5.1. Tecnologías DMS**
  - **Open Source:** **Alfresco** (estándar de facto en Ayuntamientos, Java/CMIS) y **Nuxeo**.
  - **Propietario:** **Microsoft SharePoint** (ecosistema M365) y **OpenText / Documentum**.
  - **Ecosistema AGE (Red SARA):** **INSIDE** (tramitación viva, mientras estan abiertos) y **ARCHIVE** (archivo definitivo basado en OAIS).
* **5.2. Tecnologías CMS**
  - **Tradicionales:** **WordPress** (PHP, muy usable pero requiere control de plugins por seguridad), **Drupal** (PHP, robusto y seguro, estándar en AAPP/PAe), **Joomla!** (intermedio) y **Liferay** (Java, portales corporativos e intranets).
  - **Headless:** **Strapi** (Open Source), **Contentful**.

## 6. Conclusión
  - **DMS (ej. Alfresco):** Custodia el ciclo de vida del expediente bajo estándares (**ENI, ISO 15489, OAIS/ARCHIVE**).
  - **CMS (ej. Drupal):** Publica la Sede y portales de forma ágil y accesible (**WCAG 2.1**).
  - **El nexo (CSV):** Conecta ambos mundos, permitiendo verificar en la web (CMS) la autenticidad del documento custodiado en el gestor documental (DMS).

-----------

# Tema 48.- Gestión documental, estándares. Gestión de contenidos. Tecnologías CMS y DMS de alta implantación.

## 1. Introducción

- La información es un activo estratégico de las organizaciones.
- En las AAPP gestión información = obligación legal (Leyes 39/2015 y 40/2015):
  - **Gestión documental:** documentos, expedientes y conservación.
  - **Gestión de contenidos:** publicación y transparencia en la sed.
- Tecnologías principales:
  - **DMS (Document Management Systems):** gestión de documentos.
  - **CMS (Content Management Systems):** gestión y publicación de contenidos.

## 2. Gestión Documental: Conceptos Fundamentales

- Conjunto de normas, técnicas y prácticas para:
  - Crear y capturar documentos.
  - Organizarlos y recuperarlos.
  - Controlar su conservación.
  - Eliminar los que no sean necesarios.
  - Preservar los documentos de valor permanente.

### 2.1. El Ciclo de Vida del Documento

1. **Creación/Captura:** creación electrónica o digitalización.
2. **Gestión/Tramitación:** clasificación, metadatos, workflow, versionado y expediente electrónico.
3. **Almacenamiento/Recuperación:** repositorio estructurado (inalterabilidad) y búsqueda.
4. **Preservación/Archivo:** conservación a largo plazo y garantía de legibilidad.
5. **Expurgo/Destrucción:** eliminación segura sin valor juridico / administrativo.

### 2.2. El Documento y el Expediente Electrónico en la AAPP

- **Documento electrónico (ENI):**
  - Contenido.
  - Firma electrónica.
  - Metadatos obligatorios.
- **Expediente electrónico (XML):**
  - Conjunto de documentos electrónicos.
  - **Índice electrónico firmado** que garantiza su integridad.
  - Firma del órgano correspondiente.
  
* **2.3. El reto operativo (El Expediente Híbrido):** 

La realidad municipal obliga a integrar papel antiguo con documentos nativos digitales mediante procesos de **digitalización certificada**.

## 3. Estándares en la Gestión Documental

### 3.1. Principales estándares

- **ISO 15489:** gestión integral de documentos. Implementación DMS
- **ISO 30300:** sistema de gestión documental basado en mejora continua.
- **MoReq (Modelo Europeo de Requerimientos para DMS):** requisitos funcionales y no funcionales para DMS (clasificacion, control, conservación, eliminación...)
- **OAIS (Open Archival Information System- ISO 14721):** modelo de referencia para preservación y archivo digital a largo plazo.

### 3.2. OAIS

- Define un modelo para la preservación de información digital. Ciclo completo.
- Paquetes principales:
  - **SIP (Submission Information Package):** paquete enviado para su ingesta.
  - **AIP (Archival Information Package):** paquete destinado al archivo y conservación.
  - **DIP (Dissemination Information Package):** paquete generado para su difusión al usuario tras solicitud.

### 3.3. ENI

- El **Esquema Nacional de Interoperabilidad (ENI)** establece las reglas de interoperabilidad en las AAPP.
- Principales NTI:
  - **Documento y Expediente Electrónico:** estructuras, metadatos e índice.
  - **Política de Gestión de Documentos Electrónicos.**
  - **Digitalización y Copiado Auténtico.**
  - **Catálogo de Estándares:** formatos admitidos como PDF/A, ODF o XML.

### 3.4. Otros estándares

- **CMIS (Content Management Interoperability Services):** interoperabilidad entre diferentes gestores y repositorios documentales.
- **JCR (Content Repository API for Java):** acceso uniforme desde aplicaciones Java a repositorios de contenidos.
- **WebDAV:** gestión remota de documentos mediante HTTP.
- **CIFS/SMB:** acceso compartido a ficheros en red. 

## 4. Gestión de Contenidos (ECM - Enterprise Content Management y WCM - Web Content Management)

- **CMS (Content Management System):** software para:
  - Crear.
  - Editar.
  - Gestionar.
  - Publicar contenidos digitales.
- Permite:
  - Gestión de usuarios y roles.
  - Flujos de revisión y publicación.
  - Separación entre contenido y diseño.
  - Gestión de versiones.
  - Multidioma.
  - Estadísticas y analítica.
  - SSO e integración con otros sistemas.

### 4.1 Evolución de Arquitecturas CMS

- **Tradicional/Monolítica:**
  - Backend, base de datos, plugins y frontend integrados.
- **Headless:**
  - Separa frontend y backend.
  - El contenido se distribuye mediante **APIs** a múltiples canales.
  - Facilita la estrategia omnicanal (web, movil, ...).
- **Híbrida:**
  - Combina presentación tradicional con exposición de contenidos mediante APIs.

## 5. Tecnologías DMS de Alta Implantación

- Gestión y archivo de documentos.
- **Control de versiones.**
- **Auditoría de accesos.**
- **Búsqueda de texto completo.**
- Integración con herramientas ofimáticas.
- Gestión de metadatos.
- Retención y conservación.
- **CMIS (Content Management Interoperability Services)** como estándar de interoperabilidad.

### 5.1. Soluciones Privativas (Propietarias)

- **Microsoft SharePoint:**
  - Integración con Microsoft 365, Teams y OneDrive.
  - Gestión documental, intranets y workflows.
- **OpenText Documentum:**
  - Grandes organizaciones.
  - Alta escalabilidad y cumplimiento legal.
- **IBM FileNet P8:**
  - Gestión documental + BPM/workflows.
  
### 5.2. Soluciones Open Source

- **Alfresco:**
  - DMS open source de amplia implantación.
  - Java.
  - Soporte **CMIS**.
  - Metadatos y workflows.
- **Nuxeo:**
  - ECM/DMS Java.
  - Orientado a grandes volúmenes y entornos cloud.

### 5.3. Soluciones en el Ámbito de la Administración Pública

- **Espacios de Colaboración:** basado en Liferay; gestión documental y colaboración.
- **Inside:** gestión de documentos y expedientes electrónicos compatible con **CMIS**.
- **G-Inside:** servicio SaaS para generar documentos y expedientes conforme al **ENI**.
- **@Doc:** gestión de documentos y expedientes electrónicos.
- **ARCHIVE:** archivo definitivo y preservación a largo plazo.

## 6. Tecnologías CMS de Alta Implantación

### 6.1. Características y Arquitectura

- Habitualmente basada en arquitecturas **LAMP/LEMP - Linux, Apache o Engine-x (Nginx), MySQL, PHP**.
- **Backend:**
  - Administración.
  - Creación y edición de contenidos.
  - Gestión de plantillas y jerarquías.
- **Frontend:**
  - Parte pública.
  - Generación dinámica del contenido.

### 6.2. Soluciones Tradicionales Dominantes

- **WordPress:**
  - PHP.
  - Gran facilidad de uso y ecosistema de plugins.
  - Muy extendido en portales web, más vulnerable su exceso de *plugins* de terceros sin auditar es un vector de entrada común para ransomware.
- **Drupal:**
  - PHP.
  - Robusto y modular.
  - Adecuado para grandes portales institucionales, seguridad avanzada *Security by Design*.
- **Joomla:**
  - PHP.
  - Alternativa intermedia entre WordPress y Drupal.

### 6.3. Otros gestores

- **Portales:** Liferay, SharePoint.
- **Educación:** Moodle, Claroline.
- **Comercio electrónico:** Magento, PrestaShop, osCommerce.
- **Wikis:** MediaWiki, DokuWiki.
- **Foros:** phpBB.
- **Administración Pública:** ACCEDA.

## 7. Conclusión

Crecimiento exponencial información en AAPP, necesidad:
- **DMS →** gestión documental, expedientes, conservación y archivo cumpliendo las normas ENI y OAIS. Alfresco y Archive
- **CMS →** creación y publicación de contenidos web. Drupal, WordPress o Liferay

El nexo físico entre ambos mundos es el **Código Seguro de Verificación (CSV)**: permite al ciudadano introducir en el portal web (CMS) un código impreso en papel para recuperar instantáneamente la copia electrónica auténtica custodiada en el repositorio documental (DMS).

Imprescindibles modernización y transparencia en la Administración Electrónica.