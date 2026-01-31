# PROV - Plataforma B2B de Comercio Mayorista

Bienvenido a la documentación funcional de **PROV**, una plataforma que conecta distribuidoras mayoristas con comercios minoristas.

## ¿Qué es PROV?

PROV es un ecosistema digital B2B que facilita las transacciones comerciales entre:

- **Distribuidoras/Mayoristas** (Vendedores): Empresas que venden productos al por mayor
- **Comercios/Minoristas** (Compradores): Negocios como minimarkets, almacenes, restaurantes que compran para revender o consumir

## Los Tres Portales

PROV está compuesto por tres portales web, cada uno diseñado para un tipo de usuario específico:

```
┌─────────────────────────────────────────────────────────────────────┐
│                         PLATAFORMA PROV                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │             │    │             │    │             │             │
│  │    ADMIN    │    │  VENDEDOR   │    │  COMPRADOR  │             │
│  │             │    │             │    │             │             │
│  │ Gestiona la │    │  Gestiona   │    │   Compra    │             │
│  │ plataforma  │    │  su negocio │    │  productos  │             │
│  │             │    │  mayorista  │    │  mayoristas │             │
│  └─────────────┘    └─────────────┘    └─────────────┘             │
│        │                  │                  │                      │
│        └──────────────────┴──────────────────┘                      │
│                           │                                          │
│                    Base de Datos                                     │
│                       Central                                        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 1. Portal del Administrador

**¿Para quién es?** Equipo interno de PROV que gestiona la plataforma.

**¿Qué permite hacer?**
- Supervisar métricas globales de la plataforma
- Aprobar y gestionar distribuidoras (vendors)
- Administrar comercios (buyers)
- Monitorear todos los pedidos
- Generar reportes de negocio
- Configurar parámetros del sistema

📖 [Ver documentación completa del Portal del Administrador](Portal-del-Administrador)

---

### 2. Portal del Vendedor

**¿Para quién es?** Distribuidoras mayoristas que venden sus productos a través de PROV.

**¿Qué permite hacer?**
- Ver dashboard con métricas de ventas
- Gestionar catálogo de productos
- Administrar pedidos y su estado
- Gestionar cartera de clientes
- Configurar listas de precios y descuentos
- Administrar usuarios del equipo

📖 [Ver documentación completa del Portal del Vendedor](Portal-del-Vendedor)

---

### 3. Portal del Comprador

**¿Para quién es?** Comercios minoristas que compran productos al por mayor.

**¿Qué permite hacer?**
- Descubrir y vincularse con proveedores
- Explorar catálogos de productos
- Realizar pedidos con carrito de compras
- Seguir el estado de sus pedidos
- Gestionar su cuenta y preferencias

📖 [Ver documentación completa del Portal del Comprador](Portal-del-Comprador)

---

## ¿Cómo se Conectan los Usuarios?

El flujo típico de conexión entre vendedores y compradores:

```
┌─────────────┐                              ┌─────────────┐
│  VENDEDOR   │                              │  COMPRADOR  │
│(Distribuid.)│                              │  (Comercio) │
└──────┬──────┘                              └──────┬──────┘
       │                                            │
       │ 1. Genera código                           │
       │    de acceso                               │
       ▼                                            │
  ┌─────────┐                                       │
  │ CÓDIGO  │◄──────────────────────────────────────┤
  │XXXX-XXXX│   2. Comprador ingresa               │
  └─────────┘      el código                        │
       │                                            │
       │ 3. Se crea vínculo                         │
       │    Comprador-Vendedor                      │
       ▼                                            ▼
┌─────────────────────────────────────────────────────┐
│                                                     │
│   El comprador ahora puede ver el catálogo          │
│   del vendedor y realizar pedidos                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## Flujos de Proceso

Para entender mejor cómo funcionan los procesos principales de la plataforma:

📖 [Ver Flujos y Procesos](Flujos-y-Procesos)

---

## Índice de Contenidos

| Página | Descripción |
|--------|-------------|
| [Portal del Administrador](Portal-del-Administrador) | Gestión de la plataforma PROV |
| [Portal del Vendedor](Portal-del-Vendedor) | Operación de distribuidoras mayoristas |
| [Portal del Comprador](Portal-del-Comprador) | Compras para comercios minoristas |
| [Flujos y Procesos](Flujos-y-Procesos) | Diagramas de los procesos principales |

---

## Contexto de Negocio

| Aspecto | Valor |
|---------|-------|
| País | Chile |
| Moneda | CLP (Peso Chileno) |
| IVA | 19% |
| Formato RUT | XX.XXX.XXX-X |
| Idioma | Español |
