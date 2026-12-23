# uno-xtreme-skill

Una skill para que tu agente de IA sea árbitro y anotador del **Uno-Xtreme**: responde dudas de reglas, resuelve controversias y lleva los puntos mientras se los cantan.

> Proyecto de fans, gratuito y **no oficial**, sin afiliación con Mattel. [Ver aviso](#aviso-legal).

## Instalar en Claude (2 pasos)

1. **[Descargá uno-xtreme.zip](https://github.com/abenassi/uno-xtreme-skill/raw/main/uno-xtreme.zip)**. No lo descomprimas.
2. Entrá a **[claude.ai/customize/skills](https://claude.ai/customize/skills)**, tocá **+** → **Create skill** → **Upload a skill** y elegí el archivo.

Listo. Abrí un chat nuevo y escribí: *"Estamos jugando al Uno-Xtreme, anotá los puntos"*.

<details>
<summary>¿No te aparece la opción?</summary>

- Si en el menú ves **Plugins** en lugar de **Customize**: entrá a [claude.ai/plugins](https://claude.ai/plugins) → **Add** → **Upload plugin** y subí el mismo archivo.
- Revisá que la creación de archivos y ejecución de código esté activada en **Settings → Capabilities**.
- Si tu cuenta es de una empresa, puede que un administrador tenga que habilitar las skills.

</details>

## Instalar en otros agentes

Claude Code, Codex, Cursor, Gemini CLI y otros, con [Node.js](https://nodejs.org) instalado:

```bash
npx skills add abenassi/uno-xtreme-skill -g
```

¿Tu agente no usa skills? Pegale en el chat el contenido de [`SKILL.md`](uno-xtreme/SKILL.md).

## Qué preguntarle

- "Somos Ana, Beto, Caro y Dani. Cortar vale -10. Anotá: Ana 22, Beto menos 10, Caro 43, Dani 8."
- "Me tiraron un +4 comodín y eligieron rojo. ¿Puedo responder con un +2 azul?"
- "Beto cortó con un +2. ¿Terminó la ronda?"
- "Dani no dijo uno y ya jugaron dos. ¿Se lo puedo reclamar?"
- "Mostrame toda la historia de puntos de Caro."

## De dónde salen las reglas

Del repositorio original, **[abenassi/uno-xtreme](https://github.com/abenassi/uno-xtreme)** ([versión para leer](https://abenassi.github.io/uno-xtreme/)). Son reglas caseras que un grupo de argentinos empezó a desarrollar en Nueva Zelanda en 2008 y publicó en GitHub el 18 de agosto de 2018. Si algo difiere, vale ese texto.

## Aviso legal

UNO® es una marca de Mattel. Este proyecto no es de Mattel ni está afiliado, patrocinado, autorizado o avalado por Mattel. No reclamamos ningún derecho sobre la marca.

"Uno-Xtreme" es el nombre de estas reglas caseras; no es el producto UNO Extreme de Mattel.

## Licencia

Esta skill se publica bajo [CC BY 4.0](LICENSE): podés usarla, compartirla y adaptarla, incluso con fines comerciales, si citás a Agustín Benassi y el grupo de Uno-Xtreme, enlazás a este repositorio e indicás tus cambios. La licencia no cubre marcas de terceros.
