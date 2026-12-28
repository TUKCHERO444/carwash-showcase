<!-- Vitrina pública del sistema Carwash & Lubricentro. El código fuente es privado. -->

# Carwash & Lubricentro — POS y gestión operativa

**Sistema de punto de venta y gestión integral para lavaderos de autos y lubricentros**, pensado para la operación real de un negocio peruano: ventas, caja, inventario, compras, servicios, lavados, cambio de aceite, trabajadores, clientes, reportes y tienda pública con carrito.

> 🔒 **Este repositorio es una vitrina.** El código fuente es privado porque se trata de un sistema comercial desplegado para un cliente. Aquí están la descripción, capturas y enlaces; puedo mostrar el código y explicar decisiones técnicas en una revisión bajo solicitud.

**🌐 Demo pública:** [https://carwash.bonifarmachiclayo.com](https://carwash.bonifarmachiclayo.com)

### Cuenta de demostración

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@demo.local` | `Acceso#Lubricentro2026!` |

> La demo usa datos ficticios, marca genérica **Carwash Demo** y se reinicia automáticamente cada día. No cargues información real.

---

## Capturas

| Panel de control | Tienda pública |
|---|---|
| ![Panel de control](capturas/01-dashboard.png) | ![Tienda pública](capturas/02-tienda-publica.png) |

| Servicios y precios | Lavados pendientes |
|---|---|
| ![Servicios](capturas/03-servicios.png) | ![Lavados pendientes](capturas/04-lavados-pendientes.png) |

| Caja general | IA operativa (ETA y demanda) |
|---|---|
| ![Caja](capturas/05-caja.png) | ![IA operativa](capturas/06-ia-operativa.png) |

| Reportes | Vista móvil del panel |
|---|---|
| ![Reportes](capturas/07-reportes.png) | ![Móvil](capturas/08-movil.png) |

---

## ¿Qué resuelve?

Un lavadero/lubricentro suele operar con cuadernos, hojas de cálculo y mensajes de WhatsApp. Este sistema centraliza el ciclo completo del negocio:

- **Ventas y POS:** venta de servicios y productos, carrito, métodos de pago, ticket imprimible, devoluciones y anulaciones.
- **Caja:** apertura y cierre de sesiones, arqueo, egresos, historial y caja general.
- **Inventario y compras:** productos con stock por almacén, kardex, ajustes, proveedores, órdenes de compra y recepción.
- **Operación de servicios:** catálogo de servicios, tipos de vehículo, lavados pendientes, cambio de aceite, historial por vehículo y frecuencia del cliente.
- **Trabajadores:** asistencia con calendario, marcación, roles y permisos.
- **Clientes:** registro con autocompletado de **DNI** y **placa** vía `api.json.pe` (tolerante a fallos: si la API no responde, el formulario sigue funcionando).
- **Tienda pública:** página del negocio, catálogo, carrito, pedidos por **WhatsApp** y panel del cliente.
- **Auditoría y reportes:** trazabilidad de acciones críticas, reportes filtrables y exportaciones.
- **IA operativa:** ETA por atención, pronóstico de demanda a 7 días y recomendación de dotación de trabajadores; modelos propios (p. ej. regresión ridge con restricciones de signo) con error medido y visible, todo dentro de Laravel.

---

## Arquitectura

```mermaid
flowchart LR
  C[Cliente / personal] --> N[Nginx · HTTPS]
  N --> L["Laravel 12 · Blade + Vite"]
  L --> DB[(SQLite en dev/test · PostgreSQL en Docker)]
  L --> CL[Cloudinary · imágenes]
  L --> API[api.json.pe · DNI y placa]
  L --> WA[WhatsApp · pedidos]
  L --> A[Servicio de auditoría y reportes]
```

## Stack

- **Backend:** PHP 8.2 · Laravel 12 · API REST · servicios de dominio · Spatie Laravel Permission
- **Frontend:** Blade · Tailwind CSS 4 · Vite 7 · JavaScript modular · modo oscuro
- **Datos:** SQLite (desarrollo/pruebas) · PostgreSQL (opcional en Docker)
- **Integraciones:** Cloudinary · api.json.pe (DNI/placa) · WhatsApp
- **Calidad:** PHPUnit 11 · Vitest + fast-check (pruebas de propiedades) · Laravel Pint · Dockerfile + `start.sh`

## Decisiones técnicas destacables

- **Servicios y kardex append-only** para que cada movimiento de inventario sea auditable y reversible sin perder historial.
- **APIs externas opcionales:** las integraciones de DNI/placa y Cloudinary están desacopladas y degradan de forma controlada.
- **Cierre de caja y arqueo** con reglas de negocio para evitar ventas sin sesión de caja y congelar operaciones cuando corresponde.
- **Roles y permisos por módulo** (administrador, vendedor, etc.) con políticas de acceso consistentes en backend y UI.
- **Módulo de IA operativa** integrado en el propio Laravel (sin microservicios externos): ETA, pronóstico de demanda y dotación recomendada por día.
- **UX responsive** con auditorías de interfaz y manual de usuario con capturas.

## Evidencia de calidad

- **216 archivos de prueba PHPUnit** en el repositorio (suite ejecutable sin base de datos externa ni internet: APIs y Cloudinary simulados).
- **Pruebas de propiedades** en frontend con Vitest + fast-check.
- Documentación funcional y técnica en `docs/` (manual de usuario con más de 40 capturas, modelo entidad-relación, auditorías de UI, decisiones de features).
- Despliegue con **Docker** y guía para PostgreSQL.

## Mi rol

Diseño y desarrollo **full-stack**: análisis funcional, modelo de datos, backend Laravel, frontend Blade/Tailwind, integraciones, pruebas automatizadas, documentación y despliegue. Proyecto real desplegado para un negocio del rubro automotriz en Chiclayo, Perú.

---

### Sobre el código

El repositorio de código es **privado**. Si necesitas revisarlo para una entrevista o evaluación técnica, puedo:

1. Mostrarlo en una sesión guiada por videollamada.
2. Compartir un extracto representativo (servicios, reglas de negocio y pruebas).
3. Dar acceso temporal de solo lectura a través de una organización de GitHub.

📬 **Contacto:** [LinkedIn](https://www.linkedin.com/in/c%C3%A9sar-alonso-guerrero-ling%C3%A1n-a07a81458) · [fraxxo36@gmail.com](mailto:fraxxo36@gmail.com)
