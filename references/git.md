## Trigger: "okk commit"

Si el usuario escribe "okk commit":

1. Verificar gobernanza; si no existe, sugerir `okk init`.
2. `git status`, clasificar governance/código y revisar `.gitignore`.
3. Detección de secretos (mismas reglas que `okk push`).
4. Mostrar resumen y preguntar qué commitear: governance, código, ambos o no.
5. Pedir mensaje o sugerirlo.
6. `git add` solo archivos específicos; nunca `git add .`.
7. `git commit`.
8. **No** hacer `git fetch`, no verificar el remoto ni ejecutar `git push`; recordar que el push queda pendiente con `okk push`.

---

## Trigger: "okk push"

If the user types "okk push":

1. Verify governance files exist
2. If they do NOT exist → inform and suggest `okk init`
3. If they DO exist → proceed with commit flow:

### Commit Flow

1. **`git fetch origin`** (silently update remote refs)
2. **Check if behind remote:**
   - Run `git rev-list --count HEAD..@{u}` to get behind count (rama actual; si no tiene upstream, omitir este chequeo)
   - If **behind > 0** → Show warning:
     ```
     ⚠️ Estás [N] commits behind origin/<branch>
     ¿Quieres hacer pull antes de commitear?
     1. Sí, hacer pull
     2. No, continuar sin pull
     ```
     - If user selects **Sí** → Run `git pull`
       - If **conflict** → STOP and warn:
         ```
         ❌ Hay conflictos de merge.
         Resuélvelos manualmente con 'git pull' y luego vuelve a ejecutar 'okk push'.
         ```
       - If **success** → Continue to step 3
     - If user selects **No** → Continue to step 3
   - If **behind = 0** → Continue silently to step 3
3. Run `git status` and capture output
4. **Check `.gitignore` exists and review its contents**
5. Classify modified files:
   - **Governance:** `progress.md`, `AGENTS.md`, `history.md`, `Proyecto *.md`, `docs/planes/*.md`
   - **Code:** All other files (src/, tests/, etc.)
6. **Secret detection — scan for sensitive files:**

> [!warning] Security: Secret detection
> Before staging files, check if any match these patterns:
> - `.env*`, `.env.local`, `.env.production`
> - `*.key`, `*.pem`, `*.p12`, `*.jks`, `*.keystore`
> - `credentials.*`, `secrets.*`, `*secret*`
> - `appsettings.*.json` (if contains connection strings)
> - `docker-compose*.yml` (if contains passwords)
> - Any file matching: `password`, `token`, `api_key`, `secret`
>
> **If any match:** Show a WARNING to the user and ask for explicit confirmation before staging.

7. Show summary:

```
📝 Governance (3 archivos):
- progress.md (modificado)
- AGENTS.md (modificado)
- history.md (modificado)

💻 Código (5 archivos):
- src/Services/PaymentService.cs (nuevo)
- src/Controllers/WebhookController.cs (modificado)
- tests/PaymentTests.cs (nuevo)

⚠️ Sensitive files detected (0):
- (none)
```

8. Ask: **¿Qué quieres commitear?**

| Option | Description |
|--------|-------------|
| **1. Governance** | Only MD files |
| **2. Código** | Only source files |
| **3. Ambos** | Governance + code |
| **4. No** | Cancel |

9. If user selects 1, 2, or 3 → ask: **¿Mensaje de commit?**
   - Option A: User types custom message
   - Option B: Press Enter for auto-suggested message based on modified files

10. Execute **with specific files only**:
    - `git add <list-of-specific-files>`
    - `git commit -m "[message]"`

> [!danger] Never use `git add .`
> Always stage files explicitly by name. Never use `git add .` or `git add -A` to avoid committing secrets, build artifacts, or unintended files.

11. Show result: `✅ Commit realizado: [hash]`

### Push Flow

12. Check if remote `origin` is configured:
    - Run `git remote get-url origin`
    - **If remote does NOT exist** → Ask: "No hay remote configurado. ¿Quieres crear el repo en GitHub?"
      - **Sí** → Check if `gh` is installed (`gh --version`)
        - If `gh` installed → Execute: `gh repo create {{PROJECT_NAME}} --private --source=. --remote=origin --push`
        - If `gh` NOT installed → Warn: "Necesitas instalar GitHub CLI o configurar el remote manualmente:\n`git remote add origin <URL>`"
      - **No** → End (local commit saved)
    - **If remote EXISTS** → Ask: "¿Quieres push a origin?"
      - **Sí** → Execute `git push`
      - **No** → End

### Auto-Suggested Messages

| Scenario | Message |
|----------|---------|
| Only governance | `docs: update governance files` |
| Only code | `feat: [based on files modified]` |
| Both | `feat: [code summary] + docs: governance update` |
| Custom | User provides the message |

### Example Interaction

```
USUARIO: okk push

AI: 📝 Governance (2 archivos):
    - progress.md (modificado)
    - AGENTS.md (modificado)

    💻 Código (3 archivos):
    - src/Services/PaymentService.cs (nuevo)
    - src/Controllers/WebhookController.cs (modificado)
    - tests/PaymentTests.cs (nuevo)

    ¿Qué quieres commitear?
    1. Governance
    2. Código
    3. Ambos
    4. No

USUARIO: 3

AI: ¿Mensaje de commit? (o Enter para sugerencia automática)

USUARIO: [Enter]

AI: git add src/Services/PaymentService.cs src/Controllers/WebhookController.cs tests/PaymentTests.cs progress.md AGENTS.md history.md
    git commit -m "feat: payment service + governance update"
    ✅ Commit realizado: abc1234

    ¿Quieres push a origin?
    1. Sí, hacer push
    2. No, solo commit local

USUARIO: 1

AI: git push
    ✅ Push realizado a origin/<branch>
```
