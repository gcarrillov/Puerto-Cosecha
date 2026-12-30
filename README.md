# PUERTO COSECHA

Plataforma web diseñada para conectar **productores agrícolas** con **empresas importadoras y exportadoras**, facilitando la gestión de operaciones comerciales, la administración de documentación aduanera y la generación de reportes analíticos.

---

## Tabla de Contenidos

1. [Descripción del Proyecto](#1-descripción-del-proyecto)
2. [Requisitos del Sistema](#2-requisitos-del-sistema)
3. [Instalación y Configuración](#3-instalación-y-configuración)
4. [Estructura de Módulos](#4-estructura-de-módulos)
5. [Flujos de Uso](#5-flujos-de-uso)
6. [Reportes Disponibles](#6-reportes-disponibles)
7. [Datos de Ejemplo (Fixtures)](#7-datos-de-ejemplo-fixtures)

---

## 1. Descripción del Proyecto

**PUERTO COSECHA** es una solución integral orientada a optimizar y garantizar la trazabilidad del comercio de productos agrícolas.

### Funcionalidades Principales

- **Catálogo público:** Visualización de productos agrícolas sin requerir autenticación.
- **Gestión de productos:** Registro, edición y administración de inventario por parte de los productores.
- **Gestión de operaciones:** Creación, seguimiento y control del ciclo de vida de operaciones de importación y exportación.
- **Documentación aduanera:** Carga y vinculación de documentos (facturas, *packing lists*, certificados de origen) a cada operación.
- **Normativa y trazabilidad:** Asociación de **Incoterms** y normativas aplicables para el seguimiento completo de cada transacción.

### Actores del Sistema

| Actor | Rol Principal |
| :--- | :--- |
| **Visitante** | Explora el catálogo público de productos. |
| **Productor** | Registra y administra sus productos y niveles de stock. |
| **Empresa** | Crea operaciones comerciales y gestiona la documentación aduanera. |
| **Administrador** | Supervisa y administra todas las entidades del sistema. |

---

## 2. Requisitos del Sistema

| Componente | Versión / Especificación |
| :--- | :--- |
| Python | 3.12 o superior |
| Django | 5.x |
| Base de datos | PostgreSQL |
| Adaptador DB | `psycopg2-binary` |

> **Nota:** Se recomienda utilizar un entorno virtual (`venv` o `conda`) para aislar las dependencias del proyecto.

---

## 3. Instalación y Configuración

Sigue estos pasos para desplegar el entorno de desarrollo local:

1. **Clonar el repositorio:**

   ```bash
   git clone <url_del_repositorio>
   cd Puerto-Cosecha
