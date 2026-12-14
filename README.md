# ZAPATOSCRAK — Sistema Web de Ventas, Compras e Inventario (Proyecto Académico)

Proyecto desarrollado con fines académicos para el centro educativo, enfocado en la implementación de una aplicación web con **PHP** y **XAMPP**, respaldada por una base de datos relacional (`database/zapatoscrak.sql`) y documentación técnica[span_0](start_span)[span_0](end_span).

## 🎯 Objetivos Académicos

* Aplicar los fundamentos del desarrollo web del lado del servidor utilizando **PHP** en un entorno local con **XAMPP**
* Diseñar y desplegar una base de datos relacional mediante el script `database/zapatoscrak.sql` y la configuración en `config/database.php`
* Organizar una aplicación web por módulos funcionales (autenticación, catálogo de productos, inventario, compras, ventas, clientes, proveedores y reportes)
* Elaborar y mantener documentación técnica de apoyo (`MANUAL_XAMPP.md`, `DOCUMENTACION/Informe_ZAPATOSCRAK.md` y `DOCUMENTACION/Modelo_datos.md`)[span_1](start_span)[span_1](end_span)

---

## 🛠️ Tecnologías y Herramientas Utilizadas

* **Lenguaje backend:** PHP
* **Servidor local:** XAMPP (Apache y base de datos)
* **Base de datos:** Script SQL en `database/zapatoscrak.sql`
* **Interfaz y estilos:** Plantillas compartidas en `includes/` (`header.php`, `footer.php`) y hoja de estilos `css/estilos.css`
* **Documentación del proyecto:** Archivos en formato Markdown dentro del repositorio[span_2](start_span)[span_2](end_span)

---

## 📁 Estructura del Repositorio

```text
ZAPATOSCRAK/
├── index.php
├── dashboard.php
├── login.php
├── registro.php
├── logout.php
├── MANUAL_XAMPP.md
├── README.md
├── config/
│   ├── auth.php
│   └── database.php
├── css/
│   └── estilos.css
├── database/
│   └── zapatoscrak.sql
├── DOCUMENTACION/
│   ├── Informe_ZAPATOSCRAK.md
│   └── Modelo_datos.md
├── includes/
│   ├── header.php
│   └── footer.php
├── productos/
│   ├── index.php
│   ├── nuevo.php
│   └── editar.php
├── inventario/
│   └── index.php
├── compras/
│   ├── index.php
│   └── nueva.php
├── ventas/
│   ├── index.php
│   └── nueva.php
├── clientes/
│   └── index.php
├── proveedores/
│   └── index.php
└── reportes/
    └── index.php

🧩 Módulos Implementados
 * Control de acceso y sesión: index.php, login.php, registro.php, logout.php y config/auth.php
 * Conexión y base de datos: config/database.php y database/zapatoscrak.sql
 * Panel principal y diseño común: dashboard.php, css/estilos.css, includes/header.php y includes/footer.php
 * Gestión de productos: productos/index.php, productos/nuevo.php y productos/editar.php
 * Control de inventario: inventario/index.php
 * Registro de compras: compras/index.php y compras/nueva.php
 * Registro de ventas: ventas/index.php y ventas/nueva.php
 * Gestión de clientes y proveedores: clientes/index.php y proveedores/index.php
 * Consulta de reportes: reportes/index.php
⚙️ Puesta en Marcha en Entorno Local (XAMPP)
 * Copia o extrae la carpeta ZAPATOSCRAK dentro de htdocs en tu instalación de XAMPP
 * Inicia los módulos correspondientes en el panel de control de XAMPP
 * Crea la base de datos en tu gestor y ejecuta el script database/zapatoscrak.sql
 * Revisa la configuración de conexión en config/database.php
 * Ingresa desde el navegador a http://localhost/ZAPATOSCRAK/
> Para conocer el procedimiento detallado en XAMPP, consulta MANUAL_XAMPP.md.
> 
📄 Documentación Complementaria del Proyecto
 * DOCUMENTACION/Informe_ZAPATOSCRAK.md: Informe académico del sistema
 * DOCUMENTACION/Modelo_datos.md: Detalle del modelo de datos del proyecto
 * MANUAL_XAMPP.md: Manual de instalación y ejecución en XAMPP
🏫 Nota Académica
Este proyecto fue realizado como trabajo práctico para el centro educativo con fines de aprendizaje y demostración técnica.

 
