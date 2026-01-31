# Portal del Comprador

El Portal del Comprador es la aplicación para comercios minoristas que desean abastecerse de productos mayoristas. Permite descubrir proveedores, explorar catálogos, realizar pedidos y gestionar las compras del negocio.

## Acceso

- **URL**: https://prov-comprador-26632763000.us-central1.run.app
- **Usuarios**: Comercios y negocios minoristas
- **Registro**: Abierto para cualquier comercio
- **PWA**: Puede instalarse como aplicación en celular o computador

---

## Primeros Pasos

### Registro de Nuevo Comercio

Para usar PROV, primero debe registrar su comercio:

1. Ingresar a la plataforma
2. Seleccionar "Crear cuenta"
3. Completar los datos:
   - Nombre del comercio
   - RUT de la empresa
   - Email de contacto
   - Teléfono
   - Contraseña segura

**Requisitos de contraseña:**
- Mínimo 8 caracteres
- Al menos una letra mayúscula
- Al menos una letra minúscula
- Al menos un número
- Al menos un carácter especial (@$!%*?&._-)

4. Se enviará un código de verificación
5. Verificar el email con el código recibido
6. ¡Listo! Ya puede comenzar a usar PROV

### Vincular un Proveedor

Para ver productos y comprar, debe vincularse con al menos un proveedor:

1. El proveedor le entregará un **código de acceso** (formato: XXXX-XXXX)
2. En PROV, seleccione "Agregar Proveedor"
3. Ingrese el RUT de su empresa y el código de acceso
4. Al validarse, el proveedor quedará vinculado a su cuenta
5. Ahora puede ver su catálogo y realizar pedidos

---

## Secciones del Portal

### 1. Tiendas (Mis Proveedores)

Vista principal con todos los proveedores vinculados a su cuenta.

#### Información de Cada Tienda

| Elemento | Descripción |
|----------|-------------|
| Imagen | Foto de portada del proveedor |
| Nombre | Nombre comercial |
| Rubro | Tipo de productos que vende |
| Verificado | Badge si el proveedor está verificado por PROV |
| Tier | Nivel del proveedor (ORO o BASIC) |
| Rating | Calificación promedio de otros compradores |

#### Funcionalidades

- **Buscar**: Por nombre, ubicación o rubro
- **Reordenar**: Mantener presionada una tienda para moverla
- **Eliminar**: Mantener presionada para ver opción de quitar
- **Agregar**: Vincular nuevo proveedor con código

---

### 2. Detalle de Tienda

Al entrar a una tienda, accede a toda su información y catálogo.

#### Pestañas Disponibles

**📦 Catálogo**
- Ofertas destacadas (proveedores ORO)
- Banners promocionales
- Categorías de productos con imágenes
- Búsqueda de productos

**🏢 Perfil**
- Descripción del proveedor
- Años de trayectoria
- Calificación y reputación
- Contacto (WhatsApp, Email)
- Ubicación comercial
- Información de logística y despacho
- Tiempos de entrega

**⭐ Reseñas**
- Calificación promedio (1-5 estrellas)
- Métricas de satisfacción:
  - Calidad de productos
  - Rapidez de despacho
  - Atención al cliente
- Comentarios de otros comercios verificados

**📄 Certificaciones**
- Documentos legales del proveedor
- Certificaciones de calidad
- Licencias sanitarias
- Descarga de documentos

**🎬 Videos**
- Videos educativos del proveedor
- Tutoriales de productos
- Recorridos de instalaciones

---

### 3. Explorar Categoría

Al seleccionar una categoría, ve los productos disponibles.

#### Vista de Productos

Cada producto muestra:
- Imagen
- Nombre
- SKU (código)
- Cantidad mínima de compra
- Precio neto

#### Funcionalidades

| Función | Descripción |
|---------|-------------|
| Ordenar | Por relevancia, popularidad o precio |
| Buscar | Por nombre o código de producto |
| Agregar | Botones +/- para agregar al carrito |

> Los productos se agregan respetando la cantidad mínima establecida por el proveedor.

---

### 4. Carrito de Compras

Resumen de los productos seleccionados para comprar.

#### Organización

El carrito agrupa los productos **por proveedor**. Cada proveedor genera un pedido separado.

#### Información Mostrada

**Por cada proveedor:**
- Logo y nombre
- Cantidad de productos
- Lista de productos con:
  - Nombre y SKU
  - Precio unitario
  - Cantidad seleccionada
  - Subtotal

**Totales:**
- Subtotal neto
- IVA (19%)
- Total a pagar

#### Acciones

| Acción | Descripción |
|--------|-------------|
| Ajustar cantidad | Botones +/- en cada producto |
| Vaciar carrito | Eliminar todos los productos de un proveedor |
| Confirmar pedido | Enviar el pedido al proveedor |

---

### 5. Confirmar Pedido

Después de confirmar, verá la pantalla de éxito con:

- Número de orden generado
- Información del pedido
- Opciones para:
  - Ver mis pedidos
  - Seguir comprando

---

