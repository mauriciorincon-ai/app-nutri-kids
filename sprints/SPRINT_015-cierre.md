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

| Campo                  | Valor                                                                          |
| ---------------------- | ------------------------------------------------------------------------------ |
| Objetivo               | Adherencia, radar, día de hoy y gemelo, sin IA ni diagnóstico (G-Plan «1a 2a») |
| Estado                 | **No listo para merge**: B10 abierto sin decisión del dueño                    |
| Tiempo estimado / real | 6,0 h / 4,1 h, −1,9 h (−32 %) (`scripts/horas-sprint.mjs`, 18 commits)         |
| Fases (est. / real)    | F1 2,5 / 1,7 h · F2 2,0 / 0,6 h · F3 1,5 / 1,9 h (+27 %, bajo el 50 %)         |

**Entregables.** `src/lib/insights/` (adherencia, radar, riesgo, gemelo, alguien nuevo) · mapa `ctx` con contrato de sincronía · `/aprende` · tarjeta del día en Hoy, en diferido · ADR-021 · manual ES/EN, guía, BLUEPRINT, brochure (45) · e2e `aprende.spec.ts`.

**Desviaciones.** Peso: la primera medida dejó `/camara` en 441,6 KB (tope 440); pagado en `0729d81` (motor del día en diferido), ahora 438,1 KB. TBT en el runner: máximo 253,5 ms (`/aventura`), tope 300.

**Decisiones del dueño.** Dirección B+C con tu frase literal (ADR-021 §6). Anillos en ciruela (`7e1e465`). Instante sin familia cargada: «Se cierra en S7 pero se marca como prioritario el cierre» (`0729d81`); lo leo como S17, confírmalo.

**Umbrales.** Radar (`radar.ts:15-19`): 28 días, calla con menos de 7 días anotados, ≥ 3 coincidencias y ≥ 60 %, máximo 6. Gemelo (`twin.ts:24-36`): 14 días anotados, ≥ 3 apariciones, lift 1,5 / 0,67, ventana 90 días, aceptación ≥ 3 y ≥ 60 %.

**Auditoría** (un auditor, solo lectura: 0 C · 2 A · 6 M · 13 B)

- `24495f7`: A1, M4, M5 (límite en ADR §14), B9
- `7e1e465`: A2, M1, B2, B3, B4, B5, B6, B7, B8
- `7754fa1`: M2, M3, M6, B1, B12 (tests incluidos)
- `0729d81`: B11 (decisión escrita en ADR-021 §14)
- **B10 abierto**: enlaces a `/familia` sin ancla · sin decisión del dueño
- B13: CLAUDE.md sin rutas nuevas (`insights/`, `learn/`, `/aprende`); notificado, no editado

**Modelo por fase.** F1 Opus 5.5 · high (plan) · F2 Sonnet 5.5 · high (plan) · F3 Sonnet 5.5 · medium · cierre Haiku 5.5 · low. Sin desvío registrado. **Relevos:** ninguno. **`/compact` pedidos:** 2 (según plan); confirmados en el registro: 1.

**Servidores.** `lsof` LISTEN en este repo: 0 míos. Ajenos que no cierro: 21837 (playwright de VS Code) y 36510 (extensión de Claude Code).
**Para mergear: squash y borrar la rama; después `/cierre-sprint nutri-kids`.** Antes: resolver B10 y CI verde otra vez.
