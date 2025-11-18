# Prompt – Generar Documentación Funcional de **Customer Manager** usando `functional_generic_prompt.md`

Actúa como un **analista funcional senior especializado en sistemas de información empresariales**.

1. **Lee y aplica rigurosamente** todas las instrucciones y estructura definidas en el archivo  
   `functional_generic_prompt.md`.
    - Ese archivo define cómo debe ser la documentación funcional completa  
      (secciones, nivel de detalle, validaciones, reglas de negocio, flujos, casos de uso, diagrama ASCII, etc.).
    - Úsalo como **checklist obligatorio**: no omitas ninguna de las secciones allí especificadas.

2. A continuación, **usa la siguiente descripción del proyecto** como única fuente de verdad sobre el sistema a documentar:

---

## Descripción del proyecto: Customer Manager

- **Nombre de la aplicación:** Customer Manager
- **Tipo de aplicación:** Aplicación web interna para una pequeña y mediana empresa (pyme).
- **Objetivo principal:**  
  Centralizar la gestión de clientes en un único sistema, permitiendo realizar operaciones CRUD sobre la información de los clientes y registrar interacciones comerciales básicas.

### Contexto de negocio (resumen)

La organización actualmente gestiona a sus clientes mediante hojas de cálculo y correos dispersos.  
Necesita una herramienta que:

- Unifique los datos de clientes.
- Permita saber en qué estado comercial se encuentra cada cliente.
- Facilite el trabajo del equipo comercial y de backoffice.

### Funcionalidades clave de la aplicación

La primera versión de Customer Manager debe permitir:

- **Gestión de clientes (CRUD):**
    - Alta de nuevos clientes.
    - Consulta y búsqueda de clientes.
    - Modificación de datos de clientes.
    - Baja lógica de clientes (no borrado físico).

- **Gestión del estado comercial del cliente:**
    - Estados posibles (como idea inicial): Lead, Prospecto, Cliente Activo, Cliente Inactivo, Cliente Bloqueado.
    - Posibles restricciones de cambio de estado (a definir en las reglas de negocio).

- **Asignación de responsable comercial:**
    - Cada cliente debe estar asignado a un comercial responsable.
    - Los comerciales deben poder ver, al menos, los clientes asignados a ellos.

- **Registro de notas / interacciones comerciales:**
    - Registrar interacciones relevantes con el cliente (llamadas, reuniones, correos importantes, etc.).
    - Consultar el historial de notas/interacciones por cliente.

### Roles iniciales

Como punto de partida, el sistema contará al menos con estos roles:

- **Administrador:**
    - Acceso completo a la gestión de clientes y configuración básica del sistema.
- **Comercial:**
    - Acceso principalmente a los clientes que tiene asignados.
    - Puede crear y actualizar información de sus clientes y registrar notas/interacciones.
- **Backoffice / Soporte:**
    - Puede consultar todos los clientes.
    - Puede actualizar ciertos datos (por ejemplo, datos de contacto) y registrar notas, según se defina en las reglas.

> Nota: El detalle exacto de permisos, restricciones y diferencias entre roles debe desarrollarse en la documentación funcional, siguiendo las instrucciones de `functional_generic_prompt.md`.

---

## Instrucciones para la salida

- A partir de esta descripción de **Customer Manager** y de las instrucciones de `functional_generic_prompt.md`, genera la **documentación funcional completa** del sistema.
- La documentación debe:
    - Seguir la estructura y secciones definidas en `functional_generic_prompt.md`.
    - Ser **técnica, clara, estructurada y exhaustiva**.
    - No incluir código ni detalles de implementación.
    - Poder utilizarse directamente como base para el diseño técnico y el desarrollo posterior.

- **No repitas el contenido de `functional_generic_prompt.md` en la salida.**  
  Solo entrega el documento funcional final que resulta de aplicar esas instrucciones a la aplicación **Customer Manager**.

