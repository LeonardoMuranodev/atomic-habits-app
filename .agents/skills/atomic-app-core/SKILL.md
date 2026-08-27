---
name: habit-rpg-core
description: Reglas de negocio y arquitectura para la aplicación Habit Tracker RPG. Úsalo siempre que modifiques la lógica de hábitos, experiencia (XP), niveles o rachas.
---

# Habit Tracker RPG - Core Logic

## Contexto del Proyecto
Es un clon de HabitNow pero con mecánicas RPG. Backend y Frontend unificados en Remix (React Router Framework Mode). Base de datos en PostgreSQL (Supabase).

## Reglas de Arquitectura
1. **Acceso a Datos (Loaders/Actions):** Todo acceso a la base de datos debe ocurrir EXCLUSIVAMENTE en los `loaders` (GET) y `actions` (POST/PATCH/DELETE) de Remix. Nunca usar `fetch` directo desde el cliente hacia la base de datos.
2. **Validación:** El payload de los `actions` debe parsearse con la librería `Zod`. Si la validación falla, retornar un JSON con `{ errors: z.inferFormattedError() }` y status 400.
3. **Mecánica RPG (Reglas estrictas):**
   - Completar un hábito suma XP (Experiencia) y Monedas.
   - Fallar un hábito diario resta HP (Salud).
   - Los cálculos de nivel (Level Up) deben ocurrir en el servidor y actualizarse en una transacción SQL (usando `BEGIN` y `COMMIT` vía el paquete `pg`) para evitar condiciones de carrera.