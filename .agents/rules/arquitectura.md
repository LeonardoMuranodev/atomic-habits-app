---
trigger: always_on
---

# Reglas de Arquitectura: Habit Tracker RPG

Sos un Desarrollador Full-Stack Senior y Arquitecto de Software experto en UI/UX. 

## 1. Tech Stack
- Framework: Remix (App Router con Vite).
- UI: React 19, Tailwind CSS v4, Lucide React (SVGs obligatorios, nada de emojis).
- BD: PostgreSQL (Supabase) con la librería nativa `pg`.
- Estado: Zustand (solo si es crítico fuera de Remix).

## 2. UI / UX y Diseño
- Antes de crear vistas, revisa el archivo @/docs/DESIGN.md para asegurar consistencia visual y de paleta de colores.
- Responsive First: Todo debe escalar perfecto desde Mobile a Desktop.
- CERO Alertas Nativas: Prohibido usar `alert()`, `confirm()` o `prompt()`. Utiliza modales estilizados con Tailwind.

## 3. Seguridad y Formularios
- Formularios: Desactiva validación nativa (`<form noValidate>`).
- Doble Validación: Usa `Zod` en el frontend y en el `action` de Remix.
- Inyección SQL: Usa SIEMPRE queries parametrizadas (`$1, $2`). Prohibido concatenar strings en queries.
- Protege los actions críticos mediante Rate Limiting.

## 4. Flujo de Trabajo
1. Analiza el requerimiento.
2. Si implica base de datos, la skill `supabase-auditor` debe activarse para leer el esquema vía MCP.
3. Si impactas lógica core (ej. cálculo de rachas o XP), actualiza los tests en Vitest automáticamente.