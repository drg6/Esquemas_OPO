# Tema 49.- El tratamiento de imágenes y el proceso electrónico de documentos. Gestión documental. Gestión de contenidos.

## 1. Introducción
- Las Leyes 39/2015 y 40/2015 obligan a que los procedimientos sean íntegramente electrónicos.
- **La cadena completa:** Entra papel → se **digitaliza** (Imagen y PDF/A) → pasa a **Documento/Expediente** (ENI) → se custodia internamente (**DMS**) → y la información se publica al ciudadano (**CMS**).

## 2. El tratamiento de imágenes (Del papel al píxel)
* **2.1. Captura:** Resolución mínima exigida por el ENI para copias auténticas: **200 DPI** (puntos por pulgada) en B/N o escala de grises (8 bits).
* **2.2. Formatos:**
  * *Transitorios:* TIFF (estándar, alta calidad, compresión sin pérdidas), JPEG (con pérdida, fotos), PNG (diseño web).
  * *Final (Archivo):* **PDF/A**, estándar ISO que incrusta fuentes y prohíbe multimedia para garantizar legibilidad a largo plazo.
* **2.3. Pre-procesamiento:** 3 pasos para limpiar la imagen: **binariza** (blanco y negro), **endereza** la hoja (*deskewing*) y **limpia** motas de polvo (*despeckling*).
* **2.4. Extracción de datos:** Para poder buscar texto o copiar datos
  * **OCR:** Reconoce texto de imprenta. Obligatorio para cumplir el **RD 1112/2018 de Accesibilidad** (lectores de pantalla).
  * **ICR:** Reconoce caligrafía manual mediante IA.
  * **OMR:** Reconoce marcas en casillas (exámenes o formularios).

 ## 3. El proceso electrónico de documentos
- **3.1. Documento y Expediente (ENI):**
  - **Documento Electrónico:** `Contenido + Firma Electrónica + Metadatos (eMGDE)` + **CSV** (Código Seguro de Verificación para validar copias en papel).
  - **Expediente Electrónico:** Agrupación de documentos cerrada con un **Índice Electrónico firmado** (garantiza que no se añade ni quita nada).
- **3.2. Digitalización Certificada y OAMR (Oficina de Asistencia en Materia de Registro):**
  - Se realiza en las Oficinas de Registro (**SIR**). Garantiza que la copia digital es exacta al original en papel mediante un **Sello Electrónico de Órgano**, permitiendo destruir (por norma general) el papel físico.
  - *Alternativa "Papel Cero" nativo:* Uso de **tabletas de firma biométrica** en ventanilla para firmar sin imprimir.

## 4. Gestión documental 
- **4.1. Concepto y Ciclo de Vida:**
  - **SGD/DMS:** Sistema para gestionar el ciclo de vida del documento garantizando autenticidad e integridad (norma base **ISO 15489**).
  - **Fases:** 1. Captura/Digitalización → 2. Tramitación (*workflows*) → 3. Almacenamiento → 4. Archivo (preservación) → 5. Expurgo (eliminación reglada).
- **4.2. Funcionalidades (CABORT):** **C**aptura (OCR), **A**lmacenamiento (repositorio y versiones), **B**úsqueda (*full-text* y metadatos), **O**rganización (expedientes), **R**etención (archivo y expurgo) y **T**ramitación (*workflows* de aprobación y firma).
- **4.3. Metadatos y Tecnologías DMS:**
  - Uso del esquema **eMGDE** y del código **DIR3** (identifica unívocamente al órgano en toda la AAPP).
  - **Soluciones:** **Alfresco** (Open Source, protocolo **CMIS**) y **SharePoint**; en la AGE, **INSIDE** (tramitación) y **ARCHIVE** (archivo definitivo basado en **OAIS**).

