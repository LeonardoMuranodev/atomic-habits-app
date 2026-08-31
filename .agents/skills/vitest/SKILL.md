---
name: vitest
description: Reglas básicas de Vitest aplicadas a la lógica RPG.
---
# Vitest Rules

1. **Prohibido tests de UI**: Quedan estrictamente prohibidos los tests que aserten sobre el DOM o la UI; no estamos testeando renderizados.
2. **Exigencia de Mocks de BD**: Todo acceso a los modelos o loaders/actions debe estar "mockeado", nunca testear contra una Supabase viva en los tests unitarios.
3. **Testear Lógica RPG Exclusivamente**: Vitest está reservado para testear el "motor RPG" (cálculo de experiencia, pérdida y suba de HPs, rachas de los hábitos, subir de nivel).
