# Design System & UI Guidelines (Habit Tracker RPG)

Este documento define la fuente de la verdad para el diseño de la aplicación y el comportamiento de la interfaz, combinando productividad con mecánicas RPG.

## 1. Paleta de Colores (Tailwind v4 tokens)
- **Background Principal:** `#0F172A` (Slate 900) - Modo oscuro por defecto.
- **Surface (Tarjetas/Modales):** `#1E293B` (Slate 800) con bordes `#334155` (Slate 700).
- **Primary (Acciones principales/XP):** `#3B82F6` (Blue 500).
- **Success (Hábito completado/Vida):** `#22C55E` (Green 500).
- **Danger (Hábito fallado/Daño):** `#EF4444` (Red 500).
- **Warning (Rachas/Monedas):** `#F59E0B` (Amber 500).
- **Texto:** `#F8FAFC` (Slate 50) para títulos, `#94A3B8` (Slate 400) para texto secundario.

## 2. Tipografía y Espaciados
- **Fuente:** Inter (sans-serif).
- **Bordes:** `rounded-xl` o `rounded-2xl` para tarjetas y modales. Componentes amigables y redondeados.
- **Padding estándar:** `p-4` para tarjetas de hábitos, `p-6` para modales.
- **Sombras:** Uso sutil de `shadow-lg shadow-black/20` para dar profundidad a las tarjetas elevadas.

## 3. Comportamientos Base
- **Botones:** Todo botón clickeable debe tener `transition-colors`, `active:scale-95` (para dar sensación de click táctil) y oscurecerse en hover (`hover:bg-opacity-80`).
- **Estados vacíos:** Si no hay hábitos, mostrar un Empty State amigable con un icono Lucide grande (ej. `Ghost` o `CalendarX`) y un CTA claro para "Crear tu primer hábito".

## 4. "Game Juice" (Feedback Visual y Auditivo)
El sistema debe sentirse como un juego, no como una hoja de cálculo.
- **Microinteracciones:** Todo botón de completar hábito debe responder de forma inmediata con feedback visual.
- **Feedback Positivo:** Al completar un hábito difícil o subir de nivel, disparar la función de `canvas-confetti` y reproducir un sonido sutil y gratificante con `use-sound`.
- **Daño y Penalización:** Al fallar un hábito (registrarlo como no hecho y perder HP), la pantalla debe tener un leve efecto de sacudida (shake) o un destello en rojo (`bg-danger/20`), acompañado de un sonido de impacto sutil.
- **Flujo de Barras:** Las barras de vida (HP) y experiencia (XP) DEBEN usar `@radix-ui/react-progress`. Nunca deben saltar de un valor a otro abruptamente; el cambio debe ser una interpolación fluida animada con la librería `motion`.

## 5. Navegación Mobile-First
- La aplicación se usa principalmente a una mano en teléfonos móviles.
- Las acciones principales (Crear Hábito, Editar Hábito, Ver Detalles) no abren páginas web nuevas, sino que despliegan un "Bottom Sheet" interactivo usando la librería `vaul` desde la parte inferior de la pantalla.