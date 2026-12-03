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

Se carga sola al diseñar, implementar o revisar. También se puede pedir
directamente: "revisa este diff con la skill minimalista".

## Licencia

MIT.
