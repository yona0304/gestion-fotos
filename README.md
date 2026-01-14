# DriveBox - Sistema de Gestión de Activos y Optimización WebP (Integración WordPress)

**Sistema Full Stack desarrollado en PHP Nativo e integrado al ecosistema de WooCommerce para la automatización, almacenamiento y optimización de imágenes.**

---

## 📌 Descripción del Proyecto

**DriveBox** es una solución de software hecha a medida que funciona como una capa administrativa superior para el e-commerce de _Operación Sistémica_. A diferencia de un plugin convencional, es un aplicativo independiente que interactúa directamente con el núcleo de WordPress.

El sistema resuelve la problemática de la carga manual de imágenes, automatizando la conversión a formatos de nueva generación (**WebP**) y organizando los activos en el servidor para su consumo inmediato en la tienda online, sin depender de frameworks pesados, garantizando máxima velocidad.

---

## 🎯 Objetivo del Sistema

- **Centralizar** el almacenamiento de imágenes de productos y evidencias operativas.
- **Automatizar la optimización** de imágenes (conversión a WebP) para mejorar el SEO y rendimiento web.
- **Gestionar imágenes 360°** de forma estructurada mediante carpetas específicas.
- **Visualizar métricas** de rendimiento y actividad de subida de archivos en tiempo real.
- **Proveer una interfaz intuitiva** para la búsqueda y organización de archivos.

---

## 🧩 Funcionalidades Principales

### 🏠 Dashboard de Analítica

- Visualización gráfica de la actividad del sistema.
- Contadores en tiempo real de: Subidas hoy, subidas del mes y acumulado anual.
- Gráficos de tendencia de subidas (Fotos vs. Imágenes 360).
- Desglose de actividad semanal.

### 📂 Gestor de Archivos (Drive)

- Navegación fluida por directorios y subdirectorios (Breadcrumbs).
- **Vistas dinámicas:** Opción de alternar entre _Vista de Cuadrícula_ (Grid) y _Vista de Lista_ (List).
- **Buscador inteligente** para localizar archivos y carpetas rápidamente.
- Previsualización de imágenes de alta calidad.

### ⚙️ Procesamiento de Imágenes (Backend)

- **Conversión automática:** Al subir imágenes, el sistema detecta el formato, lo procesa usando librerías del servidor (GD/Imagick) y lo convierte a `.webp` (calidad 80%) para reducir peso sin perder calidad visual.
- **Integración WP:** Las imágenes procesadas se inyectan automáticamente en la biblioteca de medios de WordPress (`wp_insert_attachment`) evitando la generación de miniaturas basura.
- **Gestión de metadatos** para SEO (nombres de archivo optimizados).

### 🔄 Módulo de Productos 360

- Estructura de carpetas especializada para agrupar secuencias de imágenes destinadas a visores 360°.
- Lógica de redimensionado automático a `800x800px` con lienzo transparente para estandarizar la vista del producto.

---

## 🛠️ Tecnologías Utilizadas

Este proyecto destaca por **no depender de frameworks pesados**, utilizando una arquitectura ligera y eficiente:

**Backend**

- **PHP (Nativo):** Lógica del servidor, manejo de sesiones y manipulación de archivos.
- **WordPress Core (`wp-load.php`):** Integración para reutilizar la conexión a BD y funciones nativas del CMS.
- **GD & Imagick:** Librerías para el procesamiento gráfico y conversión de formatos.

**Frontend**

- **HTML5 & Tailwind CSS:** Diseño de interfaz moderno, responsivo y visualmente atractivo.
- **Vanilla JavaScript:** Lógica del cliente sin dependencias (No React/Vue), logrando una carga instantánea.
- **Vanilla-Tilt.js:** Efectos 3D interactivos en el módulo de Login.

**Seguridad e Infraestructura**

- **JWT (JSON Web Tokens):** Autenticación segura consumiendo la REST API de WordPress.
- **MySQL:** Base de datos compartida con el ecosistema WooCommerce.

---

## 🖼️ Evidencia Visual

> _Nota: Las siguientes imágenes corresponden a capturas reales del sistema en producción._

### 1. Login Interactivo con Efecto 3D

Diseño personalizado con validación de usuarios vía API REST.
![Login del sistema](images/login.png)

### 2. Dashboard de Métricas

Panel de control con estadísticas de uso y gráficos de rendimiento en tiempo real.
![Dashboard del sistema](images/dashboard.png)

### 3. Vista cuadricula o lista de los archivos o carpetas

Gestión visual
![Vista de archivos en lista](images/lista.png)
![Vista de archivos en cuadricula](images/cuadricula.png)

### 4. Vista de producto

Evidencia de la optimización automática de archivos al momento de la carga.
![Vista de detalle del producto](images/detalle.png)

---

## 👨‍💻 Mi Rol en el Proyecto

**Desarrollador Full Stack**

- **Arquitectura:** Diseño de la integración híbrida entre PHP nativo y el núcleo de WordPress.
- **Backend:** Desarrollo de los scripts de conversión de imágenes y endpoints para la gestión de archivos.
- **Frontend:** Maquetación completa (UI/UX) utilizando Tailwind CSS y desarrollo de la lógica de interacción con JavaScript puro.
- **Seguridad:** Implementación del sistema de login basado en Tokens JWT.

---

## 📄 Aviso Legal

Este proyecto fue desarrollado como una solución interna para **Operación Sistémica**. El código fuente es propiedad de la empresa. Este repositorio/documento se presenta únicamente con fines demostrativos para el portafolio profesional del autor.

---

### ✍️ Autor

**Yonatan Vides**
_Desarrollador de Software Full Stack_
