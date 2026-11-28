# Instalar HUMENGIA como skill en aplicaciones de escritorio

**Guía para personas · Windows 11 / PowerShell · Revisión de información: 28-11-2026**

Esta guía acompaña a [HUMENGIA como Agent Skill](../skills/humengia-review/SKILL.md) y a la [guía general de uso](./guia-uso-skill-humengia.md). **Documentar una instalación no significa que haya sido ejecutada**. Los pasos siguientes se contrastaron con las referencias públicas de los fabricantes, pero la instalación efectiva en cada aplicación y cuenta sigue pendiente de prueba.

## Antes de comenzar: qué se está instalando

La skill se llama **`humengia-review`** y su archivo principal es `skills/humengia-review/SKILL.md`. Enseña al agente a consultar y aplicar las fuentes HUMENGIA, no contiene los documentos completos ni acceso implícito a GitHub.

Hay dos mecanismos diferentes:

- **Interfaz gráfica / cuenta:** en ChatGPT y en el chat de Claude Desktop, cuando la cuenta admite skills, se carga desde el apartado de habilidades de la aplicación.
- **Carpeta local:** en agentes de programación como Claude Code, Codex, Cursor y Copilot, se copia una carpeta `humengia-review` que contiene `SKILL.md` a la ubicación que reconoce el agente.

**Importante:** Claude Desktop (chat), Claude Code (pestaña Code), ChatGPT Desktop (Chat/Work) y Codex (vista Codex) **no son la misma superficie**. Que la skill funcione en una no prueba su carga en otra; tampoco basta agregar HUMENGIA como carpeta de un proyecto.

## Paso 0. Obtener una copia confiable y el commit usado

