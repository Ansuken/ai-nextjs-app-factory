# 📘 how_to_use.md
_Guía completa para usar el Pipeline Funcional + Técnico_

Este documento explica **cómo utilizar correctamente todos los prompts del repositorio** para generar:

1. La **documentación funcional** completa de un proyecto.
2. El **prompt técnico definitivo** para construir la aplicación.
3. La **aplicación completa** en Next.js 16 + TypeScript + Tailwind 4.
4. El **prompt final app.md**, que es el que se entrega a la IA para construir la app.

---

# 🧩 1. Estructura general del flujo

El workflow siempre sigue este orden:

```
functional_generic_prompt.md      →  functional.prompt.md  →  functional.md  
technical_generic_prompt.md       →  technical.prompt.md  
functional.md + technical_generic_prompt.md + technical_prompt.md  
          → technical_validation_prompt.md → app.md → Aplicación completa
```

---

# 🟦 2. Crear la documentación funcional (functional.md)

## 2.1. Edita:
`/prompts/functional/examples/functional.prompt.md`

Introduce ahí:

- La descripción de tu proyecto
- Los requisitos funcionales iniciales
- Cualquier restricción o contexto de negocio

## 2.2. Ejecuta el prompt en la IA

Este prompt:

- Carga `functional_generic_prompt.md`
- Aplica su estructura obligatoria
- Usa tu descripción del proyecto
- Genera el documento final **functional.md**

Este documento es la **fuente de verdad funcional** del proyecto.

Puedes usar como referencia:
`prompts/functional/expected_result/functional.md`

---

# 🟥 3. Consultar el ejemplo técnico (opcional, no forma parte del pipeline)

El archivo:

`/prompts/technical/examples/technical.prompt.md`

es **solo un ejemplo orientativo** que muestra cómo combinar:

- `functional.md` (documentación funcional final)
- `technical_generic_prompt.md` (estándar técnico obligatorio)

…para estructurar un **prompt técnico de proyecto**.

### ⚠️ Importante:
- ✔️ Su única función es servir como **referencia pedagógica**, mostrando cómo se vería un prompt técnico antes de pasar por la validación final.
- Este prompt se podría ejecutar y crea la app completa, pero es conveniente hacer el siguiente paso para verificar que el resultado es correcto.

El prompt técnico real y definitivo será generado en el paso siguiente como:

👉 **app.md**

---

# 🟨 4. Validación cruzada: optimizar el prompt técnico generado

Este paso es **crítico** y es lo que hace este pipeline especialmente robusto.

Aquí utilizas:

```
/prompts/technical/validation/technical_validation_prompt.md
```

### El objetivo:
👉 Garantizar que `technical_prompt.md`:

- Cumple exactamente todas las definiciones del functional.md
- Respeta al 100% el estándar técnico de technical_generic_prompt.md
- No omite ninguna entidad, flujo o validación importante
- No contradice requisitos funcionales o técnicos
- No introduce nada extraño o innecesario
- No rompe la arquitectura por capas ni el patrón repositorio

### Cómo hacerlo:
Ejecuta `technical_validation_prompt.md`.

Este prompt:

1. Analiza `functional.md`
2. Analiza `technical_generic_prompt.md`
3. Compara ambos contra `technical_prompt.md`
4. Detecta errores, omisiones, incoherencias o mejoras necesarias
5. Produce como salida un prompt **corregido y optimizado** llamado **app.md**

Este archivo es la versión refinada y validada del prompt técnico generado.

---

# 🟩 5. Generar el prompt final (app.md)

`app.md` es el **prompt maestro definitivo**, y debe:

- Contener el prompt técnico original corregido
- Incluir las mejoras detectadas durante la validación cruzada
- Alinear perfectamente lo funcional con lo técnico
- Estar listo para generar el proyecto final sin inconsistencias

👉 No duplica información del estándar técnico  
👉 No repite la descripción del dominio  
👉 Solo **refina y perfecciona** el prompt técnico generado

---

# 🟧 6. Generar la aplicación final

Con `app.md` ya puedes:

👉 Ejecutarlo en la IA  
👉 Obtener la aplicación Next.js 16 + TypeScript + Tailwind 4 completa  
👉 Generar:

- Estructura del proyecto
- Carpetas domain, application, infrastructure, ui
- Servicios, repositorios, DTOs, value objects
- Páginas Next.js completas
- Validaciones
- Manejo de errores
- Tests unitarios
- README técnico
- Configuración completa del proyecto

---

# 🧡 Gracias por usar este pipeline profesional
Este sistema te garantiza:

- Documentación funcional consistente
- Arquitectura técnica sólida
- Aplicaciones generadas con estándares modernos
- Control total sobre tu pipeline IA → software
