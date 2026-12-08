# Guía de Uso Oficial & Manual Operativo — Trebond Inmobiliaria

**Versión:** 4.3 (Manual Integral: Alquileres, Ventas, Legajos, Libro IVA Gexion, Seguros, Legales, Check-in 10d y Cierre — Diciembre 2026)  
**Dirección de Trebond:** Sofía Bondino & Andrés Trevisán  
**Email Institucional:** `administracion@trebond.com.ar`  
**Sistema en Vivo:** [https://trebond-frontend.vercel.app](https://trebond-frontend.vercel.app)  
**Guía Interactiva (GitHub Pages):** [https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)

---

## Novedades en v4.3 (Cobertura 100% con todas las capturas reales de producción)

- **Circuito Completo de Ventas (Sección 07C) + Vistas + Aprobación de Cambios:** flujo paso a paso (*Autorización con vencimiento y renovación → Legajo de escritura e informes → Publicación en USD y contador real de vistas para el propietario → Moderación `Antes → Después` en `/admin/property-approvals` → CRM y Turnos*).
- **Puente Cobro → Pre-liquidación al Dueño:** al cobrar un alquiler en Caja (`/admin/caja`), botón directo para pre-cargar la liquidación en `/admin/liquidaciones`.
- **Seguimiento completo de Legales +2m:** detección diaria con pase manual en `/admin/legales` y vista real del cartel rojo de mora en `/portal`.
- **Estado de Correo `@trebond.com.ar`, AFIP y Bot Fase 2:** documentado en Preguntas Frecuentes 11 y 12 junto con la configuración global de oficina y corredor en `/admin/config-agencia`.

## Novedades en v4.2 (Modelos oficiales, capturas de referencia y aclaraciones)

- **Carpeta de Legajos y 5 Modelos Editables (Word y PDF):** nueva sección **Legajos & Modelos** (`/admin/legajos`) para Alquileres y Ventas, con generador en `.docx` y `.pdf` de *Contrato de Locación 24m IPC (25 cláusulas)*, *Recibo de Seña*, *Recibo de Llaves*, *Liberación de Garantías* y *Autorización de Venta* con identidad **Trebond Inmobiliaria** (`administracion@trebond.com.ar`) y oficina/corredor editables (configurables por defecto en `/admin/config-agencia`).
- **Reservas / Señas con descuento automático al ingreso:** al cobrar el ingreso en Caja (`/admin/caja`), aplica con un clic `Alquiler + Honorarios + Sellado + Informes − Seña` y marca la seña como descontada.
- **Cierre Integral de Contrato y Recibo de Llaves:** genera Recibo de Llaves, Liberación de Garantías, liquidación de depósito, nueva autorización opcional y correo automático al propietario informando que servicios, impuestos y expensas vuelven a su cargo.
- **Libro de IVA Ventas completo (formato Gexion):** réplica en `/admin/libro-iva` con sello `✔ ARCA` + CAE, columnas por alícuota (`21%`, `10,5%`, `27%`), totales discriminados al pie y descarga Excel/CSV.
- **Seguros de Incendio endosados, Legales +2m manual y Check-in 10 días:** control de pólizas en `/admin/seguros`, aviso diario con activación siempre manual en `/admin/legales`, y contador de 10 días corridos en el Portal del Inquilino.

## Novedades en v4.1 (Respuestas a sus observaciones)

- **Navegación, logo y botón "Aprobar Solicitud" corregidos:** menú lateral del Administrador organizado en **5 submenús desplegables** (`Alquileres & Contratos`, `Finanzas & Caja`, `Propiedades & Clientes`, `Comercial & Visitas` y `Mantenimiento & Gestión`), logo recortado al ras en la barra superior, botón `+ Nuevo` con un solo `+`, y botón **Aprobar Solicitud** en una sola línea en `/admin/solicitudes`.
- **Comisiones personalizadas por contrato:** al crear, editar o renovar un contrato se puede definir un porcentaje propio para el propietario y/o para el inquilino (incluso `0%`), o dejarlo vacío para heredar el porcentaje global de agencia. Ese porcentaje aplica automáticamente en **Cobrar Alquiler** y **Liquidaciones** (individual y en lote).
- **Cobrar Alquiler más práctico:** el selector de **Mes y Año** está arriba (Sección 1), precarga automáticamente los conceptos de Cuenta Corriente del mes elegido, permite editar el título de cada concepto adicional y alternar con un clic entre `+ Cargo` y `− A favor`, más botón directo al **Cierre de Caja**.
- **Múltiples Cajas Operativas guardadas:** gestión de cajas desde `/admin/caja` (ícono *Administrar Cajas*) persistida en base de datos.
- **Cuenta Corriente con conceptos a favor y fechas futuras:** desde `+ Nuevo -> Concepto a cliente` se imputan cargos o descuentos (`A favor / Crédito`), con fecha real (incluso futura) y período de cobro para precarga automática.
- **Liquidaciones vs. Facturación AFIP diferenciadas:** avisos superiores claros con enlace directo entre ambos módulos y botón **Emisión en Lote**.
- **Firma Digital y OTP más claros:** advertencia amarilla si un Administrador abre el enlace de firma de un cliente, avisos en amarillo/rojo explicando el botón **"Obtener de Notificación"** mientras el correo opere en modo prueba, y acceso directo al certificado digital SHA-256 una vez firmado.
- **Portales 100% reales y menú Propietario reordenado:** Portafolio → Liquidaciones → Agenda de Visitas → Servicios y Mantenimiento → Garantías / Depósitos, con cifras y contratos reales.
- **Web Pública transparente:** `/nosotros` con **Sofía Bondino** y **Andrés Trevisán**, y textos sin menciones a *"Tasación Algorítmica"* en `/`, `/tasaciones`, `/servicios` y `/guia`.

---

## Cuentas de Prueba (Entorno Demostración sin PII Real)

| Rol | Correo | Contraseña | Acceso |
| :--- | :--- | :--- | :--- |
| **Administrador** | `admin@trebond.com` | `admin123` | [/admin](https://trebond-frontend.vercel.app/admin) |
| **Propietario (Dueño)** | `marcelo.rodriguez@owner.com` | `admin123` | [/dashboard/owner](https://trebond-frontend.vercel.app/dashboard/owner) |
| **Inquilino** | `carlos@tenant.com` | `admin123` | [/portal](https://trebond-frontend.vercel.app/portal) |

> Para abrir la guía completa con todas las capturas ampliables y preguntas frecuentes desplegables, ingresá a: **[https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)**.
