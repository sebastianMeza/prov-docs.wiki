# Flujos y Procesos

Esta página describe los procesos principales de la plataforma PROV y cómo interactúan los diferentes actores.

---

## 1. Alta de un Nuevo Vendedor (Distribuidora)

El proceso para que una distribuidora comience a operar en PROV.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ALTA DE NUEVO VENDEDOR                                  │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────┐           ┌─────────────┐           ┌─────────────┐
│   ADMIN     │           │   SISTEMA   │           │  VENDEDOR   │
│   PROV      │           │    PROV     │           │   (Nuevo)   │
└──────┬──────┘           └──────┬──────┘           └──────┬──────┘
       │                         │                         │
       │  1. Crear vendedor      │                         │
       │  (datos empresa +       │                         │
       │   usuario admin)        │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │                         │  2. Enviar credenciales │
       │                         │     por email           │
       │                         │────────────────────────▶│
       │                         │                         │
       │                         │                         │ 3. Primer login
       │                         │◀────────────────────────│
       │                         │                         │
       │                         │                         │ 4. Configurar
       │                         │                         │    catálogo
       │                         │                         │    y precios
       │                         │                         │
       │  5. Verificar           │                         │
       │     documentos          │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │                         │  6. Badge "Verificado"  │
       │                         │────────────────────────▶│
       │                         │                         │
       ▼                         ▼                         ▼
                    VENDEDOR OPERATIVO
```

### Pasos del Proceso

| Paso | Actor | Acción |
|------|-------|--------|
| 1 | Admin PROV | Crea el vendedor con datos de empresa y usuario administrador |
| 2 | Sistema | Envía email con credenciales de acceso |
| 3 | Vendedor | Realiza primer inicio de sesión |
| 4 | Vendedor | Configura catálogo, crea productos, define listas de precios |
| 5 | Admin PROV | Revisa documentación y verifica al vendedor |
| 6 | Sistema | Asigna badge de "Verificado" visible para compradores |

---

## 2. Registro de un Nuevo Comprador (Comercio)

El proceso para que un comercio se registre y comience a comprar.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      REGISTRO DE NUEVO COMPRADOR                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────┐           ┌─────────────┐           ┌─────────────┐
│  COMPRADOR  │           │   SISTEMA   │           │  VENDEDOR   │
│   (Nuevo)   │           │    PROV     │           │             │
└──────┬──────┘           └──────┬──────┘           └──────┬──────┘
       │                         │                         │
       │  1. Completar           │                         │
       │     registro            │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │  2. Código de           │                         │
       │     verificación        │                         │
       │◀────────────────────────│                         │
       │                         │                         │
       │  3. Verificar email     │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │         ┌───────────────┴───────────────┐         │
       │         │     CUENTA ACTIVA             │         │
       │         │     Puede iniciar sesión      │         │
       │         └───────────────┬───────────────┘         │
       │                         │                         │
       │                         │                         │  4. Entregar
       │                         │                         │     código de
       │◀ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │     acceso
       │    (fuera del sistema)  │                         │
       │                         │                         │
       │  5. Ingresar código     │                         │
       │     de acceso           │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │                         │  6. Crear vínculo       │
       │                         │────────────────────────▶│
       │                         │                         │
       │  7. Ver catálogo        │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       ▼                         ▼                         ▼
                COMPRADOR PUEDE REALIZAR PEDIDOS
```

### Pasos del Proceso

| Paso | Actor | Acción |
|------|-------|--------|
| 1 | Comprador | Completa formulario de registro (datos del comercio) |
| 2 | Sistema | Envía código de verificación por email |
| 3 | Comprador | Ingresa código para verificar su email |
| 4 | Vendedor | Entrega código de acceso al comprador (fuera del sistema) |
| 5 | Comprador | Ingresa el código en "Agregar Proveedor" |
| 6 | Sistema | Crea vínculo entre comprador y vendedor |
| 7 | Comprador | Ya puede ver catálogo y comprar |

---

## 3. Ciclo de Vida de un Pedido

