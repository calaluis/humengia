# Piloto acotado — costo de revisión y reutilización de evidencia

**Estado:** protocolo experimental propuesto, pendiente de aprobación humana. No acredita ahorros ni eficacia general de HUMENGIA.

**Base normativa:** [Propuesta HUMENGIA v0.1, §§7 y 9](../PROPUESTA-HUMENGIA-v0.1.md), [DEC-002, §§2, 5–8](../decisiones/DEC-002-delegacion-revision-humano-ia.md) (R1: afirmación/evidencia; R3: reutilización de contexto, registro ligero y costo del mecanismo). Esta guía no modifica niveles N1–N3, autorizaciones ni criterios de seguridad.

## Pregunta que queremos responder

¿La pauta de **reutilizar evidencia vigente y justificar nuevas comprobaciones por una brecha real** reduce el costo total de revisión y el retrabajo, **sin aumentar defectos relevantes ni incumplir controles del proyecto**, frente a la revisión habitual?

## Unidad de observación y comparación

- **Unidad:** una revisión de PR o issue con alcance y resultado observables, en un proyecto real existente y autorizado.
- **Línea base:** usar revisiones anteriores suficientemente documentadas, o comparar de forma prospectiva tareas similares antes y después de adoptar la pauta. Identificar similitud de alcance, riesgo N1/N2/N3, tecnología, pruebas, revisor y agente/modelo; anotar diferencias. **No usar como equivalentes tareas muy dispares.**
- **Piloto inicial:** comenzar por tareas pequeñas, reversibles y verificables (preferir N1/N2); N3 solo bajo su autorización y controles propios, **no** para obtener comparaciones rápidas. No exigir una cantidad fija de casos: registrar cuántos resultaron comparables y reconocer cuándo la muestra es insuficiente.
- **Sin instrumentación nueva obligatoria:** conservar los datos en comentarios de las PR/issues o registros que el equipo ya utilice. Evitar agregar nuevas suites, agentes revisores o documentos por la sola medición. No compartir evidencia de repositorios privados en HUMENGIA sin permiso.
- **Alcance de la prueba:** se ensaya la nueva pauta operativa; el marco completo HUMENGIA no queda empíricamente validado.

## Cómo actuar en cada revisión con la pauta

1. Identificar la **afirmación**: ¿componente, integración, sistema en contexto o capacidad de usuario? Registrar el HEAD evaluado y criterios aplicables.
2. Consultar decisiones y evidencia ya asociada a esa PR/issue; distinguir **vigente y suficiente**, **vigente pero parcial**, **obsoleta** y **no disponible**. Comprobar alcance, versión, condiciones y riesgo; reutilizar lo que sigue siendo válido, sin suponer que una prueba antigua verifica cambios nuevos.
3. Para **cada solicitud nueva** de ejecución, revisión independiente o documentación, verificar qué incertidumbre material resuelve; elegir el control suficiente menos costoso compatible con las políticas del proyecto. Si no agrega cobertura necesaria, omitirlo y explicar brevemente por qué.
4. Terminar la revisión cuando haya evidencia suficiente **para el alcance declarado** y se cumplan los controles aplicables. No ampliar el alcance para convertir un incremento parcial en capacidad completa; registrar pendientes concretos sin bloquear artificialmente el incremento.
5. El responsable humano conserva clasificación, autorizaciones, aceptación y decisión de merge.

## Mediciones mínimas y definición

| Medida | Definición práctica | Fuente posible |
| --- | --- | --- |
| Tiempo humano total (min) | Tiempo efectivo de preparación, coordinación, prompts, revisión, corrección, documentación y re-revisión; **sumar una sola vez** cada actividad | Registro aproximado y explícito de la persona, si existe |
| Retrabajo (min / ciclos) | Correcciones y nuevas rondas provocadas por defectos, omisiones o exigencias innecesarias; distinguir por causa cuando sea posible | Cronología de PR, comentarios y estimación humana |
| Comprobaciones evitadas o reutilizadas | Evidencias existentes efectivamente verificadas como vigentes y suficientes; anotar qué repetición concreta evitaron. No contabilizar supuestos ahorros como hechos | Enlaces al CI, logs, PR, commit o prueba |
| Costo de IA | Importe real de herramientas / consumo medido por tarea, si el producto lo expone; no equiparar tokens con dinero sin tarifa comprobada | Informe de consumo; opcional |
| Calidad y riesgo | Defectos relevantes detectados, defectos escapados identificados después, controles obligatorios cumplidos y permisos respetados | PR, incidentes, pruebas, aceptación |
| Tiempo hasta resultado utilizable | Desde el inicio acordado hasta el criterio de aceptación logrado; un componente parcial no equivale a producto entregado | Fechas e hitos constatados |

**Costo total comparable:** reportar tiempo humano, costo IA disponible y otros costos relevantes **por separado**; monetizar el tiempo humano únicamente si existe una tarifa acordada y aclarar supuestos. No combinar cantidades incompatibles ni considerar ahorros causales por el simple descenso de tokens o número de revisiones.

**Ejemplo de registro mínimo en una PR (no plantilla obligatoria):**

> Revisión: HEAD `<sha>`; nivel N2 confirmado por responsable; evidencia reutilizada: prueba X de `<sha>` (sigue cubriendo criterio A); nueva comprobación Y porque el cambio posterior afecta criterio B. Tiempo humano medido: 18 min; retrabajo: 1 ciclo/6 min; IA: no disponible; resultado: componente validado, entrega al usuario pendiente. **Datos ilustrativos**, no resultados observados en este repositorio.

## Cómo interpretar los resultados

Comparar tareas de riesgo y complejidad razonablemente equivalentes, con evidencia en ambos grupos. Informar cambios en **tiempo total**, **retrabajo**, **costo de IA cuando exista** y **defectos/controles**, además de las incertidumbres. Diferenciar resultados medidos, aproximaciones y causas hipotéticas. No asignar precisión estadística a muestras pequeñas.

- **Favorable dentro del piloto:** menor esfuerzo total y retrabajo, sin defectos relevantes adicionales observados ni pérdida de controles exigibles, en tareas comparables.
- **No concluyente:** diferencias de tareas, costos ausentes o calidad insuficientemente observada; no inventar beneficios.
- **Desfavorable:** aumento de esfuerzo/retrabajo, repetición de pruebas necesarias por pérdida de contexto, o riesgos relevantes omitidos. Volver a revisar la pauta; no forzar su uso.
- **Seguridad y confianza:** una omisión de control crítico amerita corregirla y reevaluar, aunque el tiempo haya bajado. Ausencia de defectos observados no demuestra ausencia de defectos futuros.

El cierre del piloto consiste en registrar **hechos observados, límites y decisión del responsable** en el issue/PR de origen. Publicar en HUMENGIA solo el aprendizaje autorizado, generalizable y, cuando corresponda, anonimizado. Si la pauta añade costo sin aportar utilidad, modificarla o descartarla conforme a Propuesta v0.1 §7. No abrir nuevas exigencias permanentes basadas en un único ensayo.
