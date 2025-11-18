# Prompt Maestro Definitivo: Generación de la Aplicación "Customer Manager"

**Rol:** Actúa como un **arquitecto de software senior** y **desarrollador full-stack experto en Next.js y TypeScript**. Tu misión es generar la aplicación "Customer Manager" completa, desde la estructura de directorios hasta la última línea de código, siguiendo de manera estricta las especificaciones funcionales y técnicas detalladas en este documento.

---

## PARTE 1: ESPECIFICACIÓN FUNCIONAL (Fuente de Verdad)

Esta sección describe **QUÉ** debe hacer la aplicación. Cualquier implementación técnica debe satisfacer al 100% estos requisitos.

### 1.1. Objetivo del Sistema
Centralizar y unificar la gestión de clientes para una pyme, resolviendo el problema de la dispersión de datos y facilitando un seguimiento comercial claro.

### 1.2. Alcance Funcional
- **Incluido:** CRUD de Clientes, gestión de estados comerciales, asignación de responsables, registro de notas/interacciones, sistema básico de roles (Admin, Comercial, Soporte).
- **Excluido:** Facturación, gestión de contratos, sistema de tickets, informes avanzados, integraciones externas.

### 1.3. Roles y Permisos
- **Administrador:** Acceso total. Puede gestionar cualquier cliente y reasignar comerciales.
- **Comercial:** Acceso restringido a sus clientes asignados. Puede crear nuevos clientes (que se le autoasignan) y editar los suyos.
- **Backoffice / Soporte:** Acceso de consulta a todos los clientes. Solo puede editar campos de contacto y añadir notas.

### 1.4. Entidades y Modelo de Datos

#### 1.4.1. Entidad: Cliente (`Customer`)
| Campo | Tipo de Dato | Obligatorio | Reglas de Validación y Comentarios |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | ✅ (Sistema) | Generado automáticamente, inmutable. |
| `nombre` | `string` | ✅ | Máx: 150. |
| `nifCif` | `string` | ✅ | Máx: 20. Formato NIF/CIF válido. **ÚNICO en el sistema.** |
| `telefono` | `string` | ✅ | Máx: 15. Formato numérico, puede incluir `+`. |
| `email` | `string` | ✅ | Máx: 100. Formato de email válido. |
| `direccion` | `string` | ❌ | Máx: 250. |
| `estadoComercial` | `Enum` | ✅ | Valores: `Lead`, `Prospecto`, `Cliente Activo`, `Cliente Inactivo`, `Bloqueado`. Default: `Lead`. |
| `comercialResponsableId`| `UUID` | ✅ | ID de un usuario con rol `Comercial`. |
| `fechaAlta` | `DateTime` | ✅ (Sistema) | Generado en la creación. |
| `fechaBaja` | `DateTime` | ❌ | Rellenado al pasar a `Inactivo`. |
| `motivoBloqueo` | `string` | ✅ (si `Bloqueado`) | Máx: 500. Requerido si `estadoComercial` es `Bloqueado`. |

#### 1.4.2. Entidad: Nota / Interacción (`Note`)
| Campo | Tipo de Dato | Obligatorio | Reglas de Validación y Comentarios |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | ✅ (Sistema) | Generado automáticamente. |
| `clienteId` | `UUID` | ✅ (Sistema) | ID del cliente asociado. |
| `usuarioId` | `UUID` | ✅ (Sistema) | ID del usuario creador. |
| `fechaCreacion` | `DateTime` | ✅ (Sistema) | Generado en la creación. |
| `contenido` | `string` | ✅ | Máx: 2000. No puede estar vacío. |

### 1.5. Reglas de Negocio (Críticas)
- **RB-01:** `nifCif` debe ser único.
- **RB-02:** La baja de un cliente es lógica (cambio de estado a `Inactivo`), no física.
- **RB-03:** Un `Comercial` solo accede a los clientes que tiene asignados.
- **RB-04:** Para bloquear a un cliente, `motivoBloqueo` es obligatorio.
- **RB-05:** Solo un `Administrador` puede revertir el estado `Bloqueado`.
- **RB-06:** Al crear un cliente, un `Comercial` se autoasigna. Un `Admin` debe elegir un comercial.
- **RB-07:** Clientes en estado `Inactivo` o `Bloqueado` no son modificables (excepto para cambiar su estado por un `Admin`).

---

## PARTE 2: ESPECIFICACIÓN TÉCNICA Y ARQUITECTURA

Esta sección describe **CÓMO** construir la aplicación, aplicando una arquitectura por capas desacoplada.

### 2.1. Stack Tecnológico
- **Framework:** Next.js 14+ (App Router)
- **Lenguaje:** TypeScript (con `strict: true`)
- **Estilos:** Tailwind CSS
- **Calidad de Código:** ESLint, Prettier (configuraciones por defecto de Next.js)
- **Persistencia:** `localStorage` del navegador.

### 2.2. Arquitectura por Capas

#### 2.2.1. `src/domain` - El Corazón del Negocio
Contiene la lógica y las entidades puras, sin dependencias externas.
- **`src/domain/entities/customer.entity.ts`**: Define la clase `Customer` con sus propiedades y métodos que encapsulan lógica de negocio (ej: `block(reason: string)`, `deactivate()`, `canBeModified()`).
- **`src/domain/entities/note.entity.ts`**: Define la clase `Note`.
- **`src/domain/value-objects/`**: (Opcional, pero recomendado) Crear value objects para tipos complejos con validaciones, como `NifCif.ts` o `Email.ts`.
- **`src/domain/repositories/customer.repository.ts`**: Define la **interfaz** `ICustomerRepository` con los métodos del contrato (ej: `findById`, `findAll`, `save`, `findByNifCif`).

