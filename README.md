# Guía de Uso y Manual Operativo v5.0 — Trebond Inmobiliaria

**Versión:** 5.0 (Rediseño Web & Móvil, Modo Invitado Público, Google Calendar Conectado y Guía Simplificada — Diciembre 2026)  
**Dirección de Trebond:** Sofía Bondino & Andrés Trevisán  
**Email Institucional:** `administracion@trebond.com.ar`  
**Sistema en Vivo:** [https://trebond-frontend.vercel.app](https://trebond-frontend.vercel.app)  
**Guía Interactiva (GitHub Pages):** [https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)

---

## Novedades en v5.0

- **Manual Simplificado en 8 Capítulos + Filtro por Perfil:** elegí en la barra superior ver *Todo el Manual*, *Visitantes y Clientes* o *Solo Administración*, con galerías desplegables para no recargar la lectura y exportación automática a PDF.
- **Nuevo Diseño Web y Experiencia Móvil (Diciembre 2026):** portada arquitectónica con propiedad destacada en vivo, buscador móvil en la primera pantalla, carrusel deslizable de barrios de Rosario, animaciones suaves al hacer scroll y botones táctiles optimizados en todos los portales no-admin.
- **Modo Invitado Abierto (`/dashboard/guest`):** habilitado para recorrer sin registro ni contraseña (ideal para compartir con familiares o clientes), manteniendo protegidas las rutas privadas de cada perfil y Administración.
- **Google Calendar Compartido en Vivo:** cuenta de agenda conectada (`CONECTADO A GOOGLE CALENDAR` en `/admin/config-agencia`) y compartida con Sofía y Andrés.
- **AFIP Homologación + Libro de IVA Ventas + Emails `@trebond.com.ar`:** certificado digital real en Homologación (`isMock: false`), Libro de IVA formato Gexion y envío institucional con PDFs adjuntos (Recibos, Liquidaciones y Actas de Check-in).

---

## Accesos Rápidos

| Rol | Qué permite | Ruta |
| :--- | :--- | :--- |
| **Visitante / Invitado** | Recorrer propiedades, mapa y resumen sin crear cuenta | [`/dashboard/guest`](https://trebond-frontend.vercel.app/dashboard/guest) |
| **Registro de Clientes** | Crear cuenta como *Inquilino, Propietario, Comprador o Vendedor* | [`/signup`](https://trebond-frontend.vercel.app/signup) |
| **Portales de Clientes** | Pagos, recibos PDF, check-in 10 días, tickets, liquidaciones y vistas | `/portal` · `/dashboard/owner` · `/dashboard/buyer` · `/dashboard/seller` |
| **Administración** | Panel integral para cuentas autorizadas `@trebond.com.ar` | [`/admin`](https://trebond-frontend.vercel.app/admin) |

> Abrí la guía visual completa con capturas ampliables y filtro por perfil en: **[https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)**.
