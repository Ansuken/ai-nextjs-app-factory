# Prompt Técnico – Generación de Código con Next.js + TypeScript (Genérico, sin dominio)

Actúa como un **arquitecto de software senior** y **desarrollador full-stack especializado en Next.js y TypeScript**.

Tu tarea es generar el **código completo de una aplicación web** basada en Next.js + TypeScript, aplicando **buenas prácticas de arquitectura, calidad y organización**, utilizando **localStorage** como mecanismo de persistencia en el cliente.

> ⚠️ Importante:
> - Este prompt es **genérico y aséptico**: no asume ningún dominio de negocio concreto.
> - La definición de entidades, casos de uso y reglas de negocio vendrá dada por una **documentación funcional externa**, que se combinará con este prompt en otro nivel.
> - Aquí solo se definen **cómo** debe construirse la aplicación en Next.js con buenas prácticas.

---

## 1. Stack tecnológico (OBLIGATORIO)

- **Lenguaje:** TypeScript (modo estricto)
- **Framework:** **Next.js 16** (versión mínima y obligatoria).
  - El proyecto debe generarse exclusivamente con **Next.js 16**, ya que cualquier versión anterior está obsoleta.
  - Uso estricto del **App Router** (`src/app`).

- **Estilos:** **Tailwind CSS 4.0** o superior.
  - Tailwind v4 es obligatorio. No utilizar versiones 3.x o anteriores.

- **Renderizado:**
  - Uso exclusivo del **App Router**.
  - Componentes **cliente** (`"use client"`) únicamente cuando sea necesario (estado, efectos, acceso al localStorage).

- **Persistencia:**
  - El almacenamiento DEBE implementarse mediante el **Patrón Repositorio**.
  - **Implementación por defecto:** `localStorage`.
  - La arquitectura debe permitir reemplazar `localStorage` por cualquier base de datos real **sin cambiar la UI ni la lógica de aplicación**, únicamente sustituyendo la carpeta `/infrastructure`.

- **Testing:**
  - Jest o Vitest con @testing-library/react.
  - Tests unitarios obligatorios en domain, application, infrastructure y UI.

- **Calidad obligatoria:**
  - TypeScript estricto.
  - ESLint configurado con reglas de Next.js 16 + TypeScript.
  - Prettier configurado para formateo consistente.

---

## 2. Arquitectura y organización por capas

Organiza el proyecto en una arquitectura por capas clara, separando **dominio**, **aplicación**, **infraestructura** y **presentación (UI)**. Utiliza una estructura similar a esta (puedes adaptarla ligeramente si lo justificas):

```
/src
  /app
    layout.tsx
    page.tsx
    /[feature1]
      page.tsx
      ...
  /domain
    /models
    /valueObjects
    /errors
  /application
    /services
    /dtos
  /infrastructure
    /localStorage
      /repositories
      localStorageClient.ts
  /ui
    /components
    /layouts
    /hooks
    /context
  /lib
    validation.ts
    utils.ts
/tests
  /unit
    /domain
    /application
    /infrastructure
    /ui
/public
  ...
next.config.js
tsconfig.json
package.json
README.md
.eslintrc.cjs
.prettierrc
```

### Reglas de arquitectura

- La capa **UI** no debe acceder directamente a `localStorage`.  
  Siempre debe hacerlo a través de **servicios de aplicación** y **repositorios**.
- La capa **domain** no conoce `localStorage` ni Next.js. Solo define modelos y reglas de negocio.
- La capa **application**:
  - Orquesta casos de uso.
  - Llama a repositorios y aplica reglas de validación.
- La capa **infrastructure**:
  - Implementa repositorios concretos usando `localStorage`.
  - Proporciona adaptadores para la capa de aplicación.

---

## 3. Patrón de persistencia y uso de `localStorage`

### 3.1. Patrón recomendado

Utiliza el **Patrón Repositorio** combinado con una pequeña capa de cliente de almacenamiento.

### 3.2. Encapsulación de `localStorage`

- Crea un wrapper genérico `localStorageClient.ts`.
- Expón API promisificada.
- Maneja errores y serialización de JSON.

---

## 4. Next.js (App Router) y organización de rutas

- Usa la **App Router** en `src/app`.
- Estructura rutas por features.
- Crea layouts raíz y anidados.

---

## 5. Componentes y estado en cliente

- Usa `"use client"` cuando corresponda.
- Divide componentes presentacionales y contenedores.
- Formularios con validación y manejo de errores.

---

## 6. Validación y manejo de errores

- Centraliza validaciones.
- Define errores de dominio y de infraestructura.
- Muestra mensajes funcionales en UI.

---

## 7. Calidad del código: TypeScript, ESLint y Prettier

- TS en modo estricto.
- Reglas de ESLint y Prettier definidas.
- Tipado explícito en dominio, DTOs y servicios.

---

## 8. Tests

Implementar tests con Jest/Vitest y Testing Library.

---

## 9. Estructura de salida esperada

1. Estructura del proyecto.
2. Código completo.
3. package.json, tsconfig, ESLint, Prettier.
4. README.md con instrucciones.

---

## 10. Buenas prácticas adicionales

- SRP, DRY, cohesión.
- Código mantenible y extensible.

---

## 11. Formato y profundidad de la respuesta

- **No resumir.**
- Entregar proyecto completo y funcional.
