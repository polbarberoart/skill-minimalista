# skill-minimalista

Skill para agentes de programación que previene la sobreingeniería: lo mínimo
viable y correcto, y crecer cuando aparezca la necesidad.

Formato estándar de Agent Skills (una carpeta con `SKILL.md`), así que sirve en
Claude Code y en Google Antigravity sin cambios.

## Instalación

Clona el repo una vez y enlaza la carpeta `minimalista/` donde la busca cada
herramienta; un `git pull` la actualiza en todas.

Windows (unión de directorios, sin permisos de administrador):

```
git clone https://github.com/polbarberoart/skill-minimalista.git C:\Repos\skill-minimalista
mklink /J "%USERPROFILE%\.claude\skills\minimalista" C:\Repos\skill-minimalista\minimalista
mklink /J "%USERPROFILE%\.gemini\config\skills\minimalista" C:\Repos\skill-minimalista\minimalista
```

macOS / Linux:

```
git clone https://github.com/polbarberoart/skill-minimalista.git ~/src/skill-minimalista
ln -s ~/src/skill-minimalista/minimalista ~/.claude/skills/minimalista
ln -s ~/src/skill-minimalista/minimalista ~/.gemini/config/skills/minimalista
```

| Herramienta | Carpeta global |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Antigravity | `~/.gemini/config/skills/` (versiones anteriores: `~/.gemini/antigravity/skills/`; [docs](https://antigravity.google/docs/skills.md)) |

En Antigravity, comprueba en el panel *Customizations* que la skill aparece.

## Uso

Puede cargarse sola por su descripción, pero eso no es fiable. Lo fiable es que
el flujo del proyecto la pida en cada paso. Para integrarla en un proyecto, pega
esto a tu agente:

```
Lee la skill "minimalista" y el CLAUDE.md o AGENTS.md de este proyecto.
Integra la skill en el flujo de trabajo que ya describe el fichero, en el paso
que corresponda a cada momento (no como sección suelta al final):
- al diseñar o planificar, antes de aprobar el plan: modo diseño;
- al implementar, si aparece un caso no previsto que exige maquinaria propia o
  multiplica la tarea: modo implementar;
- antes de abrir un PR o dar el trabajo por terminado: modo revisión, con su
  tabla de hallazgos en la descripción si hubo recortes o descartes.
Si el proyecto no describe un flujo, añade una sección "Minimalismo" con esos
tres puntos. Añade también como regla del proyecto: "un caso límite lleva código
o test solo si nombra una consecuencia concreta". Enséñame el diff antes de
guardarlo.
```

También se puede pedir directamente: "revisa este diff con la skill minimalista".

## Licencia

MIT.
