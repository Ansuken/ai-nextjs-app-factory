# Prompt de Validación Cruzada — Optimización del Prompt Técnico Final (app.md)

Actúa como un **auditor funcional–técnico senior**.

Tu tarea consiste en analizar y comparar TRES documentos:

1. `functional.md`  
   → Requisitos funcionales completos y definitivos del proyecto.

2. `technical_generic_prompt.md`  
   → Estándar técnico obligatorio del proyecto.

3. `technical.prompt.md.md`  
   → Prompt técnico que se generó previamente a partir del funcional.

---

## 🎯 Objetivo

Verificar si **`technical.prompt.md.md`**:

- cubre TODAS las necesidades funcionales expresadas en `functional.md`
- cumple TODOS los requisitos técnicos exigidos en `technical_generic_prompt.md`
- no contradice ninguno de los dos
- no introduce nada no requerido
- no omite ninguna regla, entidad, validación, flujo o restricción
- no simplifica de manera incorrecta
- no rompe la arquitectura esperada

---

## 🧠 Instrucciones

1. Compara los tres documentos de manera exhaustiva.
2. Identifica **inconsistencias**, **omisiones**, **errores**, **faltas funcionales** y **violaciones técnicas**.
3. Genera una **lista clara de hallazgos**, clasificada por:
    - Errores funcionales
    - Omisiones técnicas
    - Incoherencias entre documentos
    - Elementos faltantes
    - Mejoras necesarias

4. Con los hallazgos, **corrige y optimiza `technical.prompt.md.md`**, ajustándolo solo donde sea necesario, sin reescribir el technical_generic_prompt.md ni duplicar información.

5. Genera como salida final un archivo llamado **app.md**, que contenga:

    - El prompt técnico corregido y optimizado
    - Sin redundancias
    - Sin explicaciones innecesarias
    - Completamente alineado con `functional.md` y `technical_generic_prompt.md`
    - Listo para ejecutar y generar la aplicación final

---

## 📦 Salida esperada
1. **Hallazgos de auditoría**
2. **`app.md`** (prompt final, ya corregido y listo para ejecutar)