1. Abre [el repositorio HUMENGIA](https://github.com/calaluis/humengia). Tras integrar esta propuesta, usa `main`; si estás probando la PR documental antes de fusionarla, selecciona su rama **`docs/humengia-agent-skill-guia-personas`**.
2. Elige **Code → Download ZIP** y descomprime en una carpeta local; o utiliza Git:

   ```powershell
   git clone https://github.com/calaluis/humengia.git
   cd humengia
   git rev-parse HEAD
   ```

3. Comprueba que existe `skills/humengia-review/SKILL.md`. Anota el commit. Durante la revisión de esta PR, `main` todavía no incluye necesariamente la skill: **no afirmes que una descarga de `main` ya la contiene**.

Desde aquí, los comandos PowerShell suponen que **estás en la raíz de la copia HUMENGIA que contiene el archivo**. Si prefieres instalar mediante el Explorador de archivos, copia la carpeta `skills/humengia-review` completa a la ruta indicada en cada apartado.

## 1. Claude Desktop — pestaña Chat o Cowork

**Tipo:** carga desde la interfaz gráfica de Claude, vinculada a la cuenta; **no** se instala copiando en `~/.claude/skills/` para el chat o Cowork.

1. Prepara un ZIP de la carpeta `humengia-review` (instrucciones abajo).
2. Abre **Claude Desktop** e inicia sesión.
3. En la barra lateral, abre **Customize / Personalizar → Skills / Habilidades**.
4. Pulsa **+ → Create skill / Crear habilidad → Upload a skill / Subir habilidad**. Los nombres pueden variar por idioma o revisión de la interfaz.
5. Selecciona `humengia-review.zip`, confirma la incorporación y **activa la habilidad** si está desactivada.
6. Abre una conversación nueva y solicita: «Usa humengia-review para revisar un issue e identifica las fuentes HUMENGIA que realmente consultaste».

**Crear el ZIP correctamente desde PowerShell**, estando en la raíz de HUMENGIA:

```powershell
$origen = Resolve-Path "skills/humengia-review"
$zip = Join-Path (Get-Location).Path "humengia-review.zip"
Compress-Archive -LiteralPath $origen.Path -DestinationPath $zip -Force
```

Al abrir el ZIP debe verse **`humengia-review/SKILL.md`**, no un `SKILL.md` suelto en la raíz, ni toda la carpeta del repositorio.

**Requisito:** la cuenta debe permitir skills; los administradores pueden deshabilitar la función. Los skills habilitados para la cuenta también pueden aparecer en otras superficies de Claude conectadas a ella, pero **la sincronización y el ámbito efectivo deben comprobarse**.

Fuentes: [Claude: usar skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) y [crear/empacar un skill](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills).

## 2. Claude Code — pestaña Code de Claude Desktop (o terminal)

**Tipo:** carpeta personal local, cuando el trabajo corre en este equipo. No confundir con subir un ZIP al chat de Claude.

1. Abre **PowerShell** en la copia HUMENGIA.
2. Instala la carpeta en el perfil de Windows:

   ```powershell
   $destino = Join-Path $HOME ".claude/skills/humengia-review"
   New-Item -ItemType Directory -Force -Path $destino | Out-Null
   Copy-Item "skills/humengia-review/SKILL.md" -Destination $destino -Force
   Test-Path (Join-Path $destino "SKILL.md")
   ```

3. Abre **Claude Desktop → Code** (o Claude Code en terminal), selecciona un proyecto **local** y comienza una sesión nueva.
4. En el cuadro de instrucciones escribe `/humengia-review` y solicita revisar una PR. Verifica que aparece en el selector de `/` y que cita documentos y evidencia que realmente puede leer.

**Por proyecto:** coloca el mismo archivo en `<repositorio>/.claude/skills/humengia-review/SKILL.md`. Esto no aplica automáticamente a otros repositorios.

**Atención a las sesiones remotas:** en Code con conexión SSH, la ruta `~/.claude/skills/` es la del **servidor remoto**; una copia en tu PC no implica que la sesión remota la tenga. Cowork y sesiones cloud cargan principalmente skills habilitadas en la **cuenta** de Claude, no necesariamente la carpeta personal de tu equipo.

Fuentes: [Claude Code Skills](https://code.claude.com/docs/en/skills) y [Claude Code Desktop](https://code.claude.com/docs/en/desktop).

## 3. ChatGPT Desktop — Chat y Work

**Tipo:** instalación de una skill desde el directorio de ChatGPT **solo si la cuenta/organización tiene habilitada esa función**. No hay una ruta de Windows equivalente a `~/.claude/skills/` que instale automáticamente una skill en el chat de ChatGPT.

1. Abre la aplicación **ChatGPT Desktop** (nueva) e inicia sesión.
2. En la barra lateral, entra a **Plugins → Skills**.
3. Pulsa **Add / Agregar → Upload from your computer / Subir desde el equipo**.
4. Selecciona el paquete de `humengia-review` preparado en el paso 1 (el ZIP con la carpeta y `SKILL.md`; sigue el formato que solicite el diálogo).
5. Revisa la evaluación de seguridad y confirma que queda **instalada**; si aparece *Needs Review*, atiende la revisión; si aparece *Blocked*, no está disponible.
6. En un chat compatible, invoca la skill por su nombre (o selecciónala con `@` cuando el selector esté disponible) y exige una fuente y evidencia concreta en su respuesta.

**Disponibilidad comprobada en documentación oficial a esta fecha:** ChatGPT Skills está documentado para cuentas **Business, Enterprise, Healthcare y Edu elegibles**, con controles de la organización. No se debe asumir que una cuenta personal Free, Go, Plus o Pro tiene la misma opción. Si **Plugins → Skills → Add** no aparece, **no se puede afirmar que está instalada**.

**Alternativa sin acceso a Skills:** agregar instrucciones HUMENGIA en un Proyecto y usar archivos o conectores autorizados. Es una configuración diferente: **no instala la Agent Skill** y no garantiza lectura de una carpeta local por la app.

La aplicación nueva reúne Chat, Work y Codex, pero **instalar una skill para ChatGPT no demuestra que Codex la cargue desde la misma ubicación**.

Fuentes: [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) y [nueva aplicación de escritorio](https://help.openai.com/en/articles/20001276-moving-to-the-new-chatgpt-desktop-app).

## 4. Codex Desktop — vista Codex de ChatGPT

**Tipo:** skill de desarrollo en el perfil de Windows; no requiere usar el diálogo de Skills de ChatGPT para seguir el procedimiento local.

1. Abre PowerShell en HUMENGIA.
2. Copia `SKILL.md` en la ruta personal que reconoce Codex:

   ```powershell
   $destino = Join-Path $HOME ".agents/skills/humengia-review"
   New-Item -ItemType Directory -Force -Path $destino | Out-Null
   Copy-Item "skills/humengia-review/SKILL.md" -Destination $destino -Force
   Test-Path (Join-Path $destino "SKILL.md")
   ```

3. Abre **ChatGPT Desktop → Codex**, selecciona un repositorio local e inicia una sesión nueva.
4. Solicita: «Usa `$humengia-review` para revisar el estado actual de esta PR sin modificar nada». Cuando tu interfaz ofrezca selección de skills, comprueba que la reconoce.

**Por proyecto:** `<repositorio>/.agents/skills/humengia-review/SKILL.md`. Una skill ubicada solo en el perfil local no se debe presumir presente en otra máquina, contenedor o entorno remoto.

Fuente: [Codex: crear y usar skills](https://learn.chatgpt.com/docs/build-skills).

## 5. Cursor — editor de escritorio

**Tipo:** instalación local, reconocida por el Agent de Cursor.

1. Copia `humengia-review` al directorio personal **`%USERPROFILE%\.cursor\skills\`** o usa PowerShell:

   ```powershell
   $destino = Join-Path $HOME ".cursor/skills/humengia-review"
   New-Item -ItemType Directory -Force -Path $destino | Out-Null
   Copy-Item "skills/humengia-review/SKILL.md" -Destination $destino -Force
   ```

2. Abre **Cursor**; en la barra lateral, abre **Customize → Skills** y busca `humengia-review`.
3. Abre **Agent chat**, escribe `/humengia-review` cuando aparezca en el selector y pide una revisión concreta.

**Por proyecto:** `.cursor/skills/humengia-review/SKILL.md` o `.agents/skills/humengia-review/SKILL.md`. Copiar archivos localmente no publica la skill en el marketplace de Cursor. Para usar skills personales en **Cloud Agents**, el producto ofrece **Settings → Agents → Sync Skills for Cloud Agents** solo para las carpetas que admite su sincronización; no asumir que una copia local está en la nube.

Fuente: [Cursor: Agent Skills](https://cursor.com/docs/skills).

## 6. Visual Studio 2026 — GitHub Copilot Agent (Windows)

**Requisitos documentados:** Visual Studio 2026 **18.5 o superior** y suscripción GitHub Copilot. No equiparar esta capacidad con versiones anteriores.

1. Abre PowerShell en HUMENGIA y copia:

   ```powershell
   $destino = Join-Path $HOME ".copilot/skills/humengia-review"
   New-Item -ItemType Directory -Force -Path $destino | Out-Null
   Copy-Item "skills/humengia-review/SKILL.md" -Destination $destino -Force
   ```

2. Abre **Visual Studio 2026**, tu solución y **Copilot Chat** en **Agent mode**.
3. Pide que revise un cambio con HUMENGIA. Cuando se activa una skill, Copilot puede mostrar que la está aplicando.

**Por solución/repositorio:** `.github/skills/humengia-review/SKILL.md`. El panel de creación/administración gráfica de Skills está documentado para **Visual Studio 2026 Insiders**, no debe presentarse como disponible en toda instalación estable.

Fuente: [Microsoft Learn: Agent Skills en Visual Studio](https://learn.microsoft.com/en-us/visualstudio/ide/copilot-agent-skills?view=visualstudio).

## 7. Visual Studio Code — GitHub Copilot (Agent mode)

1. Abre PowerShell en HUMENGIA y copia a `%USERPROFILE%\.copilot\skills\humengia-review\SKILL.md` (puedes usar el mismo comando del apartado Visual Studio).
2. Abre **Visual Studio Code**, habilita **GitHub Copilot**, abre el repositorio y utiliza el **modo Agent**.
3. En la vista de personalizaciones o de skills de tu versión, comprueba que `humengia-review` se descubre. Solicita una revisión con fuentes y evidencias.
4. Para compartir la skill con un equipo en ese repositorio, utiliza `.github/skills/humengia-review/SKILL.md`.

Las versiones recientes de VS Code permiten buscar e instalar habilidades desde el editor de personalizaciones y marketplaces; **no implica que HUMENGIA esté publicado en alguno**. Si no está allí, usa la copia manual.

Fuente: [VS Code: Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills).

## 8. Gemini CLI — alternativa de terminal (no confundir con Gemini web)

Gemini CLI no es, por sí mismo, el mismo flujo de instalación que una aplicación de chat de escritorio. Si ya lo utilizas en la terminal de Windows, admite el estándar Agent Skills:

```powershell
gemini skills install https://github.com/calaluis/humengia.git --path skills/humengia-review --scope user
gemini skills list --all
```

También puedes copiar la skill a `%USERPROFILE%\.gemini\skills\humengia-review\SKILL.md`. En una sesión interactiva comprueba `/skills list` y, si hace falta, `/skills reload`. **No usar `--consent` para saltar la comprobación de confianza sin revisar el contenido.**

Fuente: [Gemini CLI: Agent Skills](https://geminicli.com/docs/cli/skills/).

## 9. Verificación mínima después de instalar: demostrar, no suponer

Para cada aplicación en la que una persona instale HUMENGIA:

1. **Instalación:** anotar aplicación, versión si se conoce, cuenta o equipo, ruta o interfaz utilizada y commit de HUMENGIA instalado.
2. **Descubrimiento:** observar que el agente reconoce `humengia-review`, no solo que el archivo existe en disco.
3. **Activación:** pedir una revisión real y verificar que usa las reglas vigentes con documento y sección. **No basta** que el agente diga «estoy usando HUMENGIA».
4. **Acceso:** comprobar que puede abrir las fuentes HUMENGIA y la evidencia real del issue/PR; si no, la revisión debe indicar *no verificado*.
5. **Conducta:** confirmar que no confunde CI con capacidad de usuario (UI-1), ni aprueba una decisión por su cuenta, ni inventa el estado de una PR.
6. **Registro:** dejar el resultado en una issue, PR o reporte existente. Una prueba de instalación **no valida la eficacia general** de HUMENGIA.

### Lista rápida de comprobación

| Aplicación | Skill visible | Fuentes consultadas | Prueba en la aplicación | Estado |
| --- | --- | --- | --- | --- |
| Claude Desktop (Chat/Cowork) | Por comprobar | Por comprobar | Por ejecutar | Pendiente |
| Claude Code Desktop (Code) | Por comprobar | Por comprobar | Por ejecutar | Pendiente |
| ChatGPT Desktop (Chat/Work) | Según cuenta | Por comprobar | Por ejecutar | Pendiente |
| Codex Desktop | Por comprobar | Por comprobar | Por ejecutar | Pendiente |
| Cursor | Por comprobar | Por comprobar | Por ejecutar | Pendiente |
| Visual Studio + Copilot | Según versión | Por comprobar | Por ejecutar | Pendiente |
| VS Code + Copilot | Según versión | Por comprobar | Por ejecutar | Pendiente |
| Gemini CLI | Por comprobar | Por comprobar | Por ejecutar | Pendiente |

## 10. Desinstalar, actualizar y limitaciones

**Actualización paso a paso para cada agente:** [guía para actualizar HUMENGIA sin perder trazabilidad](./actualizar-skill-humengia.md). Distingue instalaciones de cuenta de las locales, registra versiones y comprueba que el agente cargó realmente la nueva skill.


- **Skills locales:** elimina **solo** la carpeta `humengia-review` de la ubicación elegida, nunca las carpetas generales de configuración de otro agente. Para actualizar, revisa los cambios en el repo y vuelve a copiar el paquete; después verifica reconocimiento y comportamiento.
- **Skills de cuenta:** utiliza el mecanismo de edición o actualización que ofrezca tu producto, comprueba la versión instalada y su estado de aprobación. No elimines una habilidad compartida por defecto ni presupongas actualización mediante `git pull`.
- **Conflictos:** dos skills del mismo nombre en carpetas distintas pueden tener precedencia definida por el agente. Verifica **qué versión se activó**.
- **Seguridad:** no concedas permisos de acceso a secretos, producción o repositorios privados simplemente por instalar la skill. Mantén las políticas del proyecto y las autorizaciones humanas según DEC-002.
- **Resultados y reglas:** según [DEC-002](../decisiones/DEC-002-delegacion-revision-humano-ia.md) la evidencia debe corresponder a la afirmación revisada; y según [DEC-004/UI-1](../decisiones/DEC-004-aceptacion-funcional-interfaz.md) una capacidad de usuario con interfaz no se considera terminada solo porque su backend o sus pruebas técnicas funcionen.

**Estado final de este documento:** instrucciones contrastadas con documentación oficial; **instalaciones reales no ejecutadas ni verificadas en el equipo de ningún usuario**. El responsable humano debe revisar esta ampliación dentro de la PR documental antes de integrarla.
