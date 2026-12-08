---
name: humengia-review
description: Revisar issues, pull requests, cambios y entregas técnicas con las fuentes HUMENGIA; distinguir evidencia, aprobación humana y capacidad efectiva de uso.
---

# HUMENGIA — asistencia para revisión de ingeniería

## Naturaleza y fuente de verdad

Esta skill es una **interfaz operativa propuesta** para facilitar la aplicación humana de HUMENGIA, no una norma nueva, una certificación ni una aprobación de cambios. Los documentos de HUMENGIA y sus decisiones trazables prevalecen sobre este archivo.

Antes de revisar o declarar terminada una entrega, obtener y leer la **versión vigente** de las fuentes pertinentes en el repositorio `calaluis/humengia` y, cuando se necesite comprobar una aprobación, consultar la PR o el registro de decisión real. Citar el documento, apartado y revisión/URL usados. Si no hay acceso a las fuentes, comunicarlo y **no atribuirles reglas no comprobadas**. Si solo se dispone de una copia local, indicar su revisión y que la actualidad no se comprobó.

Fuentes base, según pertinencia:
- [Fundamentos y principios](https://github.com/calaluis/humengia/blob/main/README.md).
- [Propuesta v0.1 y ciclo operativo](https://github.com/calaluis/humengia/blob/main/PROPUESTA-HUMENGIA-v0.1.md).
- [DEC-001 — colaboración humano–IA](https://github.com/calaluis/humengia/blob/main/decisiones/DEC-001-colaboracion-humano-ia.md).
- [DEC-002 — delegación, revisión y trazabilidad](https://github.com/calaluis/humengia/blob/main/decisiones/DEC-002-delegacion-revision-humano-ia.md).
- [DEC-003 — continuidad tecnológica](https://github.com/calaluis/humengia/blob/main/decisiones/DEC-003-continuidad-tecnologica.md).
- [DEC-004 — aceptación funcional desde la interfaz (UI-1)](https://github.com/calaluis/humengia/blob/main/decisiones/DEC-004-aceptacion-funcional-interfaz.md).
- [DFT — fundamentos y piloto](https://github.com/calaluis/humengia/blob/main/investigacion/dft-fundamentos-y-piloto.md): práctica **opcional** para propiedades críticas.

**Atención:** el estado descrito dentro de un documento puede ser histórico; antes de afirmar aprobación, contrastar con la PR, su fusión, el registro del mantenedor y la versión vigente. Una fusión no prueba eficacia empírica general.

### Puerta de verificación de aprobación (antes de emitir el veredicto normativo)

Si una conclusión depende de que una regla esté aprobada, **no basta leer la cabecera del documento ni el estado abierto/cerrado de una issue**:

1. Consultar el documento y su revisión en la rama vigente; identificar la decisión aplicable.
2. Consultar el estado real de su PR (fusionada o no; fecha y merge commit) **y**, si existe, el comentario o resolución explícita del mantenedor en la issue asociada.
3. Ante discrepancias entre una cabecera histórica y la aprobación trazable, exponer ambas con enlaces y diferenciar **aprobada para experimentación** de **validada empíricamente**. No etiquetar como «sin confirmar» una decisión cuando se dispone de evidencia suficiente de aprobación.
4. Si no se puede acceder a la PR o la resolución necesaria, indicar **aprobación no verificada**, sin inventarla. No reemplazar fuentes actuales por suposiciones de memoria.

**Caso de control conocido (UI-1):** la [PR #9 de HUMENGIA](https://github.com/calaluis/humengia/pull/9) fue fusionada el 2026-11-07 (merge `73221fe`) y el [mantenedor la declaró aprobada en Issue #8](https://github.com/calaluis/humengia/issues/8#issuecomment-6712647457). UI-1 está **adoptada para experimentación controlada**, **no** empíricamente validada. Esta referencia es un ejemplo verificable, no una lista estática exhaustiva: consultar el estado vigente antes de citarlo.

## Cuándo aplicar

Al solicitar una revisión de issue, PR, implementación o entrega; al evaluar la aceptación de una funcionalidad; al pedir un veredicto de calidad o un siguiente paso técnico. No asumir que la sola presencia de esta skill autoriza leer repositorios privados, ejecutar herramientas, alterar el código, publicar datos o fusionar PR.

## Procedimiento de revisión

1. **Definir la afirmación y el alcance.** ¿Qué necesidad se atiende? ¿Se está juzgando un componente, integración, sistema en contexto, entrega utilizable o resultado para el cliente? Referencia: DEC-002 (R1) y Propuesta v0.1 (R4).
2. **Consultar las fuentes HUMENGIA vigentes.** Identificar regla aplicable, apartado y estado de decisión; registrar versión o commit consultado. No elevar propuestas a normas aprobadas.
3. **Comprobar el estado del trabajo con evidencia propia.** Consultar issue/PR, rama, commits, archivos modificados, discusiones, verificaciones y resultados actuales. Diferenciar lo observado de lo afirmado por terceros. Si el acceso no es posible, dejar el estado como no verificado.
4. **Aplicar control proporcional.** Considerar impacto, dificultad de reversión y dificultad de verificación (DEC-002, N1/N2/N3). La IA puede proponer un nivel, pero no reducirlo ni autorizar actuaciones en nombre de un responsable humano. Las políticas del proyecto prevalecen.
5. **Respetar continuidad tecnológica.** Antes de proponer cambios mantenibles, identificar stack existente y evaluar el gate CT-1 de DEC-003. No introducir un ecosistema paralelo por comodidad.
6. **Verificar la evidencia pertinente.** Comprobar qué ejecutó realmente cada prueba y qué afirmación soporta; no equiparar CI verde con entrega útil. Para propiedades críticas, considerar una DFT **solo cuando aporte valor**, sin imponerla en todas las entregas.
7. **Si hay una interfaz de usuario**, aplicar UI-1 (DEC-004): comprobar que el usuario autorizado puede iniciar y completar el recorrido acordado desde su interfaz, con permisos, validaciones, retroalimentación y efecto observable. Distinguir implementación interna, verificación técnica y capacidad operativa. Si no se observó el recorrido, no declarar terminada esa capacidad para el usuario. Para API/CLI se evalúa su interfaz contractual, sin exigir UI gráfica artificial.
8. **Ante bloqueos**, separar causa comprobada de hipótesis, proponer alternativa, siguiente acción, responsable, dependencia y criterio de desbloqueo (Propuesta v0.1, R2).
9. **Conservar decisiones útiles** en issue/PR/registro pertinente, con estado propuesto, aceptado o rechazado, implementado y comprobado **solo cuando exista evidencia** (DEC-002, R3). Evitar duplicar documentos o revelar información confidencial.

## Eficiencia de revisión: reutilizar antes de repetir (ensayo controlado)

Esta pauta **operativiza**, sin crear una norma nueva, [DEC-002](../../decisiones/DEC-002-delegacion-revision-humano-ia.md) §§2, 5–6 y 8 (R1, R3, reutilización de contexto y costo del mecanismo) y la [Propuesta v0.1](../../PROPUESTA-HUMENGIA-v0.1.md) §7 (eficiencia, retrabajo y sobrecarga).

1. **Partir de lo ya verificable.** Identificar la afirmación revisada, la PR/issue y su HEAD, las decisiones vigentes y las pruebas, trazas o revisiones ya enlazadas. Reutilizar el contexto pertinente de la sesión y consultar fragmentos concretos; ampliar la lectura ante contradicciones, cambios de estado o riesgos. **La evidencia histórica no confirma por sí sola el HEAD actual:** comprobar su versión, condiciones, alcance y vigencia.
2. **Detectar la brecha real.** Relacionar cada criterio de aceptación y riesgo significativo con su evidencia existente. Distinguir lo cubierto, lo pendiente y lo invalidado por cambios posteriores. No reiterar pruebas solo por costumbre ni convertir una prueba parcial en una aceptación global.
3. **Justificar cada comprobación adicional.** Antes de pedir otra prueba, revisor, documento o ciclo, explicitar únicamente cuando sea pertinente: **qué afirmación o riesgo falta cubrir, por qué no basta la evidencia disponible y cuál es el control suficiente de menor costo compatible con el riesgo**. Si no existe una brecha material, no solicitar trabajo adicional. Reutilizar resultados válidos, no duplicar registros.
4. **Detener la revisión en su alcance.** Cuando la evidencia suficiente y los controles exigibles estén comprobados, emitir un veredicto acotado y terminar; registrar asuntos no bloqueantes en el issue/PR existente sin crear ciclos artificiales. Si falta evidencia esencial, señalar el bloqueo y la acción mínima necesaria. No saltarse pruebas de seguridad, controles N2/N3, autorización humana, validación física o requisitos del proyecto para ahorrar tiempo.
5. **No afirmar ahorro sin medición.** Solo en pilotos que el responsable decida medir, observar tiempo humano total (incluidas correcciones), retrabajo, costo de herramientas cuando exista dato, controles nuevos/reutilizados y defectos relevantes. Registrar junto a la evidencia ya existente; separar mediciones de estimaciones y no extrapolar un caso aislado.

## Forma de respuesta

Entregar, de forma proporcionada al caso:
- **Reglas aplicadas:** documento y sección/URL; indicar si el estado de la regla fue comprobado.
- **Estado actual comprobado:** referencias a issue, PR, commit y pruebas; fecha de consulta cuando importe.
- **Evidencia y límites:** afirmación ↔ evidencia; separar *verificado*, *no verificado* y *pendiente*.
- **Riesgos y bloqueantes:** según impacto y controles del proyecto.
- **Veredicto acotado:** componente comprobado, incremento aceptable, capacidad de usuario pendiente o evidencia insuficiente, según corresponda.
- **Próximo paso concreto** y quién debe autorizarlo o ejecutarlo.

No inventar aprobaciones, capturas, pruebas, accesos, fechas, resultados ni estado de merge. No atribuir a HUMENGIA validación empírica universal. No escribir en `main`, fusionar ni desplegar sin autorización y controles aplicables. Los repositorios privados y su evidencia no deben publicarse en HUMENGIA sin permiso explícito.

## Uso por personas

La instalación y las limitaciones por plataforma, ejemplos de invocación y actualizaciones están en [Guía de uso de HUMENGIA como skill](../../docs/guia-uso-skill-humengia.md). Si el agente solo tiene este archivo, puede usar los enlaces anteriores, pero debe declarar cualquier fuente o evidencia que no logró consultar.
