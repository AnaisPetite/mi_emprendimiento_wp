# Decisiones de mi sitio

*Emprendimiento:* Nabi Skin  
*Fecha de entrega:* 16 de diciembre de 2026 · *Última actualización:* 15 de diciembre de 2026

## ⭐ Mi tema (destacado)
- **Tema y camino:** [Storefront](https://wordpress.org/themes/storefront/) — Camino 1: tema de WordPress (tema descargado, versión gratuita).
- **Versión y datos del tema:** Versión `4.6.2` (actualizado el 9 de diciembre de 2025), obtenido desde el repositorio oficial de WordPress / WooCommerce (versión gratuita), con requisito mínimo de PHP `5.6.0` y sin campo oficial de "Probado hasta" publicado en su ficha. Compatible con WooCommerce y activo en producción con **WordPress 7.2**, **WooCommerce 11.3.2** y **PHP 8.4.28**, sin usar constructores visuales como Elementor ni temas/extensiones de pago.
- **Justificación:** Elegí Storefront porque es un tema gratuito oficial para catálogo con WooCommerce, funciona para lo que necesita mi sitio de Nabi Skin y permite organizar los contenidos de mi home y prototipo de Stitch.
- **Coherencia y actualización:** Coincide con el tema activo en producción (`Storefront`). Actualizado respecto al tema anterior tras el cambio realizado en el proyecto.




**Emprendimiento:** Nabi Skin
**Fecha:** 25 Noviembre · **Última corrección:** (fecha)

## 1. Plugins (10 pts)

Al menos **5 plugins**, cada uno vale 2 pts. **SEO** y **contacto** son obligatorios; los otros 3 los eliges según lo que necesita tu sitio (parte de `docs/03-funcionalidades.md`). Guía: `guia-investigar-plugins.md`.

| *#* | *Funcionalidad* | *Plugin* | *Gratis o de pago* | *Qué incluye la versión gratis* | *Probado hasta (WP)* | *Requiere PHP* | *¿Funciona con tema propio?* | *Enlace a la ficha* |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| 1 | SEO (obligatorio) | Yoast SEO | Gratis (con versión Pro opcional) | Análisis de legibilidad, título SEO y meta descripciones. | 6.4 | 7.2 | Sí | [Yoast SEO](https://wordpress.org/plugins/wordpress-seo/) |
| 2 | Contacto (obligatorio) | Contact form 7 | Gratis | Creación de formularios personalizados y gestión de envíos. | 6.4 | 7.4 | Sí | [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) |
| 3 | Copia de seguridad | BackWPup | Gratis (versión Pro disponible) | Respaldos completos de base de datos y archivos del sitio. | 6.3 | 7.0 | Sí | [BackWPup](https://wordpress.org/plugins/backwpup/) |
| 4 | Filtro de Spam | Akismet Anti-spam | Gratis (planes comerciales opcionales) | Filtrado automático de comentarios de spam. | 6.4 | 7.0 | Sí | [Akismet Anti-Spam](https://wordpress.org/plugins/akismet/) |
| 5 | Newsletter / Suscripción | Mailchimp for WordPress | Gratis (versión Pro disponible) | Formularios de suscripción enlazados a listas de correo. | 6.4 | 5.6 | Sí | [Mailchimp for WordPress](https://wordpress.org/plugins/mailchimp-for-wp/) |

## 2. Páginas de la fase 1 (5 pts)

**5 páginas**, 1 pt cada una. **Inicio** y **Contacto** son obligatorias; las otras 3 las eliges (no pueden ser del carro de compras).

| # | Página | Por qué la elijo (una línea) |
|---|---|---|
| 1 | Inicio (obligatoria) | Cumple con la funcionalidad principal de presentar la marca y captar la atención. |
| 2 | Contacto (obligatoria) | Es obligatoria y permite que los clientes resuelvan dudas directas sobre los productos de K-Beauty o sus envíos. |
| 3 | Nosotros | Es clave para transmitir la filosofía de la marca y generar confianza en pieles sensibles. |
| 4 | Blog | Espacio dedicado a educar a los usuarios mediante artículos sobre el cuidado de la piel y la doble limpieza coreana. |
| 5 | Preguntas frecuentes (FAQ) | Resuelve de forma rápida las dudas más comunes sobre los tipos de piel, envíos a Chile y métodos de pago. |

**Páginas que dejo para después:** (lista corta)

## 3. Plan del tema (5 pts)

- **Nombre del tema:** Storefront
- **Custom o descargado:** Descargado, porque ahorra tiempo y es eficiente.
- **Carta Gantt** del desarrollo del sitio (5 al 25 de noviembre). Puedes usar esta tabla o un diagrama Mermaid.

| Etapa | Desde | Hasta | Notas |
|---|---|---|---|
| Identidad visual | 2026-11-05 | 2026-11-08 | Definición de logotipo y colores. |
| Home | 2026-11-09 | 2026-11-11 | Estructura y diseño de la página principal. |
| Páginas | 2026-11-12 | 2026-11-13 | Creación de Nosotros, Contacto, Blog y FAQ. |
| Plugins | 2026-11-14 | 2026-11-17 | Instalación y configuración de los 5 plugins. |
| **Checkpoint (18 nov)** | 2026-11-18 | 18 nov | Revisión de avances y corrección de errores. |
| Ajustes y formulario | 2026-11-19 | 2026-11-24 | Pruebas finales de diseño y formularios. |
| **Entrega final (25 nov)** | 2026-11-25 | 25 nov | Publicación definitiva del sitio web. |

Ejemplo con Mermaid (GitHub lo muestra como gráfico):

```mermaid
gantt
    dateFormat YYYY-MM-DD
    title Plan de mi sitio
    section Tema
    Identidad visual :2026-11-05, 4d
    Home             :2026-11-09, 4d
    section Contenido
    Páginas          :2026-11-12, 5d
    Plugins          :2026-11-14, 4d
    Checkpoint       :milestone, 2026-11-18, 0d
    Ajustes          :2026-11-19, 6d
    Entrega final    :milestone, 2026-11-25, 0d
```



## 4. Plan B (5 pts)

Qué hago si algo no funciona. **Al menos 3 riesgos**, cada uno con su mitigación y cuándo se activa.

| Riesgo | Qué hago | Cuándo se activa (fecha o señal) |
|---|---|---|
| Problemas de conexión con InfinityFree (Error 500) | Espero unos minutos y reintento; si persiste, continuo desarrollando de manera local en Local | Si el sitio o el panel de hosting dejan de responder por más de 1 hora. |
| Un plugin falla o rompe el diseño | Desactivo el plugin conflictivo desde el panel o por FTP y busco una alternativa anotada. | Al instalarlo o actualizarlo si genera errores críticos. |
| El correo del formulario de contacto no llega | Reviso la configuración SMTP o cambio temporalmente a una notificación en pantalla de éxito. | Antes del checkpoint del 18 de noviembre tras realizar pruebas de envío. |

## Cambios respecto de la Sumativa 2 (solo en el checkpoint del 18 nov)

| Qué cambié | Qué había antes | Por qué | Evidencia (captura o commit) |
|---|---|---|---|
| Actualización de la versión de WordPress | Versión anterior de WP | Para lograr compatibilidad y permitir el funcionamiento correcto del plugin de contacto en el sitio | <img width="452" height="425" alt="Captura de pantalla 2026-11-18 203109" src="https://github.com/user-attachments/assets/e5f230e8-1a6c-4b89-9bb9-bdf870fcf3c6" /> |
| Integración de página de Contacto con formulario | Estructura básica de contacto | Para cumplir con los requisitos de interacción y habilitar el canal directo con clientes | <img width="722" height="376" alt="Captura de pantalla 2026-11-18 204019" src="https://github.com/user-attachments/assets/050aff46-7c46-4dbe-8143-062ee712a568" /> |

**Decisión:** Continúo con mi propuesta para **Nabi Skin**, validando que la solución técnica del formulario de contacto quedó operativa tras resolver la actualización del sistema.
