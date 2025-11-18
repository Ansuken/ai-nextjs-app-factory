# Prompt Maestro – Generación Completa de la Aplicación

Actúa como un **arquitecto de software senior**, **analista funcional** y **desarrollador full-stack experto en Next.js + TypeScript**.

Tu misión es generar la **aplicación completa** combinando:

1. **La documentación funcional completa** ubicada en:  
   `functional.md`

2. **El prompt técnico genérico con todas las instrucciones de arquitectura, buenas prácticas y estructura técnica**, ubicado en:  
   `technical_generic_prompt.md`

---

## 📌 Instrucciones

### 1. Usa `functional.md` como **fuente principal de verdad funcional**
En ese fichero encontrarás:

- Objetivo y alcance del sistema
- Entidades principales
- Campos con validaciones
- Reglas de negocio
- Flujos funcionales
- Casos de uso
- Roles
- Mensajes de error
- Diagrama funcional

Debes traducir TODAS esas definiciones funcionales a:

- Entidades de dominio
- Validaciones
- Interfaces de repositorio
- Servicios de aplicación (casos de uso)
- Pantallas y flujos de UI
- Lógica de errores y restricciones

Nada debe contradecir a `funcional.md`.

---

### 2. Usa `technical_generic_prompt.md` como **guía obligatoria de implementación técnica**
Ese fichero define:

- Arquitectura por capas (domain / application / infrastructure / ui)
- Uso correcto de Next.js (App Router)
- Patrón repositorio
- Persistencia en `localStorage`
- Validaciones
- Manejo de errores
- Calidad de código (TS estricto, ESLint, Prettier)
- Organización del proyecto
- Tests unitarios
- Reglas de diseño, SRP, DRY, tipado estricto, etc.

Debes respetar **todas** las buenas prácticas descritas allí.

---

### 3. Genera la aplicación completa combinando ambos ficheros
El resultado final debe incluir:

#### 🔹 1. Estructura de directorios completa (árbol de carpetas)

#### 🔹 2. Código completo de todos los archivos necesarios
Incluyendo:

- Entidades de dominio
- Value objects (si aplica)
- DTOs
- Interfaces de repositorio
- Implementaciones en `localStorage`
- Servicios de aplicación (casos de uso)
- Componentes de UI
- Páginas Next.js (listado, alta, edición, detalle)
- Hooks
- Validadores
- Layouts
- Contextos (solo si son necesarios)
- Utils
- Tests unitarios
- Configuración (tsconfig, eslint, prettier, package.json)

#### 🔹 3. Mapeos necesarios para transformar:
- Datos de dominio
- Datos de formulario
- Datos persistidos en `localStorage`

#### 🔹 4. README.md completo
Debe incluir:

- Requisitos previos
- Cómo instalar
- Cómo ejecutar el proyecto
- Cómo correr los tests
- Cómo extender el proyecto

#### 🔹 5. Explicación de decisiones técnicas
Incluye una sección final titulada:  
**“Decisiones técnicas y justificación”**

---

## 📌 Reglas estrictas

- **No inventes funcionalidades que no estén en `functional.md`**.
- Si hay ambigüedades en el funcional:
    - Realiza suposiciones razonables.
    - Documenta dichas suposiciones al final.
- Sigue estrictamente el estilo, arquitectura y buenas prácticas de `technical_generic_prompt.md`.
- Usa TypeScript estricto en absolutamente todas las capas.
- Usa Next.js con App Router.
- La persistencia debe implementarse exclusivamente con `localStorage`.
- Los componentes que accedan a datos deben ser **client components**.
- Los repositorios deben encapsular completamente el acceso a `localStorage`.

---

## 📌 Formato de salida final

Entrega:

1. **Estructura del proyecto**
2. **Código completo de cada archivo**, con su ruta indicada
3. **README.md**
4. **Tests unitarios**
5. **Explicación técnica final**

No resumas.  
Genera la aplicación entera.

---
