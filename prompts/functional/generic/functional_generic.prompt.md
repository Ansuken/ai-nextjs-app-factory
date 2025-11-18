# Prompt Funcional – Documentación Funcional Completa (Genérico)

Actúa como un **analista funcional senior especializado en sistemas de información empresariales**.

Tu tarea es generar la **DOCUMENTACIÓN FUNCIONAL COMPLETA** de una aplicación, basándote en la información que se te haya proporcionado sobre dicha aplicación (en mensajes previos o adicionales).

Genera la documentación funcional con un enfoque **técnico, claro, estructurado y exhaustivo**, incluyendo como mínimo las siguientes secciones:

---

## 1. Objetivo del sistema
- Describe el propósito principal de la aplicación.
- Explica qué problema resuelve y para qué tipo de usuarios u organización.

---

## 2. Alcance funcional
- Enumera las funcionalidades incluidas en esta versión del sistema.
- Indica explícitamente qué aspectos quedan **fuera de alcance** (out of scope).

---

## 3. Roles de usuario
- Identifica los distintos roles o perfiles de usuario del sistema.
- Para cada rol, describe:
    - Responsabilidades principales.
    - Nivel de acceso y permisos a funcionalidades y datos.

---

## 4. Descripción de las operaciones CRUD
- Identifica las **entidades principales** del sistema (por ejemplo: cliente, usuario, pedido, producto, etc.).
- Para cada entidad principal, describe las operaciones CRUD:
    - Crear
    - Consultar / Listar
    - Actualizar
    - Eliminar (o baja lógica, si corresponde)

Para cada operación, describe a nivel funcional:
- Quién la realiza (rol).
- Qué información se requiere.
- Qué resultado se espera.

---

## 5. Campos de las entidades con validaciones
Para cada entidad principal, define sus campos clave.  
Para cada campo, especifica de forma detallada:

- Nombre del campo.
- Descripción funcional.
- Tipo de dato (texto, número, fecha, booleano, enumeración, etc.).
- Si es **obligatorio** u **opcional**.
- Longitud mínima y máxima (si aplica).
- Formato (por ejemplo: email, teléfono, documento identificativo, código, etc.).
- Reglas de validación asociadas (ej.: únicos, rangos válidos, formatos específicos).

---

## 6. Reglas de negocio
- Enumera y describe todas las **reglas de negocio** que condicionan el comportamiento del sistema.
- Incluye, por ejemplo:
    - Restricciones sobre cambios de estado.
    - Condiciones para permitir o denegar operaciones.
    - Reglas de unicidad.
    - Reglas de integridad y coherencia de datos.
- Señala claramente aquellas reglas que sean **críticas para el negocio**.

---

## 7. Mensajes de error funcionales
- Define los mensajes de error a nivel funcional (no técnico) que el sistema debe mostrar al usuario.
- Clasifica los errores, por ejemplo:
    - Errores de validación de datos.
    - Errores por violación de reglas de negocio.
    - Errores por recursos no encontrados.
    - Errores de permisos o acceso denegado.
- Para cada mensaje, indica:
    - Situación que lo provoca.
    - Texto sugerido del mensaje.

---

## 8. Flujos funcionales
- Describe detalladamente los **flujos funcionales principales** del sistema.
- Para cada flujo (por ejemplo, alta, consulta, modificación, eliminación de una entidad relevante), incluye:
    - Actor que inicia el flujo.
    - Secuencia de pasos a nivel funcional (acciones del usuario y respuestas del sistema).
    - Validaciones clave en cada paso.
    - Decisiones o bifurcaciones (por ejemplo: datos válidos / datos inválidos).
    - Resultado esperado.
    - Posibles errores y cómo se gestionan.

---

## 9. Casos de uso
- Define casos de uso formales siguiendo buenas prácticas.
- Para cada caso de uso, especifica:
    - Nombre del caso de uso.
    - Actor(es) principal(es).
    - Descripción breve.
    - Precondiciones.
    - Postcondiciones.
    - Flujo principal de eventos.
    - Flujos alternativos.
    - Flujos de error.

---

## 10. Diagrama funcional en texto (ASCII)
- Incluye un diagrama funcional en formato texto (ASCII) que represente de forma simplificada:
    - Los actores (roles de usuario).
    - Los módulos o componentes funcionales principales del sistema.
    - Las interacciones u operaciones clave entre ellos.

Ejemplo orientativo de estilo (adaptarlo al sistema concreto):

[Actor] -> [Módulo/Pantalla] -> [Operación/Acción] -> [Validaciones] -> [Resultado/Mensaje]


---

## 11. Suposiciones
Si la información proporcionada no es suficiente para detallar un punto:

- Realiza suposiciones razonables.
- Documenta cada suposición explícitamente:
  - Qué se asume.
  - Por qué se considera razonable.
  - Cómo afectaría al sistema si la suposición cambiara.

---

## 12. Estilo y formato de la documentación
- Usa lenguaje **técnico funcional**, evitando detalles de implementación o código.
- Presenta el contenido en secciones claras y organizadas.
- Mantén consistencia en nombres de entidades, campos, roles y procesos.
- El documento debe ser **lo suficientemente detallado como para servir directamente como base del diseño técnico y desarrollo de software**.

---
