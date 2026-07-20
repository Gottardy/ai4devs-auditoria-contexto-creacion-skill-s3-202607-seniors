# Entregable · Sesión 3 — Copilotos IA

- **Nombre / usuario:** Gabriel Melo (Gottardy-Gabriel-Melo)
- **Fecha de entrega:** 18 de julio de 2026
- **Repo auditado en la Parte A** (solo tipo/contexto, NO el código): Proyecto Backend en Python (FastAPI + CrewAI), estructurado para producción y gestionado con `uv`.

---

## 1. Hallazgos de la auditoría (Parte A)

> 3-5 cosas que el agente **no pudo inferir** del código y que tendrías que decirle explícitamente.
> Redáctalas para que otra persona las entienda sin contexto adicional. **Sin código propietario ni secretos.**

1. **Relación con Frontend Adyacente**: El backend está diseñado para conectarse y ser consumido por un frontend ubicado en una carpeta paralela (al mismo nivel jerárquico que la carpeta `/backend`). Como Claude Code se ejecutó únicamente dentro de la carpeta del backend, no pudo inferir la existencia ni la integración con este componente.
2. **Variables de Entorno Requeridas**: Aunque el proyecto utiliza variables de entorno para configurar las API Keys de los LLMs y de CrewAI, el agente no pudo determinar cuáles son obligatorias para el arranque mínimo ni el formato de los valores requeridos (por ejemplo, qué modelos de LLM específicos están soportados).
3. **Ejecución y Tooling con `uv`**: El proyecto está gestionado con el gestor de paquetes `uv`. El agente no pudo deducir las recetas o comandos específicos que se deben usar para levantar el servidor FastAPI localmente (como `uv run uvicorn app.main:app --reload`), ni el tooling de formateo/testing configurado en el proyecto.
4. **Flujos y Extensibilidad en `crew_logic.py`**: El "cerebro" del backend está concentrado en un único archivo (`crew_logic.py`). El agente no pudo inferir las convenciones específicas para agregar nuevos agentes o tareas de CrewAI (por ejemplo, qué clases heredar, qué decoradores aplicar o qué estructura de salida JSON debe respetarse).
5. **Persistencia Futura**: El sistema actual funciona como una demo y no cuenta con persistencia real (base de datos). El agente no pudo prever ni deducir los planes futuros del diseño del backend (como la futura integración con una base de datos relacional/NoSQL) ni cómo estructurar los modelos de datos para evitar romper la lógica actual.

---

## 2. SKILL.md de la skill creada (Parte B)

> Pega aquí el contenido completo de tu `.claude/skills/<nombre-skill>/SKILL.md`
> (o enlaza al archivo en tu repositorio sandbox).

```markdown
---
name: verify-gitignore
description: Verify or initialize a professional .gitignore file in the repository root containing vital security, environment, and AI agent exclusions (such as .env, .agent/*, and .skill/*) before starting any exploration or modification task.
---

# Verify Gitignore

This skill ensures that every project has a professional, secure `.gitignore` file to prevent accidental commits of API keys, credentials, local virtual environments, and agent-specific files.

**When to Use This Skill:**
"This skill is designed for manual invocation by the developer when starting a new environment or after cloning a repository, ensuring that the `.gitignore` file is correct from the very beginning."

## Step-by-Step Procedure

### 1. Check for `.gitignore` Existence
Examine the root directory of the workspace. If no `.gitignore` file exists, create one immediately.

### 2. Verify Essential Exclusions
Ensure the `.gitignore` contains the following sections and specific exclusions:

#### AI Agents & Frameworks
- `.agent/*`
- `.skill/*`
- `.claude/*`
- `!.claude/skills/verify-gitignore/SKILL.md`
- `.gemini/*`
- `openspec/`

#### Secrets & Environment
- `.env`
- `.env.local`
- `.env.development.local`
- `.env.test.local`
- `.env.production.local`
- `*.pem`
- `*.key`
- `secrets.json`

#### Python & Dependencies (FastAPI/uv)
- `__pycache__/`
- `*.py[cod]`
- `.venv/`
- `venv/`
# uv.lock removed: it must be versioned
- `.uv/`

#### IDE & OS Metadata
- `.vscode/`
- `.idea/`
- `.DS_Store`
- `Thumbs.db`

### 3. Verification and Idempotent Append
Instead of only checking the file's existence, we perform a real behavior verification:

1. **Git Verification:** Run `git check-ignore -v <file>` to confirm that the rule is active.
2. **Listing:** Run `git ls-files` to ensure that no sensitive files are tracked.
3. **Safe Append:** If the rule is missing, the script appends the line to the end of the file using a conditional command to ensure idempotency (preventing duplicate lines).
```

---

## 3. Diario de decisiones

*Skill creada:* `verify-gitignore` - Validación y creación automática de archivos `.gitignore` profesionales para prevenir la subida de secretos y directorios temporales de agentes.

*Decisiones de diseño tomadas:*
- **Priorizar existencia y seguridad:** Lo primero fue validar que el archivo físicamente exista y bloquear que se revelen las `API_KEY` o credenciales sensibles de acceso a APIs u otra información confidencial.
- **Estructuración por categorías:** Se decidió categorizar las exclusiones para que sea legible y modular (AI Agents, Secrets, Python/uv, IDE/OS).
- **Gestión de dependencias (exclusión de `uv.lock` revertida):** Tras la retroalimentación, se decidió permitir el versionado de `uv.lock` para asegurar la reproducibilidad del entorno de desarrollo.

*Qué me resultó fácil:*
- Identificar los archivos y directorios estándar que se utilizan en proyectos de Python (como `__pycache__`, `.venv`, `.env`, etc.).

*Qué me resultó ambiguo o difícil de decidir:*
- Generalizar las restricciones y exclusiones para que la skill sea útil y aplicable a cualquier otro proyecto de forma genérica, sin acoplarse únicamente al proyecto de Python actual.

*Tiempo real invertido:*
- **90 minutos en total**:
  - 20 minutos para entender la estructura de las skills de Claude Code.
  - 10 minutos para definir el contenido y alcance de cada sección de la skill.
  - 30 minutos para redactar y escribir la skill.
  - 30 minutos iterando con la IA para corregir y probar.

*Qué probarías si tuvieras más tiempo:*
- Crear un mecanismo para automatizar la ejecución de la skill como un hook de pre-commit en Git y agregar soporte para excluir automáticamente archivos específicos de otros lenguajes/frameworks (JS/TS, Go, Java).

*¿Usaste IA para crear la skill?*
- Sí. Yo definí la idea inicial, las prioridades de seguridad (bloqueo de API keys) y probé el comportamiento en local. Utilicé la IA para estructurar el contenido de forma formal, corregir errores sintácticos de la skill y sugerir categorías de exclusión adicionales.

### Resultado de la prueba (Paso 8)

- **¿Se activó cuando lo esperabas?** Sí, se le indicó de manera literal a Claude que usara la skill para verificar.
- **¿El resultado fue el que querías?** Sí. Si el archivo `.gitignore` no existía o no tenía el contenido deseado, la skill se encargó de reescribirlo por completo con todas las exclusiones necesarias configuradas.
- **Si no, ¿qué crees que falló?** Funcionó correctamente, aunque en el futuro me gustaría que la activación sea totalmente implícita ante comandos como `git add` o al iniciar el agente.