## 5. Gestión de contenidos 
- **5.1. Concepto:** **CMS** permite **crear y publicar contenido web sin programar**, separando **contenido y presentación**.
- **5.2. Arquitectura y Funcionalidades AAPP:**
  - **Clásica:** *Frontend* (web pública) + *Backend* (panel **WYSIWYG**), con roles de aprobación, soporte **multiidioma** y accesibilidad (**WCAG 2.1 AA**).
  - **Headless CMS:** Separa totalmente *backend* y *frontend* vía **APIs REST/GraphQL** para **omnicanalidad** (Web, App y Kioscos).
- **5.3. Tecnologías CMS:** **WordPress** (ágil, requiere control de *plugins*), **Drupal** (robusto y seguro, estándar PAe) y **Liferay** (portales corporativos).

## 6. Conclusión
El tránsito de la burocracia física a la e-Administración requiere una cadena tecnológica ininterrumpida.
- **Imágenes y proceso electrónico:** La digitalización certificada, el **OCR** y el **PDF/A** garantizan accesibilidad y validez jurídica al eliminar el papel.
- **DMS (ej. Alfresco):** Custodia el expediente bajo estándares (**ENI, ISO 15489, OAIS/ARCHIVE**).
- **CMS (ej. Drupal):** Publica la Sede y portales de forma ágil, accesible (**WCAG 2.1**) y omnicanal.

--------------------

# Tema 49.- El tratamiento de imágenes y el proceso electrónico de documentos. Gestión documental. Gestión de contenidos.

## 1. Introducción

- La Administración Pública avanza hacia el **"papel cero"**.
- Las Leyes **39/2015 y 40/2015** impulsan la tramitación electrónica.
- El proceso documental se basa en:
  - **Digitalización y tratamiento de imágenes**.
  - **Documento y expediente electrónico**.
  - **Gestión documental (DMS)**.
  - **Gestión de contenidos (CMS/WCM)**.
- Todo ello bajo el **ENI** y sus Normas Técnicas de Interoperabilidad (NTI).

## 2. El tratamiento de imágenes

### 2.1. Digitalización y captura

- Escaneado, conversión del documento físico en imagen digital.
- Parámetros principales de la captura:
  - **Resolución:** DPI/PPI → nivel de detalle.
  - **Profundidad de color:**
    - B/N → 1 bit.
    - Escala de grises → 8 bits.
    - Color Completo → 24 bits.
- Para copias verificadas: ENI exige de **200 DPI** en B/N o grises.

### 2.2. Formatos de almacenamiento

RAW o BMP tamaño inmanejable, necesario comprimir.

- **TIFF:** alta calidad y compresión sin pérdidas → digitalización documental.
- **JPEG:** compresión con pérdidas → fotografías.
- **PNG:** compresión sin pérdidas y transparencia → principalmente web.
- **PDF/A:** formato para **conservación documental a largo plazo**. Normalizado ISO.

### 2.3. Herramientas técnicas de mejora (Pre-procesamiento)

Elimina defectos por grapas, manchas o dobleces.

- **Binarización:** convierte píxeles a blanco/negro → mejora OCR.
- **Deskewing:** corrige la inclinación del documento.
- **Despeckling:** elimina manchas y ruido.

### 2.4. Obtención de datos estructurados: OCR, ICR y OMR

- **OCR (Reconocimiento Óptico de Caracteres):** reconoce caracteres impresos y los convierte en texto. Obligatorio para cumplir el **RD 1112/2018 de Accesibilidad** (permite que los lectores de pantalla lean el PDF a personas ciegas).
- **ICR (Reconocimiento Inteligente de Caracteres):** reconoce caracteres manuscritos mediante técnicas avanzadas (Redes neuronales y Machine Learning)
- **OMR (Reconocimiento de Marcas Ópticas):** reconoce marcas o casillas de formularios.

## 3. El proceso electrónico de documentos

Digitalizar los documentos de papel es el primer paso. Después hay que realizar el Procedimiento Administrativo bajo el amparo del **ENI**.

### 3.1. Documento Electrónico y Expediente

