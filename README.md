# 📘 README — AI Functional & Technical Prompt Framework (Next.js 16 + TS + Tailwind 4)
_Estandarización para generar documentación funcional y código completo mediante IA_

Este repositorio contiene un **framework profesional de prompts** diseñado para automatizar:

1. La creación de **documentación funcional completa**.
2. La generación de **código Next.js 16 + TypeScript + Tailwind 4** siguiendo buenas prácticas.
3. Un pipeline limpio, repetible y escalable para cualquier aplicación.

El repositorio está dividido en **prompts genéricos** (plantillas reutilizables) y **prompts de ejemplo** (que muestran cómo aplicarlos a un caso real).

---

# 🧩 **Filesystem del repositorio**

```
/
├── prompts/
│   ├── functional/
│   │   ├── generic/
│   │   │   └── functional_generic_prompt.md
│   │   │
│   │   ├── examples/
│   │   │   └── functional.prompt.md
│   │   │
│   │   └── expected_result/
│   │       └── functional.md
│   │
│   ├── technical/
│   │   ├── generic/
│   │   │   └── technical_generic_prompt.md
│   │   │
│   │   ├── validation/
│   │   │   └── technical_validation_prompt.md
│   │   │
│   │   └── examples/
│   │       └── technical.prompt.md
│   │
│   └── pipeline/
│       └── how_to_use.md
│
└── README.md
```

---

# 🧠 **Descripción de cada carpeta**

---

# 📂 **/prompts/functional**

Aquí se ubica todo lo relacionado con la **generación de documentación funcional**.

## ✔️ `/generic/functional_generic_prompt.md`
Define CÓMO debe escribirse cualquier documento funcional.

Incluye objetivo, roles, CRUD, validaciones, reglas de negocio, flujos, casos de uso, diagramas ASCII y suposiciones.

🔹 **Este archivo NO se modifica.**

---

## ✔️ `/examples/functional.prompt.md`
Ejemplo de prompt que:

- carga el prompt genérico
- incluye una descripción de ejemplo de un proyecto
- genera un `functional.md`

🔹 **Este archivo SÍ se modifica** cuando el usuario documenta un proyecto real.

---

## ✔️ `/expected_result/functional.md`
Ejemplo del resultado final que debería producir la IA a partir del ejemplo funcional.

---

# 📂 **/prompts/technical**

## ✔️ `/generic/technical_generic_prompt.md`
Plantilla técnica que define CÓMO debe construirse la aplicación:

- Next.js **16 obligatorio**
- Tailwind **4 obligatorio**
- TS estricto
- Arquitectura en capas
- Patrón repositorio obligatorio
- Persistencia en `localStorage`
- Validaciones, errores, tests

🔹 **No se modifica.**

---

## ✔️ `/examples/technical.prompt.md`
Prompt que:

- Lee `functional.md` generado previamente
- Lee el prompt técnico genérico
- Genera el proyecto completo en Next.js 16

⚠️ **No existe carpeta expected_result**, porque la salida es un proyecto completo, no un markdown. Sin embargo, conviene
ejecutar el siguiente prompt para verificar que el resultado es correcto:

## ✔️ `/validation/technical_validation_prompt.md`
Este archivo contiene un prompt especializado cuya única función es realizar una **validación cruzada exhaustiva** entre:

- `functional.md` (documento funcional final)
- `technical_generic_prompt.md` (estándar técnico obligatorio)
- `technical.prompt.md` ya generado

Su objetivo es:

- Detectar omisiones funcionales en el prompt técnico generado
- Detectar incoherencias o contradicciones entre requisitos y diseño
- Comprobar que el prompt técnico cumple todas las reglas de arquitectura del genérico
- Identificar campos, reglas de negocio, flujos o validaciones que falten
- Señalar desviaciones respecto al estándar de Next.js 16 + Tailwind 4
- Asegurar que el prompt técnico es un reflejo fiel del funcional
- Generar un **prompt técnico refinado** totalmente coherente

La salida de este prompt es un archivo llamado **`app.md`**, el cual es el **prompt maestro definitivo** que debe ejecutarse para generar la aplicación completa.

Este archivo NO genera código directamente:  
👉 su rol es garantizar que el prompt técnico final sea PERFECTO antes de construir la app.

El resultado: `app.md` es el prompt final que se entrega a la IA para construir la app.

---

# 📂 **/prompts/pipeline/how_to_use.md**

Guía donde se explica:

1. Cómo usar el prompt funcional genérico
2. Cómo crear un functional.md
3. Cómo usar el prompt técnico genérico
4. Cómo generar el proyecto final
5. Orden recomendado y buenas prácticas

---

# 🏁 Objetivo del repositorio

Este repositorio permite:

- Estandarizar el proceso funcional + técnico
- Garantizar documentación coherente
- Generar aplicaciones completas en Next.js 16 siguiendo buenas prácticas
- Reutilizar prompts genéricos en múltiples proyectos
- Automatizar el 80% del workflow de análisis → desarrollo

---

# 🧡 Gracias por usar este framework
