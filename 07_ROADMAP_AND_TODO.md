# Roadmap & Production To-Do

## 1. Model pracy

Roadmapa jest podzielona na bramki produkcyjne zamiast na samą listę feature'ów.

Każda bramka kończy się grywalnym buildem.

## Gate 0 — Pre-production

### Product

- [ ] Zatwierdzić nazwę roboczą.
- [ ] Zatwierdzić policy-safe branding.
- [ ] Zatwierdzić 4 maszyny MVP.
- [ ] Zatwierdzić 3 poziomy działki.
- [ ] Zamrozić scope MVP.

### Design

- [ ] Przygotować economy spreadsheet/config.
- [ ] Zdefiniować revenue i upgrade curves.
- [ ] Narysować flow tutoriala.
- [ ] Narysować layout miasta.
- [ ] Narysować layout plotu.

### Technical

- [ ] Utworzyć Universe/Place.
- [ ] Utworzyć repo/project structure.
- [ ] Zdefiniować naming conventions.
- [ ] Zdefiniować player data schema.
- [ ] Zdefiniować Remote contracts.

### Exit criteria

- core loop opisany bez sprzeczności,
- brak czerwonych compliance mechanik w MVP,
- każdy feature ma właściciela/system.

## Gate 1 — Vertical Slice

Cel: 1 gracz, 1 plot, 1 maszyna, 1 NPC, 1 upgrade, save.

### P0 To-Do

- [ ] Plot assignment.
- [ ] Starter machine purchase.
- [ ] NPC spawn.
- [ ] NPC walk to machine.
- [ ] NPC use cycle.
- [ ] Server awards Credits.
- [ ] Upgrade machine.
- [ ] Save/load Credits.
- [ ] Save/load machine state.
- [ ] Minimal HUD.

### Exit criteria

Gracz może wejść, kupić pierwszą atrakcję, zarabiać, ulepszyć ją, wyjść i po ponownym wejściu odzyskać stan.

## Gate 2 — Core Tycoon

- [ ] 4 machines.
- [ ] 3 plot zones.
- [ ] Machine levels 1–10.
- [ ] Attraction score.
- [ ] 3 NPC tiers.
- [ ] Queue system.
- [ ] Global plot upgrades.
- [ ] Purchase UI.
- [ ] Upgrade UI.
- [ ] Numbers formatting.
- [ ] Tutorial full path.

### Exit criteria

Core loop działa bez miasta i jest grywalny przez minimum pełną early-game progresję.

## Gate 3 — Active Gameplay

- [ ] Pair Match.
- [ ] Neon Timing.
- [ ] Pattern Recall.
- [ ] City unlock.
- [ ] 2 City Jobs.
- [ ] Quest framework.
- [ ] Quest UI.

### Exit criteria

Gracz może aktywnie zwiększać dochód bez czekania na idle income.

## Gate 4 — Multiplayer

- [ ] Shared City Hub.
- [ ] Competition Plaza.
- [ ] Service Sprint lobby.
- [ ] Countdown.
- [ ] Server scoring.
- [ ] Reward payout.
- [ ] Local server leaderboard.
- [ ] Weekly/global leaderboard jeśli potrzebne.

### Exit criteria

2–8 graczy mogą ukończyć event bez utraty stanu i bez desynchronizacji wyniku.

## Gate 5 — Monetization

- [ ] Product config.
- [ ] Game Pass entitlement checks.
- [ ] Developer Product receipt handler.
- [ ] Idempotent grant path.
- [ ] Shop UI.
- [ ] Benefit descriptions.
- [ ] Regional pricing awareness.
- [ ] Purchase analytics.

### Exit criteria

Każdy test purchase grantuje dokładnie jeden jawny benefit i nie da się go zduplikować przez reconnect/retry.

## Gate 6 — Hardening

### Security

- [ ] Rate limits remotes.
- [ ] Ownership validation.
- [ ] Price calculated server-side.
- [ ] Reward calculated server-side.
- [ ] Telemetry rejected remotes.
- [ ] Test exploit attempts.

### Data

- [ ] Autosave.
- [ ] BindToClose.
- [ ] Schema migration test.
- [ ] corrupted/missing data fallback.
- [ ] purchase receipt recovery.

### NPC/performance

- [ ] Mobile profiling.
- [ ] Max NPC stress test.
- [ ] Path timeout.
- [ ] NPC pooling.
- [ ] memory leak pass.

## Gate 7 — Closed Alpha

- [ ] 10–30 testerów.
- [ ] Tutorial completion telemetry.
- [ ] Session length telemetry.
- [ ] First upgrade time.
- [ ] First city visit time.
- [ ] Bugs tagged severity.
- [ ] Economy outlier detection.

### Alpha success questions

- Czy gracze rozumieją, co robić bez tłumaczenia?
- Czy pierwsze 10 minut ma stałe cele?
- Czy NPC nie są tylko ozdobą?
- Czy city content daje powód do wyjścia z plotu?
- Czy sklep jest opcjonalny, a nie konieczny?

## Gate 8 — Beta

- [ ] Art polish.
- [ ] Audio pass.
- [ ] UI responsive pass.
- [ ] Controller support.
- [ ] Localization-ready strings.
- [ ] 8–12 h content balancing model.
- [ ] Economy tuning.
- [ ] Retention tuning.
- [ ] Maturity & compliance questionnaire.
- [ ] Store page assets.

## Gate 9 — Release

- [ ] Production DataStore names locked.
- [ ] Version tagged.
- [ ] Analytics verified.
- [ ] Purchase receipts verified.
- [ ] Crash/error monitoring.
- [ ] Rollback plan.
- [ ] Moderation/compliance re-check.
- [ ] Launch description avoids gambling wording.

## 2. Prioritized backlog

### P0 — must ship

- Plot
- Save/load
- Economy
- Machines
- NPC
- Upgrades
- Tutorial
- City hub basic
- 1 multiplayer event
- Quests basic
- Shop basic
- Security validation
- Analytics

### P1 — strong retention

- Daily quests
- Offline income
- Prestige
- More machines
- More city jobs
- Friend visits
- Friend bonus
- Cosmetics
- 2 more multiplayer events

### P2 — scale/live ops

- Multi-place
- Cross-server matchmaking
- Seasons
- Global live events
- Subscription
- Advanced decor system
- Clubs
- Trading only if redesign proves necessary and safe

## 3. Bug severity

### S0

- data loss,
- Robux purchase not granted,
- duplicate paid grants,
- security exploit producing currency,
- server crash loop.

### S1

- core progression blocked,
- tutorial blocked,
- NPC system stalls globally,
- event cannot finish.

### S2

- UI problem,
- single machine bug,
- visual desync.

### S3

- cosmetic,
- typo,
- minor clipping.

## 4. Release branching suggestion

```text
main       → production-ready
staging    → beta testing
feature/*  → isolated development
hotfix/*   → production fix
```

## 5. Scope control rule

Nowy feature trafia do MVP tylko jeśli:

1. wzmacnia core loop,
2. jest potrzebny do telemetryki/walidacji,
3. naprawia krytyczny UX/compliance problem.

Jeśli nie spełnia żadnego — P1/P2.