El proceso completo desde que un comprador crea un pedido hasta su entrega.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CICLO DE VIDA DEL PEDIDO                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────┐           ┌─────────────┐           ┌─────────────┐
│  COMPRADOR  │           │   SISTEMA   │           │  VENDEDOR   │
└──────┬──────┘           └──────┬──────┘           └──────┬──────┘
       │                         │                         │
       │  1. Agregar productos   │                         │
       │     al carrito          │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │  2. Confirmar pedido    │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │                         │                         │
       │         ┌───────────────┴───────────────┐         │
       │         │      ESTADO: PENDIENTE        │         │
       │         └───────────────┬───────────────┘         │
       │                         │                         │
       │                         │  3. Notificación        │
       │                         │     nuevo pedido        │
       │                         │────────────────────────▶│
       │                         │                         │
       │                         │                         │  4. Revisar
       │                         │                         │     y confirmar
       │                         │◀────────────────────────│
       │                         │                         │
       │         ┌───────────────┴───────────────┐         │
       │         │     ESTADO: CONFIRMADO        │         │
       │         └───────────────┬───────────────┘         │
       │                         │                         │
       │  5. Notificación        │                         │
       │     confirmado          │                         │
       │◀────────────────────────│                         │
       │                         │                         │
       │                         │                         │  6. Preparar
       │                         │◀────────────────────────│     pedido
       │                         │                         │
       │         ┌───────────────┴───────────────┐         │
       │         │     ESTADO: PREPARANDO        │         │
       │         └───────────────┬───────────────┘         │
       │                         │                         │
       │                         │                         │  7. Despachar
       │                         │◀────────────────────────│
       │                         │                         │
       │         ┌───────────────┴───────────────┐         │
       │         │      ESTADO: ENVIADO          │         │
       │         └───────────────┬───────────────┘         │
       │                         │                         │
       │  8. Notificación        │                         │
       │     en camino           │                         │
       │◀────────────────────────│                         │
       │                         │                         │
       │                         │                         │
       │  9. Recibir pedido      │                         │
       │     (confirmar)         │                         │
       │────────────────────────▶│                         │
       │                         │                         │
       │         ┌───────────────┴───────────────┐         │
       │         │     ESTADO: ENTREGADO         │         │
       │         └───────────────────────────────┘         │
       │                         │                         │
       ▼                         ▼                         ▼
                        PEDIDO COMPLETADO
```

### Estados del Pedido

| Estado | Descripción | Quién lo cambia |
|--------|-------------|-----------------|
| **Pendiente** | Pedido creado, esperando respuesta del vendedor | Sistema (automático) |
| **Confirmado** | Vendedor aceptó el pedido | Vendedor |
| **Preparando** | Bodega está armando el pedido | Vendedor |
| **Enviado** | Pedido en camino al comprador | Vendedor |
| **Entregado** | Comprador recibió el pedido | Vendedor o Sistema |
| **Cancelado** | Pedido anulado | Vendedor o Comprador |

### Transiciones Válidas

```
PENDIENTE ──────▶ CONFIRMADO ──────▶ PREPARANDO ──────▶ ENVIADO ──────▶ ENTREGADO
    │                 │                   │                │
    │                 │                   │                │
    └────────────────┴───────────────────┴────────────────┘
                              │
                              ▼
                         CANCELADO