### 6. Mis Pedidos

Historial de todos los pedidos realizados.

#### Vista de Pedidos

| Columna | Descripción |
|---------|-------------|
| ID | Número de orden |
| Proveedor | Nombre de la tienda |
| Estado | Estado actual del pedido |
| Fecha | Cuándo se realizó |
| Total | Monto total |
| Items | Cantidad de productos |

#### Estados de Pedido

| Estado | Color | Significado |
|--------|-------|-------------|
| Pendiente | Rojo | Esperando confirmación |
| En Proceso | Amarillo | El proveedor lo está preparando |
| Entregado | Verde | Ya lo recibió |
| Cancelado | Gris | Pedido cancelado |

#### Detalle de Pedido

Al seleccionar un pedido, ve:
- Información de la tienda
- Fecha del pedido
- Lista de productos (nombre, SKU, cantidad, precio)
- Desglose de totales
- Opción de contactar soporte si hay problemas

---

### 7. Ajustes

Configuración de la cuenta del comercio.

#### Secciones

**Cuenta y Perfil**
- **Mis Datos**: Ver información del comercio
- **Cambiar Contraseña**: Actualizar credenciales
- **Notificaciones**: Preferencias de alertas

**Soporte**
- **Ayuda y Soporte**: Centro de ayuda
- **Términos y Condiciones**: Información legal

#### Mis Datos

Información visible:
- Nombre del comercio
- Estado de verificación
- Razón social
- RUT
- Rubro principal
- Email y teléfono

Opción para editar el perfil.

#### Notificaciones

Configurar alertas para:
- Estado de pedidos
- Nuevos productos
- Ofertas especiales

#### Ayuda y Soporte

| Canal | Disponibilidad |
|-------|----------------|
| WhatsApp | Directo al equipo de soporte |
| Email | soporte@prov.cl |

**Horarios de atención:**
- Lunes a Viernes: 08:30 - 18:30
- Sábados: 09:00 - 13:00

También incluye:
- Tutoriales en video
- Preguntas frecuentes

---

## Navegación Principal

El portal tiene 5 secciones principales accesibles desde la barra inferior (móvil) o menú lateral (escritorio):

| Icono | Sección | Función |
|-------|---------|---------|
| 🏪 | Tiendas | Ver proveedores vinculados |
| 📋 | Catálogo | Ir al último proveedor visitado |
| 🛒 | Carrito | Ver productos a comprar |
| 📦 | Pedidos | Historial de compras |
| ⚙️ | Ajustes | Configuración de cuenta |

El carrito muestra un indicador con la cantidad de productos agregados.

---

## Flujo Típico de Compra

```
┌─────────────┐
│   TIENDAS   │  Seleccionar proveedor
└──────┬──────┘
       ▼
┌─────────────┐
│  CATÁLOGO   │  Explorar categorías
└──────┬──────┘
       ▼
┌─────────────┐
│  PRODUCTOS  │  Agregar al carrito
└──────┬──────┘
       ▼
┌─────────────┐
│   CARRITO   │  Revisar y ajustar
└──────┬──────┘
       ▼
┌─────────────┐
│  CONFIRMAR  │  Enviar pedido
└──────┬──────┘
       ▼
┌─────────────┐
│   PEDIDOS   │  Seguir estado
└─────────────┘
```

---

## Tipos de Proveedores

### Proveedor ORO

- Badge dorado visible
- Acceso a ofertas destacadas
- Mayor visibilidad en la plataforma
- Generalmente mejor calificado

### Proveedor BASIC

- Funcionalidad completa
- Sin ofertas destacadas
- Misma calidad de servicio

---

## Instalación como Aplicación (PWA)

El portal puede instalarse como aplicación:

1. Abrir el portal en el navegador del celular
2. Aparecerá opción "Agregar a pantalla de inicio" o ícono de instalación
3. Confirmar
4. La app quedará en su pantalla de inicio

**Beneficios:**
- Acceso rápido con un toque
- Funciona offline (páginas visitadas)
- Notificaciones push
- Experiencia de app nativa

---

## Recuperar Contraseña

Si olvidó su contraseña:

1. En la pantalla de inicio, seleccione "Olvidaste tu contraseña"
2. Elija el método de recuperación (teléfono o email)
3. Ingrese su número o correo
4. Recibirá un código de verificación
5. Ingrese el código y cree una nueva contraseña

---

## Preguntas Frecuentes

**¿Cómo consigo un código de acceso?**
Los códigos de acceso los entregan directamente los proveedores. Contacte al vendedor de su interés para solicitar uno.

**¿Puedo vincularme con varios proveedores?**
Sí, puede vincular tantos proveedores como necesite. Cada uno aparecerá en su lista de tiendas.

**¿Los pedidos de diferentes proveedores se juntan?**
No, cada proveedor genera un pedido separado con su propio despacho.

**¿Hay monto mínimo de compra?**
Depende de cada proveedor. Algunos productos tienen cantidad mínima de pedido (MOQ).

---

[← Volver al Inicio](Home)
