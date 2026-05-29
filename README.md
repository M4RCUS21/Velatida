# 🚀 Velatida — Plataforma SaaS Omnicanal de Reseñas

> **⚠️ NOTA DE CONFIDENCIALIDAD:** > El código fuente de este proyecto es **privado** debido a acuerdos de confidencialidad y uso comercial propietario (© Velatida). Este repositorio actúa exclusivamente como un **Caso de Estudio Técnico** para documentar la arquitectura, el diseño de base de datos y las soluciones de ingeniería implementadas durante su desarrollo.

## 📖 Resumen del Proyecto

**Velatida** es una plataforma SaaS multi-tienda (arquitectura multi-tenant) diseñada para la recolección, gestión y visualización de reseñas de clientes verificadas. El sistema se integra de forma nativa con **PrestaShop** y **WooCommerce** mediante webhooks asíncronos, garantizando que cada valoración mostrada provenga de un pedido real.

## 🛠️ Stack Tecnológico

El proyecto se divide en tres grandes capas operativas:

* **Backend & API Core:** Laravel 11 (PHP 8.2+), MariaDB / MySQL 8.
* **Integraciones CMS:** PHP Nativo (Módulo PrestaShop compatible v1.7-v9) y Plugin WordPress/WooCommerce.
* **Frontend (Widgets):** JavaScript Vanilla (ES6+) Zero-dependencies, inyección DOM y CSS encapsulado.

## 🏗️ Arquitectura y Flujo de Datos

El sistema sigue una arquitectura orientada a eventos mediante webhooks:

1. **Trigger de Pedido:** La tienda origen (PS o Woo) detecta un cambio de estado en un pedido (ej. "Entregado").
2. **Webhook Síncrono/Asíncrono:** Se envía un payload seguro a la API REST de Laravel.
3. **Cola y Retraso (Delay):** Laravel registra el pedido de forma idempotente y programa el envío de invitaciones (emails mediante plantillas Blade) según la configuración de la tienda.
4. **Recolección:** El cliente valora a través de un formulario web público servido por el backend.
5. **Inyección de Widgets:** Un script remoto (`widget.js`) inyectado en las tiendas renderiza las valoraciones dinámicamente en el frontend del cliente.

## 🔐 Seguridad y Autenticación

Para garantizar la integridad de los datos procedentes de los e-commerce, se implementó un sistema de seguridad dual:

* **PrestaShop (HMAC-SHA256):** Cada petición se firma digitalmente usando una `private_key`. Un middleware en Laravel (`VerifyShopSignature`) valida la autenticidad comparando los hashes (timing-safe `hash_equals`).
* **WooCommerce (Key Pair):** Sistema de validación directa usando `public_key` en el payload y `private_key` cifrada en los headers (`X-Velatida-Key`).

## ⚡ Soluciones de Ingeniería Destacadas

Durante el desarrollo de esta plataforma, me enfrenté a retos arquitectónicos complejos que resolví de la siguiente manera:

* **Zero-Dependency Frontend:** El script renderizador (`widget.js`) pesa mínimamente y no requiere jQuery ni React. Utiliza **MutationObserver** para garantizar la compatibilidad con tiendas Single Page Application (SPA).
* **Inyección SEO Técnica Dinámica:** El script lee el DOM, detecta schemas JSON-LD existentes en las tiendas (inyectados por PS o Woo) y realiza un *merge* inteligente agregando los atributos `AggregateRating` y `Review`, evitando duplicidades que penalizarían en Google.
* **Caché Estática de Alto Rendimiento:** En el módulo de PrestaShop, para evitar saturar la base de datos durante el renderizado de catálogos (listados de 20+ productos), se implementó una lectura en memoria estática que anula las consultas SQL redundantes.
* **Gestión de Planes y Suscripciones:** Uso de bloqueos pesimistas en base de datos (`lockForUpdate()`) para controlar la concurrencia al descontar créditos de envíos mensuales según el plan del tenant (Free, Starter, Pro, Elite).

## 👨‍💻 Mi Rol en el Proyecto

* Diseño del modelo de datos relacional (13 tablas principales).
* Desarrollo integral de la API RESTful en Laravel.
* Programación de los plugins/módulos nativos para PrestaShop y WooCommerce.
* Creación del motor de inyección de widgets JavaScript.
