# Guía de Uso Oficial & Manual Operativo — Trebond Inmobiliaria

**Versión:** 4.4 (Correo `@trebond.com.ar` en Vivo, Avisos Integrales con PDFs Adjuntos, Experiencia Móvil Multi-Rol y Manual Integral — Diciembre 2026)  
**Dirección de Trebond:** Sofía Bondino & Andrés Trevisán  
**Email Institucional:** `administracion@trebond.com.ar`  
**Sistema en Vivo:** [https://trebond-frontend.vercel.app](https://trebond-frontend.vercel.app)  
**Guía Interactiva (GitHub Pages):** [https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)

---

## Novedades en v4.4 (Correo `@trebond.com.ar` en Vivo, Avisos + PDFs y Experiencia Móvil)

- **Correo Institucional `@trebond.com.ar` 100% Activo (Sección 18B):** Cloudflare Email Routing (`administracion@`, `contacto@`, `sofia@`, `andres@trebond.com.ar` reenviados a los Gmails de Sofía y Andrés) + envío automático vía Resend HTTPS API con DKIM/SPF/DMARC verificados y plantilla HTML institucional Trebond.
- **Notificaciones Integrales con PDFs Adjuntos y Cero Duplicados:** cobertura completa de eventos (firmas parciales y activación de contratos, descargos de check-in al dueño y admin, pagos, liquidaciones acreditadas, consultas web/CRM, tasaciones, aprobación/rechazo de propiedades, autorizaciones y tickets), adjuntando automáticamente el **Recibo Oficial PDF**, la **Liquidación PDF** y el **Acta de Check-in PDF**.
- **Auditoría Móvil Multi-Rol, Catálogo/Mapa y PDFs A4 (Secciones 18 y 19):** pruebas en vivo de todos los perfiles no-admin (`Visitante`, `Inquilino`, `Propietario`, `Vendedor`, `Comprador`) en 360–390 px, mapa lateral fijo en escritorio (`/propiedades`), mapa móvil compacto centrado en Rosario (`/mapa`), modal de pagos corregido (`/portal/pagos`) y Estados de Cuenta en PDF A4 sin solapamientos.
- **Edición de Documentos en la App (Sección 07B y FAQ 13):** detalle claro sobre los 5 modelos editables en `/admin/legajos` (edición de campos en pantalla + descarga `.docx` / `.pdf`) y cláusulas editables en contratos digitales.

## Novedades en v4.3 (Cobertura 100% con capturas reales de producción)

- **Circuito Completo de Ventas (Sección 07C) + Vistas + Aprobación de Cambios:** flujo paso a paso (*Autorización con vencimiento y renovación → Legajo de escritura e informes → Publicación en USD y contador real de vistas para el propietario → Moderación `Antes → Después` en `/admin/property-approvals` → CRM y Turnos*).
- **Puente Cobro → Pre-liquidación al Dueño:** al cobrar un alquiler en Caja (`/admin/caja`), botón directo para pre-cargar la liquidación en `/admin/liquidaciones`.
- **Seguimiento completo de Legales +2m:** detección diaria con pase manual en `/admin/legales` y vista real del cartel rojo de mora en `/portal`.

## Novedades en v4.2 (Modelos oficiales, capturas de referencia y aclaraciones)

- **Carpeta de Legajos y 5 Modelos Editables (Word y PDF):** sección **Legajos & Modelos** (`/admin/legajos`) para Alquileres y Ventas, con generador en `.docx` y `.pdf` de *Contrato de Locación 24m IPC (25 cláusulas)*, *Recibo de Seña*, *Recibo de Llaves*, *Liberación de Garantías* y *Autorización de Venta* con identidad **Trebond Inmobiliaria** (`administracion@trebond.com.ar`) y oficina/corredor editables.
- **Reservas / Señas con descuento automático al ingreso:** al cobrar el ingreso en Caja (`/admin/caja`), aplica con un clic `Alquiler + Honorarios + Sellado + Informes − Seña` y marca la seña como descontada.
- **Cierre Integral de Contrato y Recibo de Llaves:** genera Recibo de Llaves, Liberación de Garantías, liquidación de depósito, nueva autorización opcional y correo automático al propietario informando que servicios, impuestos y expensas vuelven a su cargo.
- **Libro de IVA Ventas completo (formato Gexion):** réplica en `/admin/libro-iva` con sello `✔ ARCA` + CAE, columnas por alícuota (`21%`, `10,5%`, `27%`), totales discriminados al pie y descarga Excel/CSV.
- **Seguros de Incendio endosados, Legales +2m manual y Check-in 10 días:** control de pólizas en `/admin/seguros`, aviso diario con activación siempre manual en `/admin/legales`, y contador de 10 días corridos en el Portal del Inquilino.

---

## Cuentas de Prueba (Entorno Demostración sin PII Real)

| Rol | Correo | Contraseña | Acceso |
| :--- | :--- | :--- | :--- |
| **Administrador** | `admin@trebond.com` | `admin123` | [/admin](https://trebond-frontend.vercel.app/admin) |
| **Propietario (Dueño)** | `marcelo.rodriguez@owner.com` | `admin123` | [/dashboard/owner](https://trebond-frontend.vercel.app/dashboard/owner) |
| **Inquilino** | `carlos@tenant.com` | `admin123` | [/portal](https://trebond-frontend.vercel.app/portal) |

> Para abrir la guía completa con todas las capturas ampliables y preguntas frecuentes desplegables, ingresá a: **[https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)**.
