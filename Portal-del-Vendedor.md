# Portal del Vendedor

El Portal del Vendedor es la herramienta de gestión para distribuidoras mayoristas. Permite administrar productos, pedidos, clientes y todo lo necesario para operar el negocio B2B.

## Acceso

- **URL**: https://prov-vendedor-26632763000.us-central1.run.app
- **Usuarios**: Personal de la distribuidora
- **Autenticación**: Email y contraseña
- **PWA**: Puede instalarse como aplicación en celular o computador

---

## Roles de Usuario

Cada distribuidora puede tener múltiples usuarios con diferentes niveles de acceso:

| Rol | Descripción | Acceso Principal |
|-----|-------------|------------------|
| **Administrador** | Control total del negocio | Todo |
| **Jefe de Ventas** | Supervisión comercial | Ventas, clientes, precios |
| **Vendedor** | Ejecución de ventas | Sus pedidos y clientes |
| **Bodega** | Gestión de inventario | Inventario y pedidos |

### Matriz de Acceso por Módulo

| Módulo | Admin | Jefe Ventas | Vendedor | Bodega |
|--------|-------|-------------|----------|--------|
| Dashboard | ✅ Todo | ✅ Todo | ✅ Solo sus datos | ❌ |
| Nuevo Pedido | ✅ | ✅ | ✅ | ❌ |
| Inventario | ✅ | ❌ | ❌ | ✅ |
| Pedidos | ✅ Todos | ✅ Todos | ✅ Solo suyos | ✅ Todos |
| Clientes | ✅ Editar | ✅ Editar | ✅ Solo ver | ❌ |
| Listas de Precios | ✅ | ✅ | ❌ | ❌ |
| Usuarios | ✅ | ❌ | ❌ | ❌ |
| Perfil Empresa | ✅ Editar | ✅ Ver | ✅ Ver | ✅ Ver |
| Configuración | ✅ Todo | ✅ Parcial | ✅ Personal | ✅ Personal |
| Soporte | ✅ | ✅ | ✅ | ✅ |

---

## Módulos del Portal

### 1. Dashboard

Panel de control con indicadores clave del negocio.

#### Métricas Principales (KPIs)

| Indicador | Descripción |
|-----------|-------------|
| Ventas | Monto total de ventas (o "Mis Ventas" para vendedores) |
| Pedidos | Cantidad de pedidos nuevos |
| Clientes Activos | Número de clientes en la cartera |
| Stock Bajo | Productos con alerta de inventario |

> **Nota**: Los vendedores solo ven sus propios números. Administradores y Jefes de Venta ven los totales.

#### Gráficos de Tendencias

- **Gráfico de barras**: Tendencia de ventas de los últimos 6 meses
- **Gráfico de líneas**: Volumen de pedidos en el tiempo

#### Paneles Adicionales

- Últimos pedidos con estado
- Clientes principales
- Alertas de stock bajo

---

### 2. Nuevo Pedido

Crear pedidos para clientes de la distribuidora.

#### Proceso de Creación

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  1. SELECCIONAR │────▶│  2. AGREGAR     │────▶│  3. CONFIRMAR   │
│     CLIENTE     │     │     PRODUCTOS   │     │     PEDIDO      │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**Paso 1: Seleccionar Cliente**
- Buscar por nombre, razón social o RUT
- Ver información del cliente (estado, lista de precios asignada)
- Consultar historial de compras

**Paso 2: Agregar Productos**
- Navegar el catálogo por categorías
- Buscar productos por nombre o SKU
- Ver precio (con descuento aplicado según lista del cliente)
- Agregar al carrito respetando cantidad mínima (MOQ)
- Ajustar cantidades

**Paso 3: Confirmar**
- Revisar resumen de productos
- Ver descuentos aplicados
- Cálculo automático de IVA (19%)
- Confirmar y crear pedido

> El pedido queda vinculado al vendedor que lo creó.

---

### 3. Inventario

Gestión del catálogo de productos de la distribuidora.

**Acceso**: Solo Administrador y Bodega

#### Vista del Catálogo

- Lista de todos los productos
- Organización por categorías (10 categorías principales)
- Indicadores visuales de stock bajo

#### Información de Cada Producto

| Campo | Descripción |
|-------|-------------|
| SKU | Código único del producto |
| Nombre | Nombre del producto |
| Marca | Marca comercial |
| Categoría | Categoría y subcategoría |
| Precio | Precio unitario |
| Stock | Cantidad disponible |
| MOQ | Cantidad mínima de pedido |
| Imagen | Foto del producto |

#### Acciones Disponibles

| Acción | Descripción |
|--------|-------------|
| Crear producto | Agregar nuevo producto al catálogo |
| Editar producto | Modificar información existente |
| Eliminar producto | Quitar del catálogo |
| Actualizar stock | Ajustar cantidad disponible |

#### Filtros y Búsqueda

- Búsqueda por nombre, SKU o marca
- Filtro por categoría
- Vista de productos con stock bajo

---

### 4. Pedidos

Gestión de todos los pedidos recibidos.

#### Vista de Pedidos

Tabla con información de cada pedido:
- ID del pedido
- Cliente (nombre del comercio)
- Fecha de creación
- Cantidad de productos
- Monto total
- Estado actual
- Vendedor asignado

> **Nota**: Los vendedores solo ven sus propios pedidos.

#### Estados de Pedido

