# Actualizar HUMENGIA como Agent Skill — guía para personas

**Estado:** procedimiento documental propuesto, sujeto a revisión humana.  
**Plataformas:** Windows (PowerShell), aplicaciones de escritorio y agentes de programación.  
**Última revisión documental:** 2026-11-28.  
**Complemento de:** [instalación por agente](./instalacion-skills-escritorio.md) · [uso de HUMENGIA](./guia-uso-skill-humengia.md).

> **Primero se actualiza la fuente, después la copia instalada y finalmente se verifica el uso real.** Fusionar una PR en HUMENGIA **no** actualiza por sí solo las skills instaladas en los equipos o cuentas de las personas.

## 1. ¿Por qué es necesario actualizar?

HUMENGIA conserva su normativa y trazabilidad en [el repositorio](https://github.com/calaluis/humengia). `skills/humengia-review/SKILL.md` es una interfaz para agentes, no la fuente normativa ni un servicio de sincronización automática.

Hay tres elementos diferentes que se pueden actualizar:

1. **Documentación normativa en GitHub:** decisiones, su aprobación y sus limitaciones.
2. **Skill distribuida:** el archivo `SKILL.md` vigente y sus archivos auxiliares, cuando existan.
3. **Skill realmente cargada por cada agente:** versión local, de proyecto, de cuenta, compartida o publicada. Requiere verificación propia.

La actualización respeta el principio de trazabilidad de [DEC-002](../decisiones/DEC-002-delegacion-revision-humano-ia.md) (R1: afirmación respaldada por evidencia; R3: registro constructivo), la responsabilidad humana de [DEC-001](../decisiones/DEC-001-colaboracion-humano-ia.md) y la comprobación del uso efectivo que orienta [DEC-004/UI-1](../decisiones/DEC-004-aceptacion-funcional-interfaz.md). No se impone una nueva regla normativa por redactar esta guía.

## 2. Paso común: actualizar el repositorio HUMENGIA de forma segura

**Si ya tienes la copia del repositorio en Windows**, usa PowerShell. Se muestra `D:\github\humengia` como ejemplo: reemplázalo por tu ruta real. Si no la tienes, sigue primero la [guía de instalación](./instalacion-skills-escritorio.md#paso-0-obtener-una-copia-confiable-y-el-commit-usado).

```powershell
Set-Location "D:\github\humengia"
git remote -v
git branch --show-current
git status --short
```

Comprueba que el remoto sea el proyecto oficial, que estás en `main` y que **no hay cambios locales que debas conservar**. Si hay cambios, no los sobrescribas: revísalos antes. Si la copia está limpia y en `main`:

```powershell
git pull --ff-only origin main
git rev-parse HEAD
Test-Path ".\skills\humengia-review\SKILL.md"
```

Registra el **SHA completo** que devolvió Git. El `pull --ff-only` evita crear un merge local; si falla, detente y resuelve el estado de Git antes de copiar. Si el cambio está solo en una PR no fusionada, **no lo presentes como versión aprobada de `main`**. La copia puede cambiar aunque `SKILL.md` sea idéntico: consulta el diff si necesitas saber qué cambió.

**Antes de continuar:** identifica dónde está instalada TU copia de `humengia-review` en el producto que utilizas. Una persona puede tener varias copias (personal, del proyecto, en la cuenta o remota). Actualiza **solo la correspondiente**, sin duplicar nombres.

## 3. Agentes con instalación local: actualizar el archivo

Para las instalaciones personales descritas en este repositorio, las rutas habituales son:

| Agente | Carpeta personal de la skill en Windows |
| --- | --- |
| **Claude Code Desktop / CLI** | `$HOME\.claude\skills\humengia-review` |
| **Codex Desktop / CLI** | `$HOME\.agents\skills\humengia-review` |
| **Cursor Desktop** | `$HOME\.cursor\skills\humengia-review` (o `$HOME\.agents\skills\humengia-review` si esa fue la instalada) |
| **Visual Studio 2026 con Copilot** | `$HOME\.copilot\skills\humengia-review` (también reconoce otras rutas compatibles) |
| **VS Code con Copilot** | `$HOME\.copilot\skills\humengia-review` si esa fue la ruta elegida |
| **Gemini CLI** | `$HOME\.gemini\skills\humengia-review` para una instalación local manual |

**También existen instalaciones por proyecto**, por ejemplo `<proyecto>\.claude\skills\humengia-review`, `<proyecto>\.agents\skills\humengia-review`, `<proyecto>\.cursor\skills\humengia-review` o `<proyecto>\.github\skills\humengia-review`. Si usaste una de ellas, actualiza ese archivo en lugar de la carpeta personal; documenta y revisa cualquier cambio que vaya a confirmarse en el repositorio del proyecto.

### Procedimiento de copia local (PowerShell)

Después del **paso común**, elige **una** ruta que ya utilices. En este ejemplo, **Claude Code local**:

```powershell
$origen  = "D:\github\humengia\skills\humengia-review\SKILL.md"
$destino = Join-Path $HOME ".claude\skills\humengia-review\SKILL.md"

if (!(Test-Path -LiteralPath $origen))  { throw "No existe el SKILL.md fuente" }
if (!(Test-Path -LiteralPath $destino)) { throw "Skill no instalada en esta ruta: revise la guía de instalación" }

# Conserva respaldo de la copia local antes de reemplazarla.
$carpeta = Split-Path -Parent $destino
$copiaAnterior = Join-Path $carpeta ("SKILL.md.bak-" + (Get-Date -Format "yyyyMMdd-HHmmss"))
Copy-Item -LiteralPath $destino -Destination $copiaAnterior -ErrorAction Stop
Copy-Item -LiteralPath $origen -Destination $destino -Force -ErrorAction Stop

$hashOrigen  = (Get-FileHash -LiteralPath $origen  -Algorithm SHA256).Hash
$hashDestino = (Get-FileHash -LiteralPath $destino -Algorithm SHA256).Hash
if ($hashOrigen -ne $hashDestino) { throw "El hash de la skill instalada no coincide" }
"SKILL.md actualizado: archivos idénticos por SHA-256"
```

Para otro agente, **solo cambia `$destino`** a la ruta personal o de proyecto correspondiente de la tabla. No ejecutes todos los destinos si no están instalados. Esta versión de HUMENGIA contiene un `SKILL.md` principal; si en el futuro se incorporan `references/`, `scripts/` o `assets/`, se debe distribuir y verificar **la carpeta completa**, sin eliminar indiscriminadamente archivos del usuario.

**Precaución:** el hash demuestra que **dos archivos en disco coinciden**, no que el agente haya leído la versión nueva. Guarda el respaldo hasta validar el comportamiento y evita copiar sobre una instalación compartida o administrada sin autorización.

### ¿Cómo cargar la actualización local?

- **Claude Code (pestaña Code, sesión en esta computadora):** inicia una sesión nueva o vuelve a abrir la sesión después de modificar la skill. Comprueba `/humengia-review`; en CLI usa `/skills` si tu versión lo admite. La ruta local de Windows **no** actualiza sesiones SSH, cloud ni instalaciones sincronizadas desde otra cuenta.
- **Codex Desktop:** abre una sesión nueva en el proyecto, comprueba que se descubre `humengia-review` y solicita `$humengia-review`. No supongas recarga inmediata de una sesión anterior; tampoco presupongas que una skill de ChatGPT se sincroniza con la carpeta de Codex.
- **Cursor:** abre una sesión Agent nueva o reinicia/recarga la ventana si no descubre el cambio; prueba `/humengia-review`. **Si publicaste la skill como plugin de equipo**, NO basta editar `~/.cursor/skills`: sigue `Customize → Skills → Edit → Sync changes` y comprueba la publicación en la distribución de tu equipo.
- **Visual Studio 2026 + Copilot:** abre o vuelve a abrir la solución y una interacción nueva en **Copilot Chat → Agent mode**; en las versiones que lo ofrecen, comprueba la skill en el panel de Skills. La interfaz gráfica de administración depende de la versión/edición, pero la carpeta local es verificable con PowerShell.
- **VS Code + Copilot:** abre el proyecto, ejecuta **Developer: Reload Window** si no descubre el cambio, abre una sesión nueva de Agent y comprueba que se puede invocar. Si la skill fue instalada desde un plugin o marketplace, utiliza su mecanismo de actualización: copiar un archivo local no sustituye al plugin.
- **Gemini CLI (copia manual):** si usaste la carpeta `$HOME\.gemini\skills\humengia-review`, actualiza su `SKILL.md` con el procedimiento anterior. Dentro de Gemini ejecuta `/skills reload` y después `/skills list`; fuera de sesión, `gemini skills list --all`. Si instalaste con `gemini skills install` desde Git, **no presupongas autoactualización**: compara la versión, usa los comandos de gestión de tu versión o respalda y reinstala la skill desde el repositorio aprobado, respetando el mismo `--scope`. Gemini también ofrece `/skills link` para trabajar con una carpeta local; actualizar el origen enlazado y recargar no equivale a actualizar todas las instalaciones autónomas.

Referencias: [Claude Code](https://code.claude.com/docs/en/skills) · [Codex](https://developers.openai.com/codex/skills) · [Cursor](https://cursor.com/docs/skills) · [Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-agent-skills?view=visualstudio) · [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills) · [Gemini CLI](https://geminicli.com/docs/cli/skills/).

## 4. Claude Desktop — Chat/Cowork: actualización de una skill de **cuenta**

En Claude Chat/Cowork, una skill subida o creada en **Customize / Personalizar → Skills** se administra desde la cuenta. Copiar archivos a `~/.claude/skills/` **no actualiza necesariamente esa skill de cuenta**.

1. Completa el paso común y revisa qué cambió en `skills/humengia-review/SKILL.md`.
2. Abre **Claude Desktop → Customize / Personalizar → Skills** (el acceso puede aparecer dentro de **Plugins**).
3. Localiza la skill personal `humengia-review`, abre su contenido o su opción de edición y actualiza la versión **existente**. Si tu interfaz no ofrece edición/reemplazo directo para una skill importada, prepara un ZIP nuevo siguiendo [la guía de instalación](./instalacion-skills-escritorio.md#1-claude-desktop--pestaña-chat-o-cowork), revisa la opción disponible para sustituirla y evita crear dos copias indistinguibles. **No borres una versión compartida para «forzar» la actualización.**
4. Comprueba que siga habilitada, que la revisión de seguridad se haya completado si corresponde y ejecuta una conversación nueva para probarla.

**Skill compartida o publicada:** una edición personal **no implica** que una organización haya aprobado la actualización. Si se publicó en una organización, vuelve a publicarla y espera los controles de aprobación; la versión anterior permanece disponible hasta aprobar la nueva. Los destinatarios de una skill compartida pueden recibir la actualización según los controles de Claude. Consulta [ayuda oficial de Anthropic](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Skill sincronizada hacia Claude Code:** cuando Claude Code utiliza skills de `claude.ai` compatibles con la cuenta, se sincronizan al inicio de sesión y después se buscan cambios periódicamente. Verifica si la skill activa proviene de esa sincronización o de tu instalación local; no asumas que ambas copias son la misma.

## 5. ChatGPT Desktop — Chat/Work: actualización de una skill de **cuenta**

Este procedimiento **solo es aplicable cuando el espacio de trabajo ofrece Skills**. A fecha de esta guía, la ayuda de OpenAI documenta Skills para cuentas Business, Enterprise, Healthcare y Edu elegibles, sujetas a controles del espacio de trabajo.

1. Completa el paso común y revisa la versión `SKILL.md` que se desea publicar.
2. Abre **ChatGPT → Plugins → Skills**, busca la skill creada o instalada `humengia-review`.
3. Si la skill es **editable por ti**, ábrela en el **Skills editor** o solicita a ChatGPT que la modifique usando `skill-creator` y actualiza su contenido basándote en el archivo aprobado del repositorio. Verifica la versión resultante; **no basta pedir verbalmente «actualízala» sin que cambie el artefacto**.
4. Si tu modalidad solo permite **Upload from your computer** y no ofrece reemplazo de la skill existente, consulta sus opciones de administración antes de subir de nuevo. No asumas que cargar un segundo ZIP actualiza automáticamente la skill original.
5. Comprueba que esté instalada/habilitada y que haya superado los controles de seguridad o revisión requeridos. Prueba una conversación nueva.

**No confundir ChatGPT Chat/Work con Codex Desktop:** las instalaciones y sincronizaciones pueden ser distintas. **`git pull` en tu computador no actualiza por sí solo una skill subida a ChatGPT**.

Fuente: [Skills in ChatGPT — OpenAI](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## 6. Verificación obligatoria después de actualizar: tres pruebas diferentes

Para evitar declarar un resultado mayor que su evidencia, registra por cada agente:

**A. Fuente actualizada:** `git rev-parse HEAD` y PR aprobada correspondiente.

**B. Archivos o paquete desplegados:** hash SHA-256 del `SKILL.md` instalado (si es local), o comprobación del contenido y estado en la cuenta/organización. **No basta «Git dice que está actualizado»**.

**C. Uso real en agente:** inicia una conversación/sesión nueva; confirma que el agente reconoce la skill y pide una comprobación **solo lectura**:

> Invoca HUMENGIA y comprueba la aprobación de UI-1 usando DEC-004, PR #9 e Issue #8. Indica qué versión y fuentes consultaste. No modifiques archivos ni apruebes PR.

**Resultado esperado del caso de control:** UI-1 **adoptada para experimentación controlada**, **sin validación empírica general**, con evidencia de la [PR #9](https://github.com/calaluis/humengia/pull/9) y [resolución de Issue #8](https://github.com/calaluis/humengia/issues/8#issuecomment-6712647457). Si el agente no puede consultar las fuentes, debe decirlo; no se marca la comprobación como aprobada solo porque repitió la respuesta esperada.

| Estado comprobable | Interpretación correcta |
| --- | --- |
| SHA local coincide, skill no aparece en el agente | **Copia actualizada; reconocimiento pendiente** |
| Skill aparece en selector, pero no se ejecutó una revisión | **Reconocimiento verificado; ejecución pendiente** |
| Revisión ejecutada, pero sin fuentes comprobables | **Ejecución observada; aplicación normativa no verificada** |
| Regla consultada y aprobación contrastada con PR y decisión humana | **Prueba funcional de uso favorable, limitada al caso ensayado** |

**Registrar solo la evidencia necesaria:** agente y versión, ámbito (local/cuenta/proyecto/remoto), commit HUMENGIA, hash o estado de publicación, fecha, resultado de la prueba, discrepancias y próximo paso. No guardar secretos ni trasladar datos de proyectos privados a HUMENGIA. Una prueba favorable no demuestra eficacia general del marco.

## 7. Si algo falla: recuperación segura

- **`git pull --ff-only` falla:** detenerse; revisar rama y cambios locales. No ejecutar `git reset --hard` ni `git clean -fd` para «arreglar» la instalación.
- **El archivo instalado no coincide:** verificar ruta efectiva y repetir copia solo sobre la instalación autorizada. Conservar el respaldo anterior.
- **El agente sigue usando instrucciones antiguas:** iniciar sesión nueva, identificar copias duplicadas (local, proyecto, cuenta, plugin, cloud), verificar qué origen carga el agente. Evitar versiones paralelas con el mismo nombre.
- **La actualización aumenta riesgos o falla la prueba:** revertir solo la copia o versión afectada desde el respaldo, documentar el incidente y mantener el resto de agentes intactos.
- **No hay opción de editar skill de cuenta:** consultar el flujo de su producto o administración antes de eliminar o recrear. No fingir compatibilidad o actualización exitosa.

## 8. Límites y alcance de esta documentación

La guía no ejecuta ni sincroniza actualizaciones de manera automática, no sustituye controles de acceso y **no modifica ningún repositorio ajeno**. El agente debe aplicar las fuentes HUMENGIA vigentes y la evidencia real del trabajo; una instalación exitosa no es prueba de que una funcionalidad de negocio esté terminada.

**Estado de la propuesta:** instrucciones redactadas y contrastadas con fuentes del repositorio y documentación de fabricantes; **no se ha ejecutado todavía una actualización en los equipos ni en las cuentas de los agentes aquí descritos**. La PR que incorpore esta guía requiere revisión humana antes de fusionarse.
