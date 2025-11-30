# Endpoints Implementados - Historias de Usuario

## Módulo: Gestión de Usuarios

### Historia 1: Registro de usuario

**Endpoint:** `POST /api/auth/register`

**Descripción:** Permite al administrador registrar nuevos usuarios con sus credenciales y rol asignado.

**Criterios implementados:**
- ✅ Validación de campos requeridos: nombre, email, contraseña y rol
- ✅ Validación de email único (no previamente registrado)
- ✅ Contraseña almacenada de forma segura con hash (bcrypt)
- ✅ Confirmación visual del registro exitoso

**Request Body:**
```json
{
  "nombre": "Juan Pérez",
  "email": "juan@example.com",
  "password": "password123",
  "id_rol": 1
}
```

**Respuestas:**
- `201`: Usuario registrado exitosamente
- `409`: Email ya está registrado
- `400`: Datos inválidos
- `500`: Error en el servidor

---

### Historia 2: Autenticación segura

**Endpoint:** `POST /api/auth/login`

**Descripción:** Permite a los usuarios iniciar sesión con sus credenciales para acceder al sistema según su rol.

**Criterios implementados:**
- ✅ Solicita email y contraseña
- ✅ Valida autenticidad de credenciales
- ✅ Identifica el rol del usuario (administrador, cliente, auditor)
- ✅ Genera JWT para restringir acceso a funcionalidades no autorizadas

**Request Body:**
```json
{
  "email": "juan@example.com",
  "password": "password123"
}
```

**Respuestas:**
- `200`: Login exitoso con token JWT
- `401`: Credenciales inválidas
- `400`: Datos faltantes
- `500`: Error en el servidor

---

### Endpoints adicionales de Usuarios

**GET /api/usuario/profile** - Obtener perfil del usuario actual (requiere autenticación)

**GET /api/usuario** - Obtener todos los usuarios (requiere autenticación)

**GET /api/usuario/:id** - Obtener usuario por ID (requiere autenticación)

**PUT /api/usuario/:id** - Actualizar usuario (requiere autenticación)

**DELETE /api/usuario/:id** - Eliminar usuario (requiere autenticación)

---

## Módulo: Gestión de Celdas

### Historia 3: Registro y configuración de celda

**Endpoint:** `POST /api/celda`

**Descripción:** Permite al administrador registrar nuevas celdas con su tipo y estado.

**Criterios implementados:**
- ✅ Permite ingresar nombre de celda, tipo de vehículo y estado inicial
- ✅ Valida que el nombre de celda sea único
- ✅ Asigna correctamente el tipo de vehículo compatible
- ✅ Confirmación visual del registro exitoso

**Request Body:**
```json
{
  "nombre_celda": "A-101",
  "id_tipo_vehiculo": 1,
  "id_estado": 1
}
```

**Respuestas:**
- `201`: Celda registrada exitosamente
- `409`: El nombre de celda ya existe
- `400`: Datos inválidos
- `500`: Error en el servidor

---

### Historia 4: Actualización de estado de celda

**Endpoint:** `PATCH /api/celda/:id/estado`

**Descripción:** Permite al administrador modificar el estado de una celda (Libre, Ocupada, Mantenimiento).

**Criterios implementados:**
- ✅ Permite seleccionar una celda y cambiar su estado
- ✅ Validación para estados en mantenimiento
- ✅ El cambio de estado se refleja en tiempo real
- ✅ Se registra el cambio en logs (preparado para historial)

**Request Body:**
```json
{
  "id_estado": 2
}
```

**Estados disponibles:**
- `1`: Disponible
- `2`: Ocupada
- `3`: Mantenimiento

**Respuestas:**
- `200`: Estado actualizado exitosamente
- `404`: Celda no encontrada
- `400`: Estado inválido
- `500`: Error en el servidor

---

### Historia 5: Visualización de disponibilidad

**Endpoints implementados:**

#### 1. Listar todas las celdas con filtros
**Endpoint:** `GET /api/celda`

**Query Parameters:**
- `id_tipo_vehiculo` (opcional): Filtrar por tipo de vehículo
- `id_estado` (opcional): Filtrar por estado

**Ejemplo:** `GET /api/celda?id_tipo_vehiculo=1&id_estado=1`

**Criterios implementados:**
- ✅ Muestra listado de celdas con su estado actual
- ✅ Permite filtrar por tipo de vehículo y estado
- ✅ Información actualizada tras cada movimiento

---

#### 2. Consultar disponibilidad por tipo
**Endpoint:** `GET /api/celda/disponibilidad`

**Query Parameters:**
- `id_tipo_vehiculo` (requerido): Tipo de vehículo a consultar

**Ejemplo:** `GET /api/celda/disponibilidad?id_tipo_vehiculo=1`

**Respuesta:**
```json
{
  "id_tipo_vehiculo": 1,
  "celdas_disponibles": 15
}
```

---

#### 3. Exportar listado para auditoría
**Endpoint:** `GET /api/celda/exportar`

**Descripción:** Exporta el listado completo de celdas para fines de auditoría.

**Criterios implementados:**
- ✅ Exporta el listado completo con formato JSON
- ✅ Incluye fecha de exportación
- ✅ Cuenta total de celdas

**Respuesta:**
```json
{
  "fecha_exportacion": "2025-11-30T12:00:00.000Z",
  "total_celdas": 50,
  "celdas": [
    {
      "id": 1,
      "nombre": "A-101",
      "tipo_vehiculo": 1,
      "estado": 1
    }
  ]
}
```

---

### Endpoints adicionales de Celdas

**GET /api/celda/available** - Obtener solo celdas disponibles (requiere autenticación)

**GET /api/celda/:id** - Obtener celda por ID (requiere autenticación)

**PUT /api/celda/:id** - Actualizar celda completa (requiere autenticación)

**DELETE /api/celda/:id** - Eliminar celda (requiere autenticación)

---

## Seguridad y Autenticación

Todos los endpoints (excepto login y register) requieren autenticación mediante JWT:

**Header requerido:**
```
Authorization: Bearer <token>
```

El token se obtiene al hacer login exitosamente.

---

## Validaciones Implementadas

### Usuarios:
- Email único
- Email con formato válido
- Contraseña mínimo 6 caracteres
- Nombre no vacío
- Rol válido

### Celdas:
- Nombre de celda único
- Tipo de vehículo válido
- Estado válido (1, 2 o 3)
- Validación de cambios de estado

---

## Archivos Modificados/Creados

### Controladores:
- `src/controllers/auth.controller.ts` - Mejorado con validaciones
- `src/controllers/usuario.controller.ts` - Ya existente (completo)
- `src/controllers/celda.controller.ts` - Expandido con nuevos endpoints

### Servicios:
- `src/services/auth.service.ts` - Validación de email duplicado
- `src/services/usuario.service.ts` - Ya existente (completo)
- `src/services/celda.service.ts` - Nuevos métodos para filtros y validaciones

### Rutas:
- `src/routes/auth.routes.ts` - Ya existente (completo)
- `src/routes/usuario.routes.ts` - Expandido con CRUD completo
- `src/routes/celda.routes.ts` - Expandido con todos los endpoints

### DTOs:
- `src/dto/auth.dto.ts` - Ya existente
- `src/dto/celda.dto.ts` - Creado nuevo

### Middleware:
- `src/middleware/validation.middleware.ts` - Validaciones para celdas agregadas

---

## Notas Técnicas

1. **Contraseñas:** Se usa bcryptjs con 10 salt rounds
2. **JWT:** Token con expiración de 1 hora
3. **Base de datos:** TypeORM para todas las operaciones
4. **Estados de celda:** Enum definido en `src/enums/estado-celda.enum.ts`
5. **Respuestas:** Formato JSON estándar con mensajes descriptivos
