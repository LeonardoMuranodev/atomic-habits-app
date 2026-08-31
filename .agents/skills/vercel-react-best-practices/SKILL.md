---
name: vercel-react-best-practices
description: Reglas de Re-renderizados críticos.
---
# React Performance Rules

## Optimización de Re-renders

- **No instanciar componentes en línea**: Todo componente reactivo propio debe vivir en una función/archivo separado del cuerpo de renderizado.
- **Derivación de estado**: Si algo se puede calcular directamente sobre las props u otro valor en cada render de manera liviana, derívalo ahí y evita sincronización de `useState` + `useEffect`.
- **Hooks estables**: Mantener al mínimo el abuso de useMemo/useCallback y usar en su lugar referencias estables cuando sea esencial, delegando transiciones e interacciones en Event Handlers.
