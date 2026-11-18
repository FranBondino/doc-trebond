# 📘 Guía de Uso Oficial & Manual Operativo — Trebond Inmobiliaria

**Plataforma Integral de Gestión Inmobiliaria**  
**Versión:** 3.0.0 (Producción Verificada — Datos Reales en Vivo) | **Fecha:** Noviembre 2026  
**Portal Web en Vivo:** [https://trebond-frontend.vercel.app](https://trebond-frontend.vercel.app)  
**Guía Renderizada (GitHub Pages):** [https://franbondino.github.io/doc-trebond/](https://franbondino.github.io/doc-trebond/)

---

## 📋 Contenido del Documento

1. [💡 Circuito Rápido de Operación en Producción (7 Minutos)](#-circuito-rápido-de-operación-en-producción-7-minutos)
2. [Enlaces Oficiales de Acceso a Producción](#1-enlaces-oficiales-de-acceso-a-producción)
3. [Cuentas de Acceso y Cierre de Sesión](#2-cuentas-de-acceso-y-cierre-de-sesión)
4. [Módulos Estrella & Capacidades Actualizadas (v3.0)](#3-módulos-estrella--capacidades-actualizadas-v30)
   - 🧭 [Barra Operativa Superior (`+ Nuevo`, USD en Vivo y `Cerrar sesión`)](#-barra-operativa-superior-nuevo-usd-en-vivo-y-cerrar-sesión)
   - 🎯 [Resumen Cliente 360° (`/admin/clientes/resumen`)](#-resumen-cliente-360-adminclientesresumen)
   - 📝 [Alta Directa de Contratos: Presenciales (con PDF) o Digitales (`/admin/contratos`)](#-alta-directa-de-contratos-presenciales-con-pdf-o-digitales-admincontratos)
   - 🏦 [Caja, Cobro Multi-Concepto con WhatsApp y Arqueo por Billetes (`/admin/caja`)](#-caja-cobro-multi-concepto-con-whatsapp-y-arqueo-por-billetes-admincaja)
   - 📖 [Cuentas Corrientes, Cargos Manuales e Intereses (`/admin/cuenta-corriente`)](#-cuentas-corrientes-cargos-manuales-e-intereses-admincuenta-corriente)
   - 💵 [Liquidaciones a Propietarios (`/admin/liquidaciones`)](#-liquidaciones-a-propietarios-adminliquidaciones)
   - 🧾 [Facturación Electrónica ARCA / AFIP Oficial (CAE & QR)](#-facturación-electrónica-arca--afip-oficial-cae--qr-adminfacturacion)
   - 💡 [Control Mensual de Servicios, Impuestos y Bonificaciones (`/admin/servicios-inquilinos`)](#-control-mensual-de-servicios-impuestos-y-bonificaciones-adminservicios-inquilinos)
   - 📊 [CRM Comercial y Pipeline Kanban de 8 Etapas (`/admin/crm`)](#-crm-comercial-y-pipeline-kanban-de-8-etapas-admincrm)
   - 🌐 [Catálogo Dual (Venta U$S / Alquiler ARS) & Sindicación Multi-Portal](#-catálogo-dual-venta-us--alquiler-ars--sindicación-multi-portal-adminpropiedades)
   - 🤳 [Firma Digital Segura con Biometría Facial, OTP y Sello SHA-256 (`SafeSign`)](#-firma-digital-segura-con-biometría-facial-otp-y-sello-sha-256-safesign)
   - 📱 [Portales de Inquilino y Propietario Mobile-First](#-portales-de-inquilino-y-propietario-mobile-first)
5. [Panel de Administración (Módulos Operativos)](#4-panel-de-administración-módulos-operativos)
6. [Guía de Uso: Portal del Inquilino y Postulantes](#5-guía-de-uso-portal-del-inquilino-y-postulantes)
7. [Guía de Uso: Portal del Propietario](#6-guía-de-uso-portal-del-propietario)
8. [Mapa Interactivo & Integración GPS Google Maps](#7-mapa-interactivo--integración-gps-google-maps)

---

## 💡 Circuito Rápido de Operación en Producción (7 Minutos)

Toda la plataforma opera 100% con registros reales en base de datos (sin datos ficticios ni botones de simulación en producción). Para validar el circuito operativo completo:

### 1️⃣ Paso 1: Ingresar como Administrador y Cargar Propiedad / Inquilino
- Ingrese a [https://trebond-frontend.vercel.app/login](https://trebond-frontend.vercel.app/login) con `admin@trebond.com` / `admin123`.
- En **Propiedades (`/admin/propiedades`)** o desde **`+ Nuevo -> Propiedad`**, registre el inmueble (Alquiler en ARS/USD o Venta en USD) y vincule a su propietario.
- Desde **Usuarios (`/admin/usuarios`)** (*"Agregar Usuario"*) o aprobando una postulación en **`/admin/solicitudes`**, registre al inquilino.

### 2️⃣ Paso 2: Alta Directa de Contrato (Presencial con PDF o Firma Digital)
- Presione **`+ Nuevo -> Contrato`** (disponible en toda la barra superior administrativa) o **"+ NUEVO CONTRATO"** en `/admin` y `/admin/contratos`.
- Al seleccionar un propietario con 1 propiedad disponible, el sistema la selecciona y precarga el canon automáticamente.
- Elija **Firma Presencial** (activa el contrato en el acto y permite subir el PDF escaneado hasta 10 MB) o **Firma Digital** (reserva el inmueble y envía aviso al inquilino y propietario).

### 3️⃣ Paso 3: Firma Digital SafeSign (Biometría Facial, OTP y SHA-256)
- Si eligió Firma Digital, el inquilino ingresa a `/portal/contratos`, acepta las cláusulas (Step 1), valida su código OTP de 6 dígitos (Step 2, recuperable también desde notificaciones), captura selfie en vivo + foto del frente del DNI (Step 3) y obtiene su certificado con validación AWS Rekognition (≥90%) y sello SHA-256 (Step 4).
- El propietario (`marcelo.rodriguez@owner.com` / `admin123`) ratifica desde `/dashboard/owner` y el contrato queda **Activo**.

### 4️⃣ Paso 4: Cobro Multi-Concepto con WhatsApp y Cierre de Caja por Billetes
- Ingrese a **Caja (`/admin/caja`)** y presione **"Cobrar Alquiler"** (o el botón **`$ Cobrar`** en `/admin/contratos`).
- El sistema calcula días e importe de mora, desglosa alquiler, gastos administrativos y servicios reales cargados (**TGI, Aguas, API**), admite retenciones (*Ganancias, IIBB, SUSS*) y medios de pago combinados (*Efectivo, Transferencia, Cheque, Depósito*), con envío de recibo por **WhatsApp y Email**.
- Al finalizar la jornada, presione **"Cierre de Caja"** para realizar el arqueo físico por denominación de billetes en **ARS** o **U$S**.

### 5️⃣ Paso 5: Cuentas Corrientes, Resumen Cliente 360° y Facturación AFIP
- En **Cuentas Corrientes (`/admin/cuenta-corriente`)**, use **`+ Cargo Manual`** o **`% Aplicar Interés`** y descargue el PDF correlativo (`REC-AAAAMM-XXXX`).
- Presione **"Resumen cliente"** en la barra superior (`/admin/clientes/resumen`) para consultar la ficha 360°, saldos vencidos, cupones a vencer y doble tabla de comprobantes vs. recibos.
- En **Facturación AFIP (`/admin/facturacion`)**, emita facturas A, B o C (asociadas a un pago validado o por emisión manual directa) con **CAE oficial** y **Código QR**.

### 6️⃣ Paso 6: Liquidación Neta al Dueño y Cierre de Sesión Seguro
- En **Liquidaciones (`/admin/liquidaciones`)**, emita la liquidación mensual descontando comisión y gastos autorizados.
- Presione el botón rojo **"Cerrar sesión"** en la barra operativa superior (junto a `+ Nuevo`) o al pie del menú lateral izquierdo para salir e ingresar con `carlos@tenant.com` / `admin123` y verificar el portal del inquilino.

---

## 1. Enlaces Oficiales de Acceso a Producción

| Servicio / Pantalla | URL Directa | Propósito |
|---|---|---|
| **Portal Web Público** | [https://trebond-frontend.vercel.app](https://trebond-frontend.vercel.app) | Catálogo de inmuebles, landing y accesos. |
| **Mapa Interactivo Fullscreen** | [https://trebond-frontend.vercel.app/mapa](https://trebond-frontend.vercel.app/mapa) | Mapa panorámico con todos los inmuebles y GPS. |
| **Panel General Admin** | [https://trebond-frontend.vercel.app/admin](https://trebond-frontend.vercel.app/admin) | Métricas de cartera, alertas 60 días y barra `+ Nuevo`. |
| **Resumen Cliente 360°** | [https://trebond-frontend.vercel.app/admin/clientes/resumen](https://trebond-frontend.vercel.app/admin/clientes/resumen) | Ficha integral, saldos vencidos, tablas A/B e impresión CC. |
| **Caja & Tesorería** | [https://trebond-frontend.vercel.app/admin/caja](https://trebond-frontend.vercel.app/admin/caja) | Caja diaria, cheques en cartera, cobro multi-concepto, CSV y arqueo por billetes. |
| **Cuentas Corrientes** | [https://trebond-frontend.vercel.app/admin/cuenta-corriente](https://trebond-frontend.vercel.app/admin/cuenta-corriente) | Libro mayor por cliente, `+ Cargo Manual`, `% Aplicar Interés` y PDF. |
| **Contratos de Alquiler** | [https://trebond-frontend.vercel.app/admin/contratos](https://trebond-frontend.vercel.app/admin/contratos) | Alta presencial/PDF o digital, visor dual `[Prop.]/[Inq.]` y cobro directo. |
| **Ajuste por Inflación (ICL/IPC)** | [https://trebond-frontend.vercel.app/admin/indexacion](https://trebond-frontend.vercel.app/admin/indexacion) | Simulador y aplicación de aumentos con 1.901 índices oficiales. |
| **Control de Servicios** | [https://trebond-frontend.vercel.app/admin/servicios-inquilinos](https://trebond-frontend.vercel.app/admin/servicios-inquilinos) | Seguimiento mensual de TGI, Aguas, API, luz, gas y expensas. |
| **Bonificaciones** | [https://trebond-frontend.vercel.app/admin/bonificaciones](https://trebond-frontend.vercel.app/admin/bonificaciones) | Seguimiento de rachas de cumplimiento y descuentos a inquilinos. |
| **Liquidaciones a Dueños** | [https://trebond-frontend.vercel.app/admin/liquidaciones](https://trebond-frontend.vercel.app/admin/liquidaciones) | Liquidación mensual neta con comisión y gastos descontados. |
| **Facturación ARCA / AFIP** | [https://trebond-frontend.vercel.app/admin/facturacion](https://trebond-frontend.vercel.app/admin/facturacion) | Emisión de Facturas A, B y C con CAE, QR y descarga PDF. |
| **CRM Comercial** | [https://trebond-frontend.vercel.app/admin/crm](https://trebond-frontend.vercel.app/admin/crm) | Pipeline Kanban de leads, analítica e interacciones. |
| **Gestión de Usuarios** | [https://trebond-frontend.vercel.app/admin/usuarios](https://trebond-frontend.vercel.app/admin/usuarios) | Alta y edición de propietarios, inquilinos, vendedores y administradores. |
| **Portal Inquilino (Mobile)** | [https://trebond-frontend.vercel.app/portal/pagos](https://trebond-frontend.vercel.app/portal/pagos) | Pagos, recibos, contratos digitales y tickets de arreglos. |
| **Portal Propietario** | [https://trebond-frontend.vercel.app/dashboard/owner](https://trebond-frontend.vercel.app/dashboard/owner) | Inmuebles, contratos, firma OTP y liquidaciones netas. |
| **Inicio de Sesión** | [https://trebond-frontend.vercel.app/login](https://trebond-frontend.vercel.app/login) | Formulario de acceso universal. |
| **Registro de Cuentas** | [https://trebond-frontend.vercel.app/signup](https://trebond-frontend.vercel.app/signup) | Registro de nuevas cuentas. |

---

## 2. Cuentas de Acceso y Cierre de Sesión

| Rol de Usuario | Email de Acceso | Contraseña | Alcance de Permisos |
|---|---|---|---|
| 🔴 **Administrador** | `admin@trebond.com` | `admin123` | Control global: Facturación AFIP, Caja, Contratos, Liquidaciones, CRM, Sindicación, Usuarios y Configuración. |
| 🟠 **Propietario** | `marcelo.rodriguez@owner.com` | `admin123` | Consulta de inmuebles propios, firma digital de alquileres con OTP y recibos de liquidación mensual. |
| 🟢 **Inquilino** | `carlos@tenant.com` | `admin123` | Firma digital de contrato, descarga de PDF, pagos, facturas con CAE y tickets de mantenimiento. |

- **Cierre de Sesión Explícito:** el panel de administración cuenta con botones visibles de **"Cerrar sesión"** en la barra operativa superior (junto a `+ Nuevo`), al pie del menú lateral izquierdo (`Sidebar`), en la barra superior (`Salir`) y en el menú móvil. Al cerrar sesión, se revoca el token previo y se redirige a `/login` sin bloqueos al volver a ingresar.
- **Nuevos Administradores:** pueden crearse en cualquier momento desde `/admin/usuarios` presionando **"Agregar Usuario"** y seleccionando el rol *Administrador (Admin)*.

---

## 3. Módulos Estrella & Capacidades Actualizadas (v3.0)

### 🧭 Barra Operativa Superior (`+ Nuevo`, USD en Vivo y `Cerrar sesión`)
- **Cotización USD en Vivo:** widget reactivo con cotización actualizada y enlace rápido a **Resumen cliente**.
- **Buscador Global y `+ Nuevo`:** menú unificado de 7 accesos directos (*Cobro / Pago a cliente, Confección comprobantes, Concepto a cliente, Movimiento de fondos, Propiedad, Cliente, Contrato*) más botón dedicado **Cerrar sesión**.

### 🎯 Resumen Cliente 360° (`/admin/clientes/resumen`)
- **Buscador Predictivo:** búsqueda por nombre, DNI, CUIT o dirección de propiedad.
- **KPIs y Tablas Enfrentadas:** *Saldo Vencido al Día*, *Saldo al Fin de Mes*, *Próximos Cupones a Vencer*, filtro por período y comparación entre *Tabla A: Comprobantes Devengados* y *Tabla B: Recibos y Pagos Acreditados*, con botones **Imprimir CC** y **Descargar resumen**.

### 📝 Alta Directa de Contratos: Presenciales (con PDF) o Digitales (`/admin/contratos`)
- **Asistente Nuevo Contrato:** accesible desde `+ Nuevo -> Contrato`, `/admin`, `/admin/contratos`, `/admin/propiedades`, `/admin/usuarios` (*"Crear Contrato"*) y `/admin/clientes/resumen`.
- **Auto-selección & Vinculación Automática:** si el dueño elegido posee una propiedad disponible la preselecciona con su canon; si la propiedad no tenía dueño, los vincula al crear el contrato.
- **Modalidad Dual de Firma:** *Firma Presencial* (contrato activo en el acto + subida opcional de PDF firmado hasta 10 MB) o *Firma Digital* (`pending_signature` con reserva de unidad y envío de notificaciones).

### 🏦 Caja, Cobro Multi-Concepto con WhatsApp y Arqueo por Billetes (`/admin/caja`)
- **Multi-Moneda & Cheques:** tabs de *Caja Diaria* y *Cheques en Cartera*, alternancia ARS / U$S y botón **Exportar CSV** para contaduría.
- **Cobrar Alquiler:** calcula automáticamente días e importe de mora, consulta servicios reales cargados para la unidad (TGI, Aguas, API), aplica retenciones (*Ganancias, IIBB, SUSS*), admite medios de pago mixtos y envía el recibo por Email y **WhatsApp** en 1 clic.
- **Cierre de Caja por Denominación:** tabla contable canónica y planilla física de conteo billete por billete en ARS (`$20.000` a `$100`) o U$S (`100` a `10`).

### 📖 Cuentas Corrientes, Cargos Manuales e Intereses (`/admin/cuenta-corriente`)
- **Selector Inquilino / Propietario:** pestañas *TODOS*, *DEVENGADOS A COBRAR (DÉBITOS)* y *ACREDITADOS Y A PAGAR (CRÉDITOS)*.
- **Acciones Directas:** botones **`+ Cargo Manual`**, **`% Aplicar Interés`** y descarga PDF con numeración correlativa `REC-AAAAMM-XXXX`.

### 💵 Liquidaciones a Propietarios (`/admin/liquidaciones`)
- **Rendición Mensual Transparente:** desglose de alquiler bruto (+) menos comisión Trebond (-) menos reparaciones y retenciones (-) = neto bancario con comprobante PDF para el propietario.

### 🧾 Facturación Electrónica ARCA / AFIP Oficial (CAE & QR) (`/admin/facturacion`)
- **Doble Modo de Emisión:** *Asociar a Pago Validado* o *Emisión Manual Directa* (Facturas A, B y C, validando CUIT de 11 dígitos en Factura A).
- **CAE y QR Reglamentarios:** validación real del estado de certificados en *Configuración AFIP*, asignación de CAE de 14 dígitos, QR RG 5003 y descarga en PDF.

### 💡 Control Mensual de Servicios, Impuestos y Bonificaciones (`/admin/servicios-inquilinos`)
- **Seguimiento por Unidad:** fiscalización mensual de TGI, Aguas, API, luz, gas y expensas conectada con el modal de cobro en Caja.
- **Bonificaciones (`/admin/bonificaciones`):** control de racha de meses consecutivos cumplidos y cálculo de descuentos.

### 📊 CRM Comercial y Pipeline Kanban de 8 Etapas (`/admin/crm`)
- **Pipeline Visual & Analítica:** seguimiento desde *Nuevo Lead* hasta *Cerrado Ganado / Perdido*, historial de interacciones y tablero de métricas de conversión en `/admin/crm/analytics`.

### 🌐 Catálogo Dual (Venta U$S / Alquiler ARS) & Sindicación Multi-Portal (`/admin/propiedades`)
- **Operación Dual y Expensas:** publicación diferenciada de propiedades en *Alquiler* (ARS/USD, con detalle de expensas incluidas o aparte) y *Venta* (USD), con sincronización hacia **ZonaProp** y **Argenprop**.

### 🤳 Firma Digital Segura con Biometría Facial, OTP y Sello SHA-256 (`SafeSign`)
- **4 Pasos Verificados:** (1) Términos y visualización de PDF adjunto, (2) OTP de 6 dígitos con vigencia de 10 min y recuperación in-app, (3) Captura biométrica dual obligatoria (selfie en vivo con control de luminancia + frente de DNI, con fallback de subida de archivo), (4) Validación AWS Rekognition (umbral configurable, 90% por defecto) y certificado con **sello criptográfico SHA-256** e idempotencia por parte firmante.

### 📱 Portales de Inquilino y Propietario Mobile-First
- **Navegación Táctil (Bottom Nav & Drawer):** acceso directo en celulares a inicio, pagos, contratos, tickets de mantenimiento y descarga de comprobantes PDF.

---

## 4. Panel de Administración (Módulos Operativos)

Al iniciar sesión con una cuenta `admin`, el menú lateral otorga acceso a todos los módulos operativos:

1. **Dashboard & Métricas (`/admin`):** KPIs de cartera Particular/Comercial, alertas a 60 días y volumen proyectado.
2. **Resumen Cliente 360° (`/admin/clientes/resumen`):** Ficha integral con saldos, contratos, incidencias y doble tabla contable.
3. **Facturación Electrónica AFIP (`/admin/facturacion`):** Comprobantes A, B y C con CAE, QR RG 5003 y PDF oficial.
4. **Caja & Tesorería (`/admin/caja`):** Libro diario, cheques en cartera, cobro multi-concepto, CSV y arqueo por billetes.
5. **Cuentas Corrientes (`/admin/cuenta-corriente`):** Libro mayor Inquilino/Propietario, `+ Cargo Manual` y `% Aplicar Interés`.
6. **Liquidaciones a Propietarios (`/admin/liquidaciones`):** Rendición mensual con descuento de honorarios y gastos.
7. **CRM Inmobiliario (`/admin/crm` y `/admin/crm/analytics`):** Pipeline Kanban de prospectos y analítica comercial.
8. **Catálogo de Propiedades & Sindicación (`/admin/propiedades`):** Venta USD / Alquiler ARS y publicación en ZonaProp y Argenprop.
9. **Configuración de Agencia (`/admin/config-agencia`):** Comisiones, tasas de mora y umbral de confianza biométrica.
10. **Gestión de Usuarios (`/admin/usuarios`):** Alta y edición de roles (incluyendo nuevos Administradores) y acceso directo a *Crear Contrato*.
11. **Aprobación de Propiedades (`/admin/property-approvals`):** Moderación de publicaciones externas.
12. **Solicitudes de Alquiler (`/admin/solicitudes`):** Evaluación documental y conversión a Inquilino.
13. **Gestión de Visitas & Horarios (`/admin/turnos` y `/admin/turnos/config`):** Agenda de visitas y franjas horarias.
14. **Tasaciones (`/admin/tasaciones`):** Pedidos de cotización con contacto directo por WhatsApp.
15. **Contratos Activos (`/admin/contratos`):** Alta presencial/PDF o digital, visor dual y cobro directo.
16. **Indexación por Inflación (`/admin/indexacion`):** Simulador y ajuste por IPC/ICL sobre 1.901 registros históricos reales.
17. **Depósitos en Garantía (`/admin/depositos`):** Custodia en ARS/USD y actas de restitución.
18. **Gestión de Pagos (`/admin/pagos`):** Validación de transferencias y comprobantes bancarios.
19. **Control de Expensas (`/admin/gastos`):** Gastos operativos y expensas imputables en ARS/USD.
20. **Control de Servicios (`/admin/servicios-inquilinos`):** Boletas de TGI, Aguas, API, luz, gas y expensas por unidad.
21. **Bonificaciones (`/admin/bonificaciones`):** Seguimiento de cumplimiento y descuentos por pronto pago.
22. **Tickets de Mantenimiento (`/admin/mantenimiento`):** Reclamos con presupuestos en ARS/USD y asignación de técnicos.
23. **Gestión de Proveedores (`/admin/proveedores`):** Directorio de gremios (plomería, electricidad, gas).
24. **Reportes de Vacancia (`/admin/reportes`):** Análisis de ocupación y rendimiento.

---

## 5. Guía de Uso: Portal del Inquilino y Postulantes

1. **Exploración:** Ingrese a `/propiedades` o al mapa panorámico `/mapa`.
2. **Visor de Fotos & GPS:** Galería HD a pantalla completa y botón `📍 Ver en Google Maps`.
3. **Postulación Digital:** Suba DNI frontal y dorso, últimos 3 recibos de sueldo y comprobante de garantía.
4. **Firma Biométrica SafeSign:** En `/portal/contratos` descargue el PDF si fue adjuntado, valide su código OTP, capture selfie + DNI y obtenga su certificado SHA-256.
5. **Pago de Alquiler y Cuenta Corriente:** En `/portal/pagos` y `/portal/cuenta-corriente` consulte su saldo, informe transferencias y descargue recibos y facturas con CAE.
6. **Tickets de Arreglos:** En `/portal/mantenimiento/nuevo` reporte averías con fotografías del daño.
7. **Perfil:** Gestione sus datos personales desde `/portal/perfil`.

---

## 6. Guía de Uso: Portal del Propietario

1. **Mis Inmuebles:** Monitoree ocupación, inquilino actual y canon locativo en `/dashboard/owner`.
2. **Firma de Alquileres:** Valide contratos digitales mediante OTP y biometría o descargue el PDF del contrato presencial.
3. **Liquidaciones Mensuales:** Consulte el detalle del alquiler cobrado menos comisiones y gastos, y descargue el comprobante PDF neto.
4. **Mantenimiento Aprobado:** Supervise las reparaciones efectuadas sobre sus inmuebles.

---

## 7. Mapa Interactivo & Integración GPS Google Maps

- **Vista Panorama `/mapa`:** Mapa interactivo de pantalla completa con todas las propiedades de la inmobiliaria.
- **Sincronización Panel-Mapa:** Al tocar cualquier propiedad en el listado, el mapa centra de inmediato las coordenadas GPS.
- **Botón `📍 Ver en Google Maps`:** Abre la ubicación exacta en Google Maps para navegación o Street View.
