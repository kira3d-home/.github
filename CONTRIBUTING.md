# Flujo de trabajo — kira3d-home

## 1. Crear la incidencia primero

Antes de escribir código, abre un issue en el repo correspondiente:
- **github.com/kira3d-home/\<repo\>/issues/new**
- Elige el template: 🐛 Bug / ✨ Feature / 🔧 Mejora
- Completa la descripción y guarda

El issue aparece automáticamente en el tablero [Incidencias](https://github.com/orgs/kira3d-home/projects/1).

## 2. Desarrollar

Trabaja en `main` directamente (proyectos pequeños) o en una rama:
```bash
git checkout -b fix/descripcion-corta
```

## 3. Commit referenciando el issue

El commit debe mencionar el número del issue para vincularlo:

```bash
# Cierra el issue automáticamente al hacer merge a main
git commit -m "fix: corregir token HA que expira - closes #12"
git commit -m "feat: agregar endpoint /recordatorio con fecha - closes #7"
git commit -m "chore: actualizar pyatv a 0.17.1 - closes #15"

# Solo vincular sin cerrar (útil si el issue tiene varios commits)
git commit -m "fix: primer paso de la corrección - refs #12"
```

## 4. Push → deploy automático

```bash
git push
```

GitHub Actions valida y deploya. El issue se cierra y se mueve a **Done** en el tablero.

## Tipos de commit

| Prefijo | Cuándo usarlo |
|---|---|
| `fix:` | Corrige un bug |
| `feat:` | Nueva funcionalidad |
| `chore:` | Mantenimiento, deps, config |
| `docs:` | Solo documentación |
| `refactor:` | Refactoring sin cambio de comportamiento |

## Palabras clave para cerrar issues

`closes`, `fixes`, `resolves` + `#número` — funcionan todas igual.
