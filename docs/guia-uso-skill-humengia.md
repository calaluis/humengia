# Guía para personas — utilizar HUMENGIA como Agent Skill

**Estado:** propuesta de adopción técnica y documentación de uso; su inclusión mediante PR **no crea una nueva norma HUMENGIA ni demuestra eficacia de la herramienta**.

## 1. ¿Qué es y para qué sirve?

Una *Agent Skill* es un conjunto de instrucciones reutilizables que un asistente compatible puede cargar al realizar una tarea. En este repositorio se propone `humengia-review` para ayudar a **revisar issues, pull requests (PR), cambios y entregas técnicas** con criterios HUMENGIA.

La persona mantiene el control: define qué necesita, autoriza los accesos y cambios correspondientes, revisa las evidencias y adopta o rechaza recomendaciones. La skill no sustituye el criterio profesional, el cliente ni las restricciones del proyecto. **No lee automáticamente repositorios privados ni ejecuta pruebas por instalarse.** El agente necesitará herramientas, permisos y acceso a las fuentes.

**Archivo de la skill:** [`skills/humengia-review/SKILL.md`](../skills/humengia-review/SKILL.md).

## 2. Fuentes que deben consultarse antes de concluir

La skill es un punto de entrada, **no una copia normativa autosuficiente**. Antes de aplicar una regla debe consultar las fuentes vigentes y señalar qué documento, sección y revisión usó:

| Fuente HUMENGIA | Para qué consultarla |
| --- | --- |
| [README](../README.md) y [Propuesta v0.1](../PROPUESTA-HUMENGIA-v0.1.md) | Propósito humano, ingeniería demostrable, ciclo de trabajo y distinción entre resultado técnico y utilidad real (R2/R4). |
| [DEC-001](../decisiones/DEC-001-colaboracion-humano-ia.md) | Responsabilidades y colaboración humano–IA. |
| [DEC-002](../decisiones/DEC-002-delegacion-revision-humano-ia.md) | Evidencia proporcional (R1), trazabilidad útil (R3), niveles N1/N2/N3 y autorizaciones. |
| [DEC-003](../decisiones/DEC-003-continuidad-tecnologica.md) | CT-1: continuidad del stack en un proyecto existente. |
| [DEC-004](../decisiones/DEC-004-aceptacion-funcional-interfaz.md) | UI-1: aceptación del recorrido de usuario desde la interfaz. |
| [DFT](../investigacion/dft-fundamentos-y-piloto.md) | Práctica opcional para comprobar propiedades críticas cuando aporte valor. |