```

---

## 4. Sistema de Códigos de Acceso

Cómo funcionan los códigos de acceso para vincular compradores con vendedores.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SISTEMA DE CÓDIGOS DE ACCESO                            │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              VENDEDOR                                        │
│                                                                              │
│   ┌─────────────────┐                                                       │
│   │ Crear Código    │                                                       │
│   │ de Acceso       │                                                       │
│   │                 │                                                       │
│   │ Configurar:     │                                                       │
│   │ - Nombre        │                                                       │
│   │ - Catálogo      │         ┌──────────────┐                              │
│   │   (completo o   │────────▶│   CÓDIGO     │                              │
│   │    parcial)     │         │  XXXX-XXXX   │                              │
│   │ - Lista de      │         └──────┬───────┘                              │
│   │   precios       │                │                                       │
│   │ - Límite de     │                │                                       │
│   │   usos          │                │                                       │
│   │ - Fecha         │                │                                       │
│   │   expiración    │                │                                       │
│   └─────────────────┘                │                                       │
│                                      │                                       │
└──────────────────────────────────────┼───────────────────────────────────────┘
                                       │
                    Vendedor entrega   │
                    el código al       │
                    comprador          │
                    (por WhatsApp,     │
                    email, en persona) │
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              COMPRADOR                                       │
│                                                                              │
│   ┌─────────────────┐         ┌──────────────┐         ┌─────────────────┐  │
│   │ Ingresar        │────────▶│   VALIDAR    │────────▶│   VINCULACIÓN   │  │
│   │ Código          │         │   CÓDIGO     │         │   CREADA        │  │
│   │ XXXX-XXXX       │         │              │         │                 │  │
│   └─────────────────┘         └──────────────┘         └─────────────────┘  │
│                                      │                         │            │
│                                      │                         │            │
│                                      ▼                         ▼            │
│                               Si código               El comprador          │
│                               inválido o              ahora puede:          │
│                               expirado:               - Ver catálogo        │
│                               ERROR                   - Ver precios         │
│                                                         asignados           │
│                                                       - Hacer pedidos       │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Configuración del Código de Acceso

El vendedor puede configurar cada código con:

| Opción | Descripción |
|--------|-------------|
| **Nombre** | Identificador del código (ej: "Clientes Nuevos 2024") |
| **Catálogo** | Completo o solo categorías seleccionadas |
| **Lista de precios** | Qué lista de precios aplicar a quienes usen este código |
| **Límite de usos** | Cuántos compradores pueden usar este código |
| **Fecha de expiración** | Hasta cuándo es válido |

---

## 5. Listas de Precios y Descuentos

Cómo funcionan las listas de precios diferenciadas.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SISTEMA DE LISTAS DE PRECIOS                              │
└─────────────────────────────────────────────────────────────────────────────┘

                         CATÁLOGO BASE
                    ┌─────────────────────┐
                    │  Producto: Arroz    │
                    │  Precio Base: $1000 │
                    └──────────┬──────────┘
                               │
          ┌────────────────────┼────────────────────┐
          │                    │                    │
          ▼                    ▼                    ▼
   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
   │ Lista BASE   │    │ Lista VIP    │    │ Lista MÁSTER │
   │              │    │              │    │              │
   │ Descuento: 0%│    │Descuento: 20%│    │Descuento: 35%│
   │              │    │              │    │              │
   │ Precio: $1000│    │ Precio: $800 │    │ Precio: $650 │
   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘
          │                   │                   │
          ▼                   ▼                   ▼
   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
   │  Cliente A   │    │  Cliente B   │    │  Cliente C   │
   │  (Nuevo)     │    │  (Frecuente) │    │(Distribuidor)│
   └──────────────┘    └──────────────┘    └──────────────┘
```

### Cómo se Aplican los Precios

1. **Vendedor** crea listas de precios con diferentes descuentos
2. **Vendedor** asigna una lista a cada código de acceso
3. **Comprador** se vincula usando un código
4. **Sistema** aplica automáticamente el descuento cuando el comprador ve productos o hace pedidos

---

## 6. Roles y Permisos en el Portal del Vendedor

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ESTRUCTURA DE ROLES - VENDEDOR                            │
└─────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────┐
                              │  ADMINISTRADOR  │
                              │                 │
                              │  Acceso total   │
                              │  Crea usuarios  │
                              │  Config empresa │
                              └────────┬────────┘
                                       │
              ┌────────────────────────┼────────────────────────┐
              │                        │                        │
              ▼                        ▼                        ▼
     ┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
     │ JEFE DE VENTAS  │      │    VENDEDOR     │      │     BODEGA      │
     │                 │      │                 │      │                 │
     │ - Dashboard     │      │ - Dashboard     │      │ - Inventario    │
     │ - Pedidos       │      │   (sus datos)   │      │ - Pedidos       │
     │ - Clientes      │      │ - Sus pedidos   │      │   (para         │
     │ - Listas precio │      │ - Clientes      │      │    preparar)    │
     │ - Crear pedidos │      │   (solo ver)    │      │                 │
     │                 │      │ - Crear pedidos │      │                 │
     └─────────────────┘      └─────────────────┘      └─────────────────┘
```

---

## Glosario de Términos

| Término | Definición |
|---------|------------|
| **Vendedor/Vendor** | Distribuidora mayorista que vende productos |
| **Comprador/Buyer** | Comercio minorista que compra productos |
| **Código de Acceso** | Código XXXX-XXXX que vincula comprador con vendedor |
| **Lista de Precios** | Configuración de descuentos para un grupo de clientes |
| **MOQ** | Cantidad Mínima de Pedido (Minimum Order Quantity) |
| **Tier** | Nivel del vendedor (ORO, BASIC) |
| **PWA** | Aplicación web instalable (Progressive Web App) |

---

[← Volver al Inicio](Home)
