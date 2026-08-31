---
name: supabase-remix-architecture
description: Reglas de acceso a bases de datos con Supabase en el marco de Remix.
---
# Supabase Remix Architecture

1. **Cero fetch en cliente**: ESTRICTAMENTE prohibido acceder a la client library de Supabase o hacer fetch desde un React Component de Remix.
2. **Mutaciones en Actions**: Toda alteración a la base de datos se debe hacer EXCLUSIVAMENTE en las rutinas `action` desde el End-Point de Remix.
3. **Uso de Servidor MCP**: Antes de crear queries y modelos, es OBLIGATORIO usar el Servidor MCP para auditar la estructura y esquemas de nuestra base de datos.