| Estado | Color | Significado |
|--------|-------|-------------|
| Pendiente | Amarillo | Esperando ser procesado |
| En Preparación | Azul | En bodega preparándose |
| Enviado | Índigo | En camino al cliente |
| Entregado | Verde | Recibido por el cliente |
| Cancelado | Rojo | Pedido cancelado |

#### Filtros Disponibles

- Por estado
- Por vendedor (solo Admin/Jefe de Ventas)
- Por rango de fechas
- Búsqueda por cliente o ID

#### Acciones

- Ver detalle completo del pedido
- Exportar lista a CSV
- Generar PDF para impresión

---

### 5. Clientes

Gestión de la cartera de clientes de la distribuidora.

#### Vista de Clientes

Listado con información de cada comercio:
- Nombre y datos de contacto
- Razón social y RUT
- Estado del cliente
- Total gastado históricamente
- Fecha del último pedido
- Lista de precios asignada

#### Estados de Cliente

| Estado | Descripción |
|--------|-------------|
| VIP | Cliente prioritario |
| Activo | Cliente regular activo |
| Inactivo | Sin actividad reciente |
| Nuevo | Recientemente registrado |

#### Acciones Disponibles

| Acción | Admin | Jefe Ventas | Vendedor |
|--------|-------|-------------|----------|
| Ver información | ✅ | ✅ | ✅ |
| Ver historial de compras | ✅ | ✅ | ✅ |
| Cambiar lista de precios | ✅ | ✅ | ❌ |
| Editar condiciones comerciales | ✅ | ✅ | ❌ |

---

### 6. Listas de Precios

Configuración de estrategias de precios diferenciados.

**Acceso**: Solo Administrador y Jefe de Ventas

#### Listas Predefinidas

| Lista | Descuento | Uso típico |
|-------|-----------|------------|
| Base | 0% | Precio de lista sin descuento |
| Mayorista General | 10% | Clientes regulares |
| VIP Gold | 20% | Clientes frecuentes |
| Distribuidor Máster | 35% | Grandes volúmenes |

#### Funcionalidades

- Ver todas las listas de precios
- Crear nuevas listas personalizadas
- Editar porcentajes de descuento
- Ver impacto de precios en el catálogo
- Comparar precio original vs precio con descuento

#### Asignación a Clientes

Cada cliente tiene asignada una lista de precios. Cuando se crea un pedido para ese cliente, los descuentos se aplican automáticamente.

---

### 7. Usuarios

Administración del equipo de la distribuidora.

**Acceso**: Solo Administrador

#### Vista de Usuarios

Lista con:
- Nombre completo
- Email
- Rol asignado
- Estado (Activo/Inactivo)

#### Acciones

| Acción | Descripción |
|--------|-------------|
| Ver detalles | Información completa del usuario |
| Editar | Modificar nombre, email, estado |
| Cambiar rol | Asignar nuevo rol |
| Crear usuario | Agregar nuevo miembro al equipo |

#### Auditoría

Panel de registro de acciones del sistema:
- Quién realizó cada acción
- Qué tipo de acción (ventas, inventario, seguridad)
- Cuándo se realizó
- Resultado de la acción

---

### 8. Perfil de Empresa

Información pública de la distribuidora visible para compradores.

#### Secciones

**1. Documentación y Certificados**
- Certificaciones de calidad
- Licencias sanitarias
- Documentos legales

**2. Instalaciones**
- Tour visual de bodegas
- Infraestructura de distribución
- Capacidades operativas

**3. Experiencia del Comprador**
- Reseñas de clientes
- Calificaciones (1-5 estrellas)
- Respuestas a comentarios (solo Admin)

---

### 9. Configuración

Ajustes personales y de la empresa.

#### Pestaña General

**Perfil personal:**
- Nombre y email
- Avatar

**Información corporativa (solo Admin):**
- Nombre de empresa
- RUT
- Giro comercial
- Dirección
- Teléfono y email
- Logo

#### Pestaña Seguridad

Cambio de contraseña con requisitos:
- Mínimo 8 caracteres
- Al menos una mayúscula
- Al menos una minúscula
- Al menos un número
- Al menos un carácter especial

#### Pestaña Legal

- Términos y condiciones
- Políticas de privacidad

---

### 10. Soporte

Centro de ayuda para usuarios.

#### Canales de Contacto

| Canal | Contacto |
|-------|----------|
| WhatsApp | +56 9 1234 5678 |
| Email | soporte@prov.cl |
| Teléfono | 600 400 5000 |

#### Tutoriales en Video

Videos de capacitación sobre:
- Cómo crear pedidos
- Gestión de inventario
- Configuración de listas de precios
- Uso del dashboard
- Manejo de devoluciones
- Y más...

---

## Navegación

- **Menú lateral**: Muestra solo los módulos a los que el usuario tiene acceso
- **Información del usuario**: Nombre y rol visible en el menú
- **Responsive**: Funciona en computador, tablet y celular

---

## Instalación como Aplicación (PWA)

El portal puede instalarse como aplicación:

1. Abrir el portal en el navegador
2. Aparecerá opción "Instalar" o "Agregar a pantalla de inicio"
3. Confirmar instalación
4. La aplicación quedará disponible como app independiente

Beneficios:
- Acceso directo desde el escritorio o pantalla de inicio
- Funciona sin conexión (páginas visitadas)
- Experiencia similar a una app nativa

---

[← Volver al Inicio](Home)
