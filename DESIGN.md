# DESIGN.md — Amz34.github.io Enterprise Design Contract

## Surface Mode & Polarity
- Primary mode: **Enterprise Dark** (`#090D16` obsidian slate canvas, `#0F172A` surface panels, `#1E293B` hairline borders).
- Alternate mode: **Executive Light** (`#F8FAFC` paper canvas, `#FFFFFF` elevated panels, `#CBD5E1` hairline borders), toggled live via `[data-theme="light"]`.
- Surface mode alignment: every panel, modal, drawer, terminal spec, and button reads strictly from CSS custom properties (`--bg`, `--surface`, `--surface-2`, `--line`, `--ink`, `--muted`, `--accent`).

## Color Tokens
- `--bg`: `#090D16` (light `#F8FAFC`)
- `--surface`: `#0F172A` (light `#FFFFFF`)
- `--surface-2`: `#131D31` (light `#F1F5F9`)
- `--line`: `#1E293B` (light `#CBD5E1`)
- `--line-hover`: `#334155` (light `#64748B`)
- `--ink`: `#E2E8F0` (light `#1E293B`)
- `--ink-strong`: `#FFFFFF` (light `#0F172A`)
- `--muted`: `#94A3B8` (light `#475569`)
- `--accent`: `#10B981` (light `#059669`)
- `--accent-ink`: `#042F2E` (light `#FFFFFF`)
- `--accent-2`: `#38BDF8` (light `#0284C7`)
- `--chip`: `rgba(16,185,129,.10)` (light `rgba(5,150,105,.09)`)
- `--chip-line`: `rgba(16,185,129,.30)` (light `rgba(5,150,105,.28)`)
- `--shadow`: `0 20px 50px rgba(0,0,0,.45)` (light `0 18px 42px rgba(15,23,42,.12)`)

## Radius, Spacing & Motion Tokens
- Border radius: cards `12px`, buttons `9px`, chips `999px`, drawers/modals `14px`.
- Spacing scale: `8px` / `12px` / `16px` / `20px` / `28px` / `52px` / `64px`.
- Layout container: `max-width: 1120px`, `20px` horizontal gutter.
- Motion: `150ms` border/color transitions only; zero layout thrash.

## Typography & Spacing
- Display & body: `Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.
- Technical metadata & terminal specs: `ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace`.
- Scale: Hero `clamp(2rem, 5vw, 3.6rem)` tight tracking `-0.03em`; section labels `0.75rem` uppercase `0.14em`.

## Anti-Slop Rules
- Zero purple neon gradients, zero pulsing gimmicks, zero fake dashboard numbers.
- Single primary CTA per section (`Book 7-Day Audit`).
- Every interactive control supports keyboard focus, Escape close, and ARIA labels.
- Zero external backend dependencies; 100% static GitHub Pages `<100ms` load.
