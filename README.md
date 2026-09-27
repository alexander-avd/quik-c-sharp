# quik-c-sharp

Portable OpenCode skill for programming **QUIK** from **C#** (and for writing the
QLUA Lua bridge that QUIKSharp-style clients rely on).

```
your C#/dotnet app → Lua bridge inside QUIK (TCP, JSON commands) → QUIK → MOEX
                       QuikSharp protocol                 QLUA API
```

`SKILL.md` is auto-discovered by OpenCode when this folder is placed at
`~/.config/opencode/skills/quik-c-sharp/` (global) or referenced through the
`skills` array in any `opencode.json` (project scope):

```jsonc
{
  "skills": ["C:/path/to/quik-c-sharp"]
}
```

This skill is deliberately **portable**: QUIK domain knowledge (classes, order
book semantics, FORTS limits, sessions, QUIKSharp command map, QLUA functions)
that is useful in *any* QUIK project. Project-specific conventions (a particular
repo's bots, its engine classes, its launch scripts) belong to a small
project-local skill inside that repo, not here.

## Install / update

```bat
mkdir "%USERPROFILE%\.config\opencode\skills" 2>nul
cd /d "%USERPROFILE%\.config\opencode\skills"
git clone https://github.com/alexander-avd/quik-c-sharp.git quik-c-sharp
```

Update: `git -C "%USERPROFILE%\.config\opencode\skills\quik-c-sharp" pull`.

## Layout

```text
SKILL.md                  when to use, architecture, non-negotiable facts
references/quik-api.md    QUIKSharp C# command map, QLUA functions, data structures, callbacks
references/quik-patterns.md  portable coding patterns: engine loop, DOM walk, FORTS cash/GO, sessions
```