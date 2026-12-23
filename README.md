# uno-xtreme-skill

Skill para que Claude sea árbitro y anotador del [Uno Xtreme](https://github.com/abenassi/uno-xtreme), la versión potenciada NO oficial del UNO.

## Qué hace

- Responde dudas sobre las reglas.
- Resuelve controversias y jugadas complicadas, y distingue regla escrita, variante e interpretación.
- Lleva los puntos mientras se los cantan, también por voz.

## Instalación

**App de Claude:** descargá [`uno-xtreme.skill`](https://github.com/abenassi/uno-xtreme-skill/raw/main/uno-xtreme.skill) y subilo como skill desde la configuración de Claude. Es un archivo zip: si no lo acepta, cambiale la extensión a `.zip`.

**Claude Code:**

```bash
git clone https://github.com/abenassi/uno-xtreme-skill
mkdir -p ~/.claude/skills
cp -r uno-xtreme-skill/uno-xtreme ~/.claude/skills/
```

## Qué preguntarle

- "Estamos jugando al Uno Xtreme. Somos Ana, Beto, Caro y Dani. Cortar vale -10. Anotá los puntos."
- "Ana 22, Beto menos 10, Caro 43, Dani 8."
- "Me tiraron un +4 comodín y eligieron rojo. ¿Puedo responder con un +2 azul?"
- "Beto cortó con un +2. ¿Terminó la ronda?"
- "Dani no dijo uno y ya jugaron dos. ¿Se lo puedo reclamar?"
- "Mostrame toda la historia de puntos de Caro."

## Reglas

El reglamento completo está en [abenassi/uno-xtreme](https://github.com/abenassi/uno-xtreme). Si hay diferencias, vale ese texto. Los huecos que la skill interpreta están marcados como tales en [`SKILL.md`](uno-xtreme/SKILL.md).

UNO es una marca de Mattel. Este proyecto no es oficial ni está afiliado a Mattel.
