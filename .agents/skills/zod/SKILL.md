---
name: zod
description: Zod validation rules specific to Remix actions and this ecosystem.
---
# Zod Strict Guidelines

1. **Prohibido z.any()**: NUNCA usar `z.any()`. Validar usando tipos estrictos primitivos.
2. **Forzar z.unknown()**: Si un tipo es desconocido o dinámico provisionalmente, USAR `z.unknown()` obligatoriamente para type safety.
3. **Parse en Remix Actions**: Se impone el uso de `schema.parseAsync()` SIEMPRE que se validen los `FormData` dentro de los `actions` o `loaders` de Remix.
4. **Respuesta Rápida**: Retornar errores formateados inmediantamente.
