# 1. Motivación: El "Tech Lead" Virtual
Como desarrollador, soy consciente de que la reducción de calidad del software es inevitable: la calidad del código tiende a degradarse sin una supervisión constante. En este proyecto, donde la importancia de la Clean Architecture es crítica, es fácil caer en antipatrones como acoplar lógica de negocio a la UI o tomar atajos técnicos por fatiga.

En un entorno corporativo, un Tech Lead rechazaría la Pull Request (PR) forzando una corrección. Al trabajar en solitario, decidí clonar ese rol utilizando Inteligencia Artificial.

### 💡 Objetivo: No quería un linter estático que validara sintaxis. Necesitaba un agente capaz de entender el contexto arquitectónico y decirme: "Oye, estás violando el Principio de Responsabilidad Única (SRP) en este módulo".

# 2. La Arquitectura del Bot ("Gemini Reviewer")
He creado una pipeline de CI/CD personalizada que actúa como un guardián de calidad 24/7. Ningún código llega a la rama main sin pasar por esta auditoría automatizada.

# 🛠️ El Stack Tecnológico
## 🧠 Cerebro: Google Gemini 3.0 Flash

Seleccionado específicamente por su extensa ventana de contexto (ideal para leer diffs grandes) y su baja latencia.

## 💪 ¿Como?: GitHub Actions
Orquestador del proceso de integración continua.

# 3. Flujo de Trabajo (Pipeline Workflow)
El proceso es totalmente automático, transparente y sigue una arquitectura basada en eventos:

### ⚡ Trigger: Al abrir o actualizar una PR, GitHub Actions inicia el job de revisión.

### 🔍 Un script dedicado aísla los cambios precisos mediante git diff.

### No se envía todo el código base a la IA, solo el contexto relevante para ahorrar tokens y mejorar la precisión.

# ⚖️ El Juicio (System Prompting): Esta es la clave del sistema. La IA no "opina" libremente; sigue un System Prompt de ingeniería estricto diseñado para emular a un Senior Flutter Architect. Busca específicamente:

### Domain Leaks: Fugas de lógica de negocio hacia la capa de Presentación.

### Seguridad: Errores como force unwrapping (!) inseguros.

### Code Smells: Implementaciones "falsas" o valores hardcodeados.

🛡️ El Veredicto: El bot comenta en la PR en tiempo real, asigna un Architectural Health Score (0-10) y, si la puntuación es insuficiente, bloquea el merge automáticamente.

# 4. Caso de Estudio: PR #29 (Prueba de Robustez)
Para validar la fiabilidad del sistema, sometí al agente a una prueba de estrés intencionada en la [PULL REQUEST #29](https://github.com/rubenOrtz/Electrics-App/pull/29), introduciendo deuda técnica y errores graves.

### ❌ Input (Código Defectuoso)
Error de sintaxis: Inyección de caracteres aleatorios (kdmsksall).

### Moví la lógica de configuración de temas directamente al archivo main.dart, rompiendo la separación de capas.

## ✅ Output (Respuesta del Agente)
**En menos de 30 segundos, el bot rechazó la PR con un Score de 2/10.**

Lo más destacable no fue la detección del error de sintaxis, sino la profundidad del análisis arquitectónico:

🤖 Comentario del Bot: "**Estás mezclando Infraestructura con UI. Mueve esa lógica a un ThemeCubit. Violación del Principio de Responsabilidad Única.**"