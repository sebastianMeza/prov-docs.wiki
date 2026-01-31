# Portal del Administrador

El Portal del Administrador es la herramienta de gestión interna de PROV. Permite al equipo de administración supervisar, controlar y configurar todos los aspectos de la plataforma.

## Acceso

- **URL**: https://prov-admin-26632763000.us-central1.run.app
- **Usuarios**: Solo personal autorizado de PROV
- **Autenticación**: Email y contraseña

---

## Roles de Administrador

El sistema cuenta con 4 niveles de acceso:

| Rol | Descripción | Nivel de Acceso |
|-----|-------------|-----------------|
| **Super Admin** | Control total de la plataforma | Todo |
| **Admin** | Gestión operativa completa | Alto |
| **Operador** | Tareas operativas diarias | Medio |
| **Visualizador** | Solo consulta de información | Solo lectura |

Cada rol puede tener permisos específicos por módulo (sin acceso / lectura / lectura y escritura).

---

## Módulos del Portal

### 1. Dashboard

El panel principal muestra un resumen ejecutivo de la plataforma.

**Métricas principales:**

| Métrica | Descripción |
|---------|-------------|
| Vendedores | Total registrados, activos y pendientes de aprobación |
| Compradores | Total registrados, activos y verificados |
| Pedidos | Total histórico, pedidos del día, ingresos del mes |
| Productos | Total de productos y productos activos |

**Secciones adicionales:**
- Panel de **Vendedores Recientes**: Últimas distribuidoras registradas
- Panel de **Pedidos Recientes**: Últimas transacciones en la plataforma

---

### 2. Vendedores

Gestión completa de las distribuidoras registradas en PROV.

#### Listado de Vendedores

Tabla con información de cada distribuidora:
- Nombre de empresa
- Email de contacto
- Estado (Activo, Pendiente, Suspendido, Inactivo)
- Tier (Basic, Premium, Enterprise)
- Si está verificado
- Fecha de registro

#### Filtros disponibles
- Búsqueda por nombre o email
- Filtro por estado

#### Acciones

| Acción | Descripción |
|--------|-------------|
| **Ver detalles** | Información completa del vendedor |
| **Aprobar** | Cambiar estado de Pendiente a Activo |
| **Cambiar estado** | Activar, suspender o desactivar |
| **Crear vendedor** | Registrar nueva distribuidora |

#### Crear Nuevo Vendedor

Al crear un vendedor se requiere:

**Datos de la empresa:**
- Nombre comercial (razón social)
- Nombre de fantasía
- RUT/Identificador fiscal
- Email
- Teléfono
- País
- Moneda preferida

**Datos del administrador del vendedor:**
- Nombre y apellido
- Email
- Contraseña inicial
- Teléfono (opcional)

> Al crear un vendedor, automáticamente se crea un usuario administrador para esa distribuidora.

---

### 3. Compradores

Gestión de los comercios registrados en la plataforma.

#### Listado de Compradores

Tabla con información de cada comercio:
- Nombre de empresa
- Persona de contacto
- Email
- Estado
- Si está verificado
- Cantidad de proveedores vinculados
- Cantidad de pedidos realizados

#### Filtros disponibles
- Búsqueda por nombre, empresa o email

#### Acciones

| Acción | Descripción |
|--------|-------------|
| **Ver detalles** | Información completa del comprador |
| **Verificar** | Marcar como verificado |
| **Cambiar estado** | Activar o suspender |
| **Crear comprador** | Registrar nuevo comercio |

#### Crear Nuevo Comprador

Datos requeridos:
- Nombre de empresa
- Nombre comercial (opcional)
- RUT
- Categoría de negocio (Minimarket, Almacén, Restaurante, etc.)
- Nombre del contacto
- Email y teléfono
- Contraseña inicial
- País

---

### 4. Pedidos

Monitoreo de todas las transacciones de la plataforma.

#### Listado de Pedidos

| Columna | Descripción |
|---------|-------------|
| Nº Pedido | Identificador único |
| Comprador | Nombre del comercio |
| Vendedor | Nombre de la distribuidora |
| Estado | Estado actual del pedido |
| Items | Cantidad de productos |
| Total | Monto total en CLP |
| Fecha | Fecha de creación |

#### Estados de Pedido

| Estado | Color | Descripción |
|--------|-------|-------------|
| Pendiente | Amarillo | Esperando confirmación del vendedor |
| Confirmado | Azul | Aceptado por el vendedor |
| Preparando | Azul | En proceso de preparación |
| Enviado | Verde | En camino al comprador |
| Entregado | Verde | Recibido por el comprador |
| Cancelado | Rojo | Pedido cancelado |

#### Filtros disponibles
- Por estado del pedido

---

### 5. Reportes

Generación de informes de negocio.

#### Reportes disponibles

| Reporte | Descripción |
|---------|-------------|
| Resumen de Ventas | Ventas totales por período |
| Vendors más Activos | Ranking de distribuidoras por volumen |
| Buyers más Frecuentes | Compradores con más pedidos |
| Productos Populares | Productos más vendidos |
| Análisis de Conversión | Tasa de conversión carrito → pedido |
| Retención de Usuarios | Métricas de fidelización |

Cada reporte puede:
- Generarse para visualización
- Descargarse para análisis externo

---

### 6. Configuración

Centro de configuración de la plataforma.

#### 6.1 Usuarios Admin

Gestión del equipo de administración de PROV.

**Funciones:**
- Ver listado de administradores
- Crear nuevos usuarios admin
- Asignar roles y permisos por módulo
- Activar/desactivar usuarios
- Cambiar contraseñas

**Al crear un usuario admin:**
1. Ingresar email, nombre y contraseña
2. Seleccionar rol (Super Admin, Admin, Operador, Visualizador)
3. Configurar permisos específicos por módulo

#### 6.2 Configuración General

| Parámetro | Descripción |
|-----------|-------------|
| Nombre de la plataforma | Nombre mostrado en el sistema |
| Email de soporte | Email para contacto de usuarios |
| Moneda por defecto | CLP o USD |

#### 6.3 Seguridad

| Opción | Descripción |
|--------|-------------|
| Verificación de email | Requerir verificación para nuevos usuarios |
| Autenticación de dos factores | 2FA para administradores |
| Tiempo de sesión | Minutos antes de expirar la sesión |

#### 6.4 Notificaciones

Configurar alertas por email para:
- Nuevos registros de vendedores
- Nuevos registros de compradores
- Resumen diario de actividad
- Alertas de errores del sistema

#### 6.5 Integraciones

Estado de conexión con servicios externos:
- Transbank (pagos)
- SendGrid (emails)
- Google Analytics
- Slack (notificaciones)

---

## Navegación

El portal cuenta con:

- **Menú lateral**: Acceso a todos los módulos (filtrado según permisos del usuario)
- **Header**: Información del usuario actual
- **Breadcrumbs**: Ubicación actual en el sistema

---

## Resumen de Permisos por Módulo

| Módulo | Super Admin | Admin | Operador | Visualizador |
|--------|-------------|-------|----------|--------------|
| Dashboard | ✅ Completo | ✅ Completo | ✅ Lectura | ✅ Lectura |
| Vendedores | ✅ Completo | ✅ Completo | ✅ Lectura | ✅ Lectura |
| Compradores | ✅ Completo | ✅ Completo | ✅ Lectura | ✅ Lectura |
| Pedidos | ✅ Completo | ✅ Lectura | ✅ Lectura | ✅ Lectura |
| Reportes | ✅ Completo | ✅ Completo | ✅ Lectura | ✅ Lectura |
| Configuración | ✅ Completo | ✅ Parcial | ❌ | ❌ |

---

[← Volver al Inicio](Home)
