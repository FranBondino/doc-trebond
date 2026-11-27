# Guía de Uso Oficial & Manual Operativo — Trebond Inmobiliaria

**Versión:** 4.1 (Edición Editorial Limpia & Capturas Renovadas — Noviembre 2026)  
**Dirección de Trebond:** Sofía Bondino (Corredora Inmobiliaria Matriculada · COCIR N° 2184) & Andrés Trevisán (Dirección & Gestión Inmobiliaria)  
**Sistema en Vivo:** [https://trebond-frontend.vercel.app](https://trebond-frontend.vercel.app)  
**Guía Interactiva (GitHub Pages):** [https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)

---

## Novedades en v4.1 (Respuestas a sus observaciones)

- **Navegación, logo y botón "Aprobar Solicitud" corregidos:** menú lateral del Administrador organizado en **5 submenús desplegables** (`Alquileres & Contratos`, `Finanzas & Caja`, `Propiedades & Clientes`, `Comercial & Visitas` y `Mantenimiento & Gestión`), logo recortado al ras en la barra superior, botón `+ Nuevo` con un solo `+`, y botón **Aprobar Solicitud** en una sola línea en `/admin/solicitudes`.
- **Comisiones personalizadas por contrato:** al crear, editar o renovar un contrato se puede definir un porcentaje propio para el propietario y/o para el inquilino (incluso `0%`), o dejarlo vacío para heredar el porcentaje global de agencia. Ese porcentaje aplica automáticamente en **Cobrar Alquiler** y **Liquidaciones** (individual y en lote).
- **Cobrar Alquiler más práctico:** el selector de **Mes y Año** está arriba (Sección 1), precarga automáticamente los conceptos de Cuenta Corriente del mes elegido, permite editar el título de cada concepto adicional y alternar con un clic entre `+ Cargo` y `− A favor`, más botón directo al **Cierre de Caja**.
- **Múltiples Cajas Operativas guardadas:** gestión de cajas desde `/admin/caja` (ícono *Administrar Cajas*) persistida en base de datos.
- **Cuenta Corriente con conceptos a favor y fechas futuras:** desde `+ Nuevo -> Concepto a cliente` se imputan cargos o descuentos (`A favor / Crédito`), con fecha real (incluso futura) y período de cobro para precarga automática.
- **Liquidaciones vs. Facturación AFIP diferenciadas:** avisos superiores claros con enlace directo entre ambos módulos y botón **Emisión en Lote**.
- **Firma Digital y OTP más claros:** advertencia amarilla si un Administrador abre el enlace de firma de un cliente, avisos en amarillo/rojo explicando el botón **"Obtener de Notificación"** mientras el correo opere en modo prueba, y acceso directo al certificado digital SHA-256 una vez firmado.
- **Portales 100% reales y menú Propietario reordenado:** Portafolio → Liquidaciones → Agenda de Visitas → Servicios y Mantenimiento → Garantías / Depósitos, con cifras y contratos reales.
- **Web Pública transparente:** `/nosotros` con **Sofía Bondino** (COCIR N° 2184) y **Andrés Trevisán**, y textos sin menciones a *"Tasación Algorítmica"* en `/`, `/tasaciones`, `/servicios` y `/guia`.

---

## Cuentas de Prueba (Entorno Demostración sin PII Real)

| Rol | Correo | Contraseña | Acceso |
| :--- | :--- | :--- | :--- |
| **Administrador** | `admin@trebond.com` | `admin123` | [/admin](https://trebond-frontend.vercel.app/admin) |
| **Propietario (Dueño)** | `marcelo.rodriguez@owner.com` | `admin123` | [/dashboard/owner](https://trebond-frontend.vercel.app/dashboard/owner) |
| **Inquilino** | `carlos@tenant.com` | `admin123` | [/portal](https://trebond-frontend.vercel.app/portal) |

> Para abrir la guía completa con todas las capturas ampliables y preguntas frecuentes desplegables, ingresá a: **[https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)**.