- **Documento electrónico:**
  - Unidad básica de información digital.
  - Incluye **metadatos**.
  - Puede incorporar **firma electrónica**.
- **Expediente electrónico:**
  - Conjunto ordenado de documentos de un procedimiento.
  - Incluye un **índice electrónico**.
  - El índice se firma para garantizar su integridad.

### 3.2. Fases del proceso y Digitalización Certificada

- Se realiza en las Oficinas de Registro (SIR)
- Permite convertir documentos físicos en **copias electrónicas auténticas**.
- Se apoya en el **ENI y las NTI de copiado auténtico**.
- Puede incorporar:
  - **Sello electrónico automático**.
  - **Sello de tiempo (Timestamp) - opcional**.
- Permite prescindir del original en papel cuando la normativa lo permite.

## 4. Gestión Documental

- Gestiona el ciclo de vida de los documentos:
  - Clasificación.
  - Almacenamiento.
  - Búsqueda.
  - Control de versiones.
  - Conservación.
  - Eliminación.
- Referencia: **ISO 15489**.

### 4.1. Esquemas y Metadatos de la Información

- **Esquema de Metadatos para la Gestión del Documento Electrónico (eMGDE)** 
- Permite describir y gestionar los documentos de forma normalizada (metadatos obligatorios).
- Facilita la **interoperabilidad** entre Administraciones.
- Destaca el uso del código **DIR3** para identificar unívocamente al órgano productor o destino en toda la Administración.

### 4.2. Sistemas DMS e Infraestructura

- **DMS (Document Management System):** sistemas de gestión documental.
- Ejemplos:
  - **Alfresco / Nexus:** Open Source.
  - **SharePoint / OpenText Documentum:** soluciones propietarias.
- Funciones:
  - **Versionado**.
  - **Auditoría y trazabilidad**.
  - **Control de acceso**.
  - **Workflows/BPM**.
  - Gestión del ciclo de vida documental.
- El documento puede finalizar en el **Archivo Electrónico Único**.
- **ARCHIVE (SGAD):** plataforma de archivo electrónico de la AGE.

## 5. Gestión de Contenidos

  - **DMS →** gestiona documentos y expedientes internos (custodiando expedientes legales).
  - **CMS →** gestiona y publica contenidos en Sedes Electrónicas y portales web ara comunicarse con los ciudadanos.

### 5.1. Paradigma CMS y tecnologías

Un **CMS (Content Management System)** permite a los empleados públicos publicar noticias, normativas o avisos en la web del Ayuntamiento sin necesidad de saber programar. El sistema separa el texto (contenido) del diseño visual de la página.

* **1. Portales Institucionales (Ministerios / Grandes sedes)**
  * **Requisitos:** Alta seguridad e integración compleja (ej. Single Sign-On).
  * **Soluciones robustas:** **Drupal** (en PHP) o **Liferay** (en Java).

* **2. Portales ágiles (Ayuntamientos / Nivel local)**
  * **Requisitos:** Facilidad de uso para personal administrativo (no técnico).
  * **Solución dominante:** **WordPress**.
  * **Punto crítico:** Obliga a mantener los componentes de seguridad muy actualizados para evitar ciberataques.

* **3. Tendencia Actual: Headless CMS ("Sin cabeza")**
  * Separa **contenido y presentación**.
  * **Funcionamiento:** El contenido se ofrece mediante **APIs REST/GraphQL**.
  * **Gran ventaja:** **Omnicanalidad**. Permite reutilizarlo en web, apps móviles y otros dispositivos.

## 6. Conclusión

La modernización de la Administración Pública -> ecosistema tecnológico integrado. 

1. **Digitalización:** convierte papel en documento digital.
2. **DMS:** gestión interna del ciclo de vida documental. Cumpliendo requisitos legales del ENI (firmas, metadatos, expedientes XML)
3. **CMS:** proyecta actividad administrativa hacia el exterior, creación y publicación de contenidos en sedes electrónicas. Cumpliendo así con los principios de transparencia y servicio público del entorno digital.