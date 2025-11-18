# Documentación Funcional: Customer Manager

---

### 1. Objetivo del sistema
El propósito principal de la aplicación **Customer Manager** es centralizar y unificar la gestión de clientes para una pequeña y mediana empresa (pyme). El sistema resuelve el problema de la dispersión de datos, actualmente manejados en hojas de cálculo y correos, proporcionando una única fuente de verdad que facilita el trabajo del equipo comercial y de backoffice, permitiendo un seguimiento claro del estado comercial de cada cliente.

---

### 2. Alcance funcional

#### 2.1. Funcionalidades Incluidas (In-Scope)
- **Gestión de Clientes (CRUD):** Creación, consulta, actualización y baja lógica de clientes.
- **Gestión de Estados Comerciales:** Asignación y modificación de los estados de un cliente (Lead, Prospecto, Cliente Activo, Cliente Inactivo, Cliente Bloqueado).
- **Asignación de Responsables:** Vinculación de cada cliente a un único comercial responsable.
- **Registro de Interacciones:** Creación y consulta de un historial de notas simples asociadas a un cliente.
- **Gestión de Roles y Permisos:** Sistema básico de roles (Administrador, Comercial, Backoffice / Soporte) con permisos diferenciados.

#### 2.2. Funcionalidades Excluidas (Out-of-Scope)
- Módulo de facturación, presupuestos o contabilidad.
- Gestión de contratos o firma de documentos.
- Sistema de tickets para soporte técnico.
- Informes, analíticas y dashboards avanzados.
- Integración con calendarios o plataformas de email marketing.

---

### 3. Roles de usuario

| Rol                    | Responsabilidades Principales                                                              | Nivel de Acceso y Permisos Clave                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Administrador**      | Gestión total del sistema, incluyendo usuarios y configuración.                            | Acceso sin restricciones. Puede crear, ver, editar y eliminar (baja lógica) cualquier cliente. Puede reasignar comerciales.        |
| **Comercial**          | Gestión de su propia cartera de clientes.                                                  | Acceso restringido a los clientes que tiene asignados. Puede crear nuevos clientes (que se le asignan automáticamente) y editar los suyos. |
| **Backoffice / Soporte** | Tareas de consulta y actualización de datos de soporte.                                    | Puede consultar todos los clientes. Solo puede actualizar campos específicos (ej: contacto) y registrar notas. No puede crear ni dar de baja clientes. |

---

### 4. Descripción de las operaciones CRUD

#### 4.1. Entidad: Cliente
- **Crear:** Realizado por `Administrador` y `Comercial`. Requiere datos básicos como nombre/razón social, NIF/CIF y datos de contacto. Al crearse, se le asigna el estado "Lead" por defecto.
- **Consultar / Listar:** `Administrador` y `Backoffice` pueden buscar y ver todos los clientes. `Comercial` solo puede buscar y ver los clientes que tiene asignados.
- **Actualizar:** `Administrador` puede editar todos los campos. `Comercial` puede editar todos los campos de sus clientes asignados. `Backoffice` solo puede editar campos de contacto (teléfono, email, dirección).
- **Baja Lógica:** Realizado por `Administrador` y `Comercial` (sobre sus clientes). No borra el registro, sino que cambia su estado a "Inactivo".

#### 4.2. Entidad: Nota / Interacción
- **Crear:** Realizado por `Administrador`, `Comercial` (sobre sus clientes) y `Backoffice`. Requiere el texto de la nota.
- **Consultar / Listar:** Todos los roles pueden ver el historial de notas de los clientes a los que tienen acceso.
- **Actualizar / Eliminar:** Fuera de alcance para esta versión. Las notas son inmutables una vez creadas.

---

### 5. Campos de las entidades con validaciones

#### 5.1. Entidad: Cliente

| Nombre del campo         | Descripción funcional                               | Tipo de dato | Obligatorio | Longitud Máx. | Formato y Reglas de Validación                                                                |
| ------------------------ | --------------------------------------------------- | ------------ | ----------- | ------------- | --------------------------------------------------------------------------------------------- |
| `id`                     | Identificador único del cliente                     | UUID         | ✅ (Sistema)  | -             | Generado automáticamente. Inmutable.                                                          |
| `nombre`                 | Nombre y apellidos del cliente                      | String       | ✅          | 150           | -                                                                                             |
| `nifCif`                 | Documento de identificación fiscal                  | String       | ✅          | 20            | Formato NIF/CIF válido. **Debe ser único en el sistema.**                                     |
| `telefono`               | Teléfono principal de contacto                      | String       | ✅          | 15            | Formato numérico, puede incluir prefijo `+`.                                                  |
| `email`                  | Email principal de contacto                         | String       | ✅          | 100           | Debe ser un formato de correo electrónico válido.                                             |
| `direccion`              | Dirección física del cliente                        | String       | ❌          | 250           | -                                                                                             |
| `estadoComercial`        | Estado actual del cliente en el ciclo de venta      | Enum         | ✅          | -             | Valores: `Lead`, `Prospecto`, `Cliente Activo`, `Cliente Inactivo`, `Bloqueado`. Default: `Lead`. |
| `comercialResponsableId` | ID del usuario comercial asignado                   | UUID         | ✅          | -             | Debe corresponder al `id` de un usuario con rol `Comercial`.                                  |
| `fechaAlta`              | Fecha de creación del registro                      | DateTime     | ✅ (Sistema)  | -             | Se establece automáticamente al crear.                                                        |
| `fechaBaja`              | Fecha en que se da la baja lógica                   | DateTime     | ❌          | -             | Se establece al cambiar el estado a `Inactivo`.                                               |
| `motivoBloqueo`          | Justificación si el cliente está bloqueado          | Text         | ✅ (si `Bloqueado`) | 500           | Requerido solo si `estadoComercial` es `Bloqueado`.                                           |

#### 5.2. Entidad: Nota / Interacción

| Nombre del campo | Descripción funcional                     | Tipo de dato | Obligatorio | Longitud Máx. | Formato y Reglas de Validación        |
| ---------------- | ----------------------------------------- | ------------ | ----------- | ------------- | ------------------------------------- |
| `id`             | Identificador único de la nota            | UUID         | ✅ (Sistema)  | -             | Generado automáticamente.             |
| `clienteId`      | ID del cliente asociado                   | UUID         | ✅ (Sistema)  | -             | Vinculado a un cliente existente.     |
| `usuarioId`      | ID del usuario que crea la nota           | UUID         | ✅ (Sistema)  | -             | Registra quién hizo la anotación.     |
| `fechaCreacion`  | Fecha y hora de la creación               | DateTime     | ✅ (Sistema)  | -             | Se establece automáticamente.         |
| `contenido`      | El texto de la nota                       | Text         | ✅          | 2000          | No puede estar vacío.                 |

---

### 6. Reglas de negocio
- **RB-01 (CRÍTICA):** El campo `nifCif` debe ser único para todos los clientes en el sistema.
- **RB-02:** Un cliente nunca se elimina físicamente. La baja es un cambio de estado a `Inactivo`.
- **RB-03:** Un `Comercial` solo puede ver y gestionar los clientes que tiene asignados en `comercialResponsableId`.
- **RB-04:** Para cambiar el `estadoComercial` a `Bloqueado`, es obligatorio rellenar el campo `motivoBloqueo`.
- **RB-05:** Solo un `Administrador` puede cambiar el estado de un cliente desde `Bloqueado` a otro estado.
- **RB-06:** Al crear un nuevo cliente, si el usuario es `Comercial`, se le autoasigna como responsable. Si es `Administrador`, debe seleccionar uno de la lista.
- **RB-07:** Un cliente con estado `Inactivo` o `Bloqueado` no puede ser modificado (excepto para cambiar su estado por un `Administrador`).

---

### 7. Mensajes de error funcionales

#### 7.1. Errores de Validación
- "El campo [Nombre del campo] es obligatorio."
- "El formato del NIF/CIF no es válido."
- "El correo electrónico introducido no tiene un formato válido."

#### 7.2. Errores de Reglas de Negocio
- "Ya existe un cliente con el NIF/CIF introducido."
- "No tiene permisos para ver o editar este cliente."
- "Debe especificar un motivo para poder bloquear al cliente."
- "Solo un Administrador puede desbloquear a este cliente."

#### 7.3. Errores de Acceso
- "Acceso denegado. No tiene permisos para realizar esta acción."
- "El cliente que intenta ver no existe o ha sido eliminado."

---

### 8. Flujos funcionales

#### 8.1. Flujo: Alta de Cliente por un Comercial
1.  **Actor:** Comercial.
2.  **Secuencia:**
    a. El Comercial hace clic en "Nuevo Cliente".
    b. El sistema muestra el formulario de alta. El campo `comercialResponsableId` no es visible, ya que se autoasignará.
    c. El Comercial rellena los datos obligatorios (`nombre`, `nifCif`, `telefono`, `email`).
    d. El Comercial hace clic en "Guardar".
    e. El sistema valida los datos. Si hay un error (ej: NIF/CIF duplicado), muestra el mensaje correspondiente y detiene el flujo.
    f. Si la validación es correcta, el sistema crea el cliente con `estadoComercial` = "Lead" y `comercialResponsableId` = ID del comercial actual.
3.  **Resultado:** El sistema redirige a la ficha del nuevo cliente y muestra un mensaje de éxito.

---

### 9. Casos de uso

#### 9.1. Caso de Uso: Asignar estado "Bloqueado" a un cliente
- **Nombre:** Bloquear Cliente
- **Actor:** Administrador
- **Descripción:** Un administrador bloquea a un cliente por un motivo justificado, impidiendo operaciones sobre él.
- **Precondiciones:** El administrador ha iniciado sesión y está en la ficha de un cliente con estado "Cliente Activo".
- **Postcondiciones:** El estado del cliente cambia a "Bloqueado" y se guarda el motivo.
- **Flujo Principal:**
    1. El Administrador hace clic en "Editar" en la ficha del cliente.
    2. En el campo `estadoComercial`, selecciona "Bloqueado".
    3. El sistema habilita y marca como obligatorio el campo `motivoBloqueo`.
    4. El Administrador escribe la justificación en `motivoBloqueo`.
    5. El Administrador hace clic en "Guardar".
    6. El sistema valida que `motivoBloqueo` no esté vacío.
    7. El sistema actualiza el estado del cliente.
- **Flujo de Error:**
    - **6a.** Si el Administrador intenta guardar sin rellenar `motivoBloqueo`, el sistema muestra el error "Debe especificar un motivo para poder bloquear al cliente" y no guarda los cambios.

---

### 10. Diagrama funcional en texto (ASCII)

```
[Administrador]
      |
      +-----> [Gestión de Clientes] --+
      |           ^                  |       +-------------------+
      |           |                  +-----> | CRUD Cliente      |
      |           |                  |       +-------------------+
      +-----> [Gestión de Usuarios]  |       +-------------------+
                                     +-----> | Asignar Comercial |
                                     |       +-------------------+
[Comercial]                          |       +-------------------+
      |                              +-----> | Cambiar Estado    |
      +-----> [Gestión de Clientes]          +-------------------+
                  (Asignados)
                      |
                      +--------------------> [CRUD Notas]
                      ^
                      |
[Backoffice]----------+

```

---

### 11. Suposiciones
- Se asume que ya existe un sistema de gestión de usuarios (login, roles) sobre el cual se integra esta funcionalidad.
- Se asume que los formatos de validación para NIF/CIF y teléfono corresponden a los estándares de España.
- Se asume que la lista de comerciales a asignar (para el rol Administrador) está disponible y se puede obtener del sistema de usuarios.
- Se asume que no es necesario un log de auditoría detallado de los cambios de campo en esta primera versión, más allá de las notas de interacción.