Los encabezados históricos pueden decir «propuesta» incluso después de una PR fusionada: **consultar el historial real de aprobación** y no inferir validación empírica. Referencias de decisiones: [PR #6 (R1–R4)](https://github.com/calaluis/humengia/pull/6), [PR #7 (CT-1)](https://github.com/calaluis/humengia/pull/7), [PR #9 (UI-1)](https://github.com/calaluis/humengia/pull/9), [Issue #10 y decisión DFT](https://github.com/calaluis/humengia/issues/10) y [PR #11](https://github.com/calaluis/humengia/pull/11).

**Instalación en aplicaciones de escritorio (paso a paso):** [abrir la guía específica para ChatGPT Desktop, Claude Desktop, Claude Code Desktop, Codex Desktop, Cursor, Visual Studio, VS Code y Gemini CLI](./instalacion-skills-escritorio.md). Incluye rutas para Windows, instrucciones de interfaz, limitaciones de cuenta y verificación posterior. **Usa esa guía para las aplicaciones de escritorio**; los comandos breves de esta sección son solo una alternativa para agentes locales.

## 3. Instalación para Claude Code y Codex

Los siguientes ejemplos están escritos para **PowerShell en Windows** y suponen que Git, Claude Code o Codex ya están instalados y configurados. Se pueden adaptar a otras plataformas. Comprueba las rutas y convenciones con la documentación actual de [Claude Code Skills](https://code.claude.com/docs/en/skills) y [Codex Skills](https://developers.openai.com/codex/skills).

### Paso A — descargar o actualizar HUMENGIA

```powershell
git clone https://github.com/calaluis/humengia.git
cd humengia
git rev-parse HEAD
```

Si ya existe una copia local, en lugar de volver a clonarla, entra al repositorio y actualízala de acuerdo con las reglas de trabajo de tu equipo. **Guarda el commit** que estás usando.

### Paso B — instalar la skill para Claude Code (usuario)

Desde la carpeta raíz del repositorio:

```powershell
$destino = Join-Path $HOME ".claude/skills/humengia-review"
New-Item -ItemType Directory -Force -Path $destino | Out-Null
Copy-Item "skills/humengia-review/SKILL.md" -Destination $destino -Force
```

Después, abre Claude Code y solicita: `/humengia-review revisa esta PR siguiendo las normas vigentes de HUMENGIA`. Si el cliente no muestra el comando, pide que use la skill por su nombre y comprueba que reconoce el archivo instalado. La invocación puede variar por versión/configuración.

### Paso C — instalar la skill para Codex (usuario)

Desde la raíz de HUMENGIA:

```powershell
$destino = Join-Path $HOME ".agents/skills/humengia-review"
New-Item -ItemType Directory -Force -Path $destino | Out-Null
Copy-Item "skills/humengia-review/SKILL.md" -Destination $destino -Force
```

En Codex, pide: `Usa $humengia-review para revisar esta PR y citar la evidencia actual`. Comprueba que la skill sea reconocida antes de confiar en que está activa.

### Instalación por proyecto

Si prefieres no habilitarla globalmente, consulta la documentación de tu agente para sus rutas de *skills de proyecto*. Copia el mismo `SKILL.md` en la ubicación soportada para el repositorio de destino. Evita mantener variantes divergentes sin control de versión.

**Importante:** al copiar únicamente `SKILL.md`, la referencia relativa a esta guía no estará disponible localmente. La skill incluye enlaces al repositorio HUMENGIA para consultar las fuentes, pero depende del acceso real del agente. Una copia desconectada no puede garantizar que está utilizando reglas vigentes.

## 4. Uso con ChatGPT

La disponibilidad de subida/instalación de skills en ChatGPT **depende del plan, producto y configuración organizacional**. No se debe dar por hecho que todas las cuentas pueden instalar un `SKILL.md` del mismo modo que Claude Code o Codex.

Si tu espacio de trabajo ofrece un mecanismo oficial para agregar skills, utiliza allí `skills/humengia-review/SKILL.md` y verifica que la skill fue cargada. Si no existe esa opción, utiliza las instrucciones del proyecto y proporciona acceso legítimo al repositorio y a la evidencia actual: **eso no equivale a una skill instalada**. No confundir una carpeta local visible en la aplicación con permisos garantizados de lectura.

## 5. Cómo usarla en una revisión real

**Ejemplo para una persona que revisa una PR:**

> Usa HUMENGIA para revisar la PR #123 del repositorio correspondiente. Antes de concluir, consulta los documentos y su aprobación vigente, lee el estado actual de la PR, comprueba sus cambios y pruebas, distingue lo verificado de lo pendiente y cita cada evidencia. No modifiques ni fusiones nada.

**Ejemplo de una funcionalidad con pantalla (UI-1):**

> Verifica si esta funcionalidad está disponible para el usuario. Comprueba que una persona autorizada puede entrar desde la navegación normal, ejecutar el recorrido acordado, observar permisos y validaciones, recibir retroalimentación y verificar el efecto final. Si no hay evidencia del recorrido real, no la declares terminada como capacidad de usuario.

**Ejemplo de un bloqueo:**

> Revisa el bloqueo conforme a HUMENGIA. Separa hechos de hipótesis y propón la siguiente acción concreta, responsable, dependencia y prueba observable de desbloqueo. No confundas investigación con entrega funcional.

### ¿Qué resultado debe recibir la persona?

Una respuesta breve pero comprobable: **norma aplicada y fuente**, **estado real de issue/PR/commit**, **pruebas observadas y alcance**, **riesgos o bloqueantes**, **veredicto limitado a lo demostrado** y **siguiente acción**. Debe indicar expresamente qué no pudo consultar. No basta «todas las pruebas pasan» para afirmar que el cliente puede usar la solución.

## 6. Actualizar la skill sin perder trazabilidad

Para seguir el procedimiento completo en cada aplicación (Claude Desktop, Claude Code, ChatGPT Desktop, Codex, Cursor, Visual Studio, VS Code y Gemini CLI), consulta la [guía de actualización para personas](./actualizar-skill-humengia.md). Incluye cómo actualizar la copia fuente, verificar archivos, activar la versión nueva y documentar una prueba real.

La fuente de verdad es el repositorio HUMENGIA y sus decisiones, no una copia olvidada en una carpeta de agente.

1. Comprueba el nuevo commit de `main` y las PR/decisiones incorporadas.
2. Relee el `SKILL.md` y las fuentes que cambiaron.
3. Repite el paso de copia en cada agente utilizado; verifica la carga.
4. Para una revisión importante, registra el commit de HUMENGIA y el commit del proyecto evaluado.
5. Si la actualización plantea controles nuevos, somételos a revisión humana; **actualizar la skill no equivale a aprobar nuevas reglas**.

Se recomienda evaluar la skill primero en una PR de bajo riesgo y contrastar sus conclusiones con una revisión humana. Registrar errores, omisiones, tiempo añadido y beneficios observables; evitar afirmaciones generales de eficacia a partir de un único ejemplo.

## 7. Solución de problemas frecuente

- **El agente no reconoce la skill:** comprobar ubicación, nombre del directorio, formato de `SKILL.md` y compatibilidad con la versión del agente.
- **No puede leer HUMENGIA:** verificar permisos, conexión y rutas. Indicar revisión local o declarar *fuentes no verificadas*; no reconstruir reglas de memoria.
- **No puede revisar la PR privada:** autorizar únicamente el acceso necesario; si no hay acceso, solicitar evidencia mediante un canal seguro y dejar la conclusión pendiente.
- **Una prueba pasó pero la pantalla no funciona:** documentar el componente como verificado y la capacidad de usuario como pendiente conforme a UI-1.
- **La skill afirma que algo está aprobado sin consultar GitHub:** exigir enlace a la PR/decisión y comprobar su estado real.
- **La actualización introduce otra tecnología:** comprobar el stack y CT-1 antes de aceptar esa propuesta.

## 8. Seguridad, autoridad y límites

Esta guía y la skill no modifican permisos, protección de `main`, ramas ni políticas de ningún repositorio. No autorizan por defecto secretos, despliegues, merges, borrados, acciones físicas o accesos a clientes. Los controles del proyecto y las decisiones humanas prevalecen. La evidencia de proyectos privados no debe incorporarse al repositorio público HUMENGIA sin permiso.

HUMENGIA permanece como marco de investigación en evolución: **usar una skill demuestra una forma de invocación, no demuestra la eficacia general de la metodología**.

## 9. Documentación y estado de esta propuesta

Este documento es una **propuesta documental de empaquetado y uso humano**. No reemplaza las DEC. La aprobación de la PR que lo introduzca permitirá incorporar la guía y experimentar con su uso; no implica que Claude Code, Codex o ChatGPT ya la hayan cargado o que los casos de prueba se hayan ejecutado.
