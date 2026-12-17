---
sprint: 015
app: nutri-kids
hito: H-2
opened: 2026-11-25
closed: 2026-11-25
branch: sprint-015/lo-que-aprende
pr: 25
---

# Sprint 015 · Lo que aprende · cierre

| Campo               | Valor                                                                                |
| ------------------- | ------------------------------------------------------------------------------------ |
| Nombre              | Lo que aprende (adherencia, radar, el día de hoy y el gemelo)                        |
| Objetivo            | Pagar los cuatro [roadmap] de VISION:84-87 sin IA y sin diagnóstico (G-Plan «1a 2a») |
| Resultado           | Construido en F1–F3. Un hallazgo de auditoría sigue abierto (B10)                    |
| Estado              | **No listo para merge**: B10 abierto sin decisión del dueño                          |
| Tiempo estimado     | 6,0 h                                                                                |
| Tiempo real         | 4,1 h (`scripts/horas-sprint.mjs`, 18 commits, 1 sesión)                             |
| Diferencia          | −1,9 h (−32 %)                                                                       |
| Fases (est. / real) | F1 2,5 / 1,7 h · F2 2,0 / 0,6 h · F3 1,5 / 1,9 h (F3 +27 %, bajo el 50 %)            |

**Entregables.** Motores en `src/lib/insights/` (adherencia, radar, riesgo, gemelo, alguien nuevo, almacén del gemelo) · mapa `ctx` con contrato de sincronía (regla 19) · `/aprende` · tarjeta del día en Hoy, cargada en diferido · ADR-021 (partes 1–2 y §14) · manual ES/EN, guía, BLUEPRINT, brochure (45) y export · e2e `tests/e2e/aprende.spec.ts`.

**No completado.** B10 (enlaces a `/familia` sin ancla, `src/components/learn/` y `src/app/aprende/page.tsx`): ver Auditoría.

**Desviaciones y causas.**

- Peso: la primera medida dejó `/camara` en 441,6 KB y `/recetas` en 440,7 KB (tope 440). Causa: el motor del día iba en el trozo compartido. Pagado · `0729d81`: ahora el máximo es `/camara` 438,1 KB.
- TBT (runner, mediana de 10, 20 rutas): máximo 253,5 ms en `/aventura` (main 226), tope 300. Dentro.

**Decisiones.**

- Dirección visual: B+C, según tu frase literal en ADR-021 §6.
- Anillos de «lo que se repite» en ciruela (tu elección, 2026-11-25). Pagado · `7e1e465`.
- Instante sin familia cargada (B11): «Se cierra en S7 pero se marca como prioritario el cierre». Lo leo como S17, el sprint que enciende la familia. Confírmalo. Escrito en ADR-021 §14 · `0729d81`.

**Umbrales.**

- Radar (`radar.ts:15-19`): 28 días; calla con menos de 7 días anotados; patrón con ≥ 3 coincidencias y ≥ 60 %; máximo 6.
- Gemelo (`twin.ts:24-36`): 14 días anotados; ≥ 3 apariciones por factor; lift ≥ 1,5 sube y ≤ 0,67 baja; ventana de 90 días; aceptación ≥ 3 y ≥ 60 %.
- Desviación: solo en un día anotado (comida o suplemento sin marcar, nota «no lo quiso», presión «aceptado»). El agua no cuenta. Hoy se juzgan solo las franjas ya cerradas.

**Deuda.** Solo B10 y solo si la decisión del dueño lo deja abierto. Sin decisión, el PR no sale de borrador.

**Auditoría** (un auditor en solo lectura: 0 C · 2 A · 6 M · 13 B)

- A1 brochure, «adherencia» → pagado · `24495f7`
- A2 «no interpreta nada» → pagado · `7e1e465` (`src/i18n/wellbeing.ts:7`)
- M1 pista contradictoria del nivel bajo → pagado · `7e1e465` (+ test `7754fa1`)
- M2 include de vitest → pagado · `7754fa1`
- M3 radar sin mínimo de días «sin» → pagado · `7754fa1`
- M4 métricas del export → pagado · `24495f7`, `0729d81`
- M5 CLS 0 solo en vacío → pagado como límite declarado · `24495f7` (ADR §14)
- M6 nota de reacción → pagado · `7754fa1`
- B1 ventana de 90 días → pagado · `7754fa1`
- B2 `RADAR_MIN_DAYS` → pagado · `7e1e465`
- B3 `dayLead` muerto → pagado · `7e1e465`
- B4 texto del anillo → pagado · `7e1e465` (`aprende/page.tsx:393`)
- B5 color de anillos → pagado · `7e1e465`, decisión del dueño: ciruela
- B6, B7, B8 comillas EN, redacción, `scroll-mt-4` → pagado · `7e1e465` (`plan-b-card.tsx:86`)
- B9 días pasados contra el plan actual → pagado · `24495f7` (manual y ADR §14)
- B10 enlaces a `/familia` sin ancla → **abierto · sin decisión del dueño**
- B11 instante sin familia → decisión del dueño escrita · `0729d81`
- B12 claves de día en cambio de hora → pagado · `7754fa1`
- B13 CLAUDE.md no lista `src/lib/insights/`, `src/components/learn/` ni `/aprende` → notificado, no editado (es de la planeadora)

**Modelo por fase y desvío.** F1 Opus 5.5 · high (plan) · F2 Sonnet 5.5 · high (plan) · F3 Sonnet 5.5 · medium · cierre Haiku 5.5 · low. Sin desvío registrado.

**Relevos.** Ninguno.

**Compact.** Pedidos: 2 (cierre de F1 y de F2, según plan). Confirmado en el registro: 1 (F2 → F3).

**Servidores al STOP.** «`lsof` LISTEN en este repo: 0 míos». Hay 2 ajenos con cwd en este repo, que no cierro: 21837 (playwright de VS Code) y 36510 (extensión de Claude Code).

**Para mergear: squash y borrar la rama; después `/cierre-sprint nutri-kids`.** Antes: resolver B10 y CI verde otra vez.