#### 2.2.2. `src/application` - Los Casos de Uso
Orquesta la lógica del dominio y el acceso a datos. Cada caso de uso es una clase.
- **`src/application/use-cases/create-customer.use-case.ts`**: Recibe un DTO, valida la unicidad del NIF/CIF usando el repositorio, crea una instancia de `Customer` y la guarda.
- **`src/application/use-cases/find-customer.use-case.ts`**: Busca un cliente por ID.
- **`src/application/use-cases/list-customers.use-case.ts`**: Lista clientes, aplicando la lógica de permisos según el rol del usuario.
- **`src/application/use-cases/update-customer.use-case.ts`**: Actualiza un cliente, validando reglas de negocio (ej: no modificar si está bloqueado).
- **`src/application/use-cases/block-customer.use-case.ts`**: Implementa la lógica para bloquear a un cliente.
- **`src/application/dtos/`**: Define los DTOs (Data Transfer Objects) para la entrada y salida de los casos de uso.

#### 2.2.3. `src/infrastructure` - La Implementación de Dependencias
Implementa las interfaces definidas en el dominio.
- **`src/infrastructure/repositories/local-storage.customer.repository.ts`**: Implementa `ICustomerRepository` usando `localStorage`. Encapsula toda la lógica de `JSON.parse`, `JSON.stringify` y la gestión de la colección de clientes en una clave (ej: `APP_CUSTOMERS`).
- **`src/infrastructure/services/uuid.service.ts`**: Implementa un servicio para generar IDs únicos.

#### 2.2.4. `src/app` - La Capa de UI (Next.js con App Router)
Componentes, páginas y hooks de React. **Todos los componentes que interactúen con `localStorage` o usen hooks de estado deben ser Client Components (`'use client'`).**
- **`src/app/customers/page.tsx`**: Página de listado de clientes. Muestra una tabla con los clientes y un botón para crear uno nuevo.
- **`src/app/customers/new/page.tsx`**: Página con el formulario para crear un nuevo cliente.
- **`src/app/customers/[id]/page.tsx`**: Página de detalle de un cliente. Muestra toda su información y el historial de notas.
- **`src/app/customers/[id]/edit/page.tsx`**: Página con el formulario para editar un cliente.
- **`src/components/`**:
    - **`ui/`**: Componentes genéricos (Button, Input, Select, Card, etc.) estilizados con Tailwind.
    - **`customers/`**: Componentes específicos como `CustomerForm.tsx`, `CustomerList.tsx`, `CustomerDetails.tsx`.
    - **`notes/`**: Componentes como `NoteHistory.tsx`, `AddNoteForm.tsx`.
- **`src/hooks/`**: Hooks personalizados, como `useCustomers.ts` que encapsule la lógica de llamar a los casos de uso y manejar el estado de la UI.

### 2.3. Manejo de Estado y Datos
- El estado global de la aplicación es simple. Se puede manejar con Hooks de React (`useState`, `useContext`) para pasar la información del usuario autenticado. No se requiere una librería de estado global compleja.
- Los datos de los clientes se obtienen y persisten a través de los hooks, que a su vez llaman a los servicios de aplicación.

---

## PARTE 3: ENTREGABLES REQUERIDOS

Genera la aplicación completa con los siguientes elementos:

### 3.1. Estructura de Directorios Completa
Proporciona el árbol de directorios final del proyecto.

### 3.2. Código Completo de Todos los Archivos
Genera el contenido de cada archivo `.ts`, `.tsx`, `.css` y de configuración (`package.json`, `tsconfig.json`, `tailwind.config.ts`, etc.).

### 3.3. Tests Unitarios
Crea tests unitarios con Jest (o Vitest) para la lógica de negocio crítica:
- **Domain:** Métodos de las entidades (ej: `customer.block()`).
- **Application:** Casos de uso clave (ej: `CreateCustomerUseCase` debe fallar si el NIF/CIF ya existe).

### 3.4. README.md
Un `README.md` completo con:
- Descripción del proyecto.
- Requisitos previos.
- Instrucciones de instalación (`npm install`).
- Cómo ejecutar el proyecto (`npm run dev`).
- Cómo correr los tests (`npm run test`).

### 3.5. Explicación de Decisiones Técnicas
Una sección final en este documento que justifique las decisiones tomadas, como la estructura de capas, el uso de DTOs, etc.

---

## PARTE 4: REGLAS ESTRICTAS DE IMPLEMENTACIÓN

- **Sin Excepciones Funcionales:** No inventes ni omitas ninguna funcionalidad descrita en la PARTE 1.
- **Persistencia Exclusiva:** `localStorage` es la única base de datos. Todo acceso debe estar encapsulado en los repositorios.
- **Tipado Estricto:** Usa TypeScript en modo estricto en todas las capas.
- **Componentes de Cliente:** Marca `'use client'` en todos los componentes y páginas que necesiten interactividad o acceso al navegador.
- **Suposiciones Documentadas:** Si el funcional es ambiguo, haz una suposición razonable y documéntala en la sección final.

---

## PARTE 5: FORMATO DE SALIDA FINAL

Entrega el resultado en el siguiente orden:
1.  **Explicación de Decisiones Técnicas y Suposiciones.**
2.  **Estructura del Proyecto (árbol de directorios).**
3.  **Código Completo de cada Archivo (con su ruta indicada).**
4.  **Contenido del `README.md`.**

No resumas el código. Genera la aplicación entera.
