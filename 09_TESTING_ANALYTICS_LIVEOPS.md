# Testing, Analytics & Live Ops

## 1. Cele telemetryki

Nie mierzyć wszystkiego. Mierzyć miejsca, w których gracz może:

- nie zrozumieć gry,
- znudzić się,
- utknąć ekonomicznie,
- zobaczyć shop,
- zakończyć sesję.

## 2. Core analytics events

### Acquisition/session

```text
session_start
session_end
new_player
returning_player
```

### Tutorial

```text
tutorial_step_started
tutorial_step_completed
tutorial_abandoned
```

Payload:

- stepId,
- timeFromJoin,
- playerBalance,
- plotTier.

### Economy

```text
currency_earned
currency_spent
```

Payload:

- amount,
- reason,
- balanceAfter,
- economyVersion.

### Progression

```text
machine_bought
machine_upgraded
zone_unlocked
city_unlocked
quest_completed
```

### Active play

```text
minigame_started
minigame_completed
city_job_completed
```

### Multiplayer

```text
event_joined
event_started
event_finished
event_abandoned
```

### Monetization

```text
shop_opened
product_viewed
purchase_prompted
purchase_granted
```

## 3. KPI dashboard

Najważniejsze:

- new user tutorial completion,
- first 5/10/20-minute survival,
- average session length,
- D1 retention,
- D7 retention,
- average time to first upgrade,
- % players unlocking City,
- % players joining first event,
- economy velocity,
- payer conversion,
- ARPPU,
- ARPDAU.

Roblox udostępnia retention, engagement i monetization analytics w Creator Hub.

Źródła:

- https://create.roblox.com/docs/production/analytics
- https://create.roblox.com/docs/production/analytics/retention
- https://create.roblox.com/docs/production/analytics/engagement
- https://create.roblox.com/docs/production/analytics/monetization

## 4. Internal target bands

To cele projektowe, nie gwarancje ani oficjalne benchmarki.

### Closed alpha

- Tutorial completion: >70%
- First machine purchase: >90%
- First upgrade: >75%
- City unlocked: >50% kwalifikujących się sesji
- Event participation after city unlock: >25%

### Beta targets

- D1: cel roboczy 15%+
- D7: cel roboczy 5%+
- median first session: 12+ min

Po realnych danych targety należy zastąpić cohort-based baselines.

## 5. Funnel

```text
Join
→ Plot claimed
→ First machine
→ First NPC payout
→ First upgrade
→ Zone 2
→ City unlock
→ First quest
→ First event
→ Return next day
```

Największy drop-off wskazuje priorytet UX.

## 6. Economy analytics

Per cohort:

- Credits earned/min,
- Credits spent/min,
- median balance,
- machine purchase order,
- upgrade distribution,
- time locked waiting for next purchase.

Red flags:

- saldo stale rośnie bez sinków,
- jeden upgrade >80% purchase share,
- gracze stoją bez celu >3 min,
- Robux purchase wymagany do płynnego progression.

## 7. QA matrix

### Save/load

- [ ] new player default data,
- [ ] reconnect,
- [ ] server shutdown,
- [ ] failed DataStore request,
- [ ] partial schema,
- [ ] schema migration,
- [ ] high balance values.

### Economy

- [ ] negative amount rejected,
- [ ] client cannot choose price,
- [ ] duplicate buy rejected,
- [ ] upgrade beyond max rejected,
- [ ] overflow/NaN rejected.

### Monetization

- [ ] purchase success,
- [ ] purchase cancellation,
- [ ] delayed receipt,
- [ ] duplicate receipt,
- [ ] reconnect during purchase,
- [ ] benefit persistence.

### NPC

- [ ] no machine available,
- [ ] machine deleted while queued,
- [ ] player leaves,
- [ ] path blocked,
- [ ] full queue,
- [ ] 80+ NPC stress.

### Multiplayer

- [ ] one player event,
- [ ] max players,
- [ ] player disconnect,
- [ ] tie score,
- [ ] late join,
- [ ] reward idempotency.

### UI

- [ ] mobile portrait/landscape where applicable,
- [ ] tablet,
- [ ] PC,
- [ ] controller,
- [ ] different aspect ratios.

## 8. Exploit test plan

Tester próbuje:

- spamować RemoteEvent,
- wysłać cudzy slotId,
- kupić ujemną ilość,
- upgrade'ować nieistniejącą maszynę,
- spoofować wynik minigry,
- spoofować wynik eventu,
- wielokrotnie odebrać quest reward,
- powtórzyć purchase receipt,
- teleportować się do triggera bez spełnienia warunków.

Serwer nie ufa wynikowi przesłanemu przez klienta, jeśli może go sam obliczyć lub zweryfikować.

## 9. Live ops model

### Weekly

- balance review,
- top bugs,
- economy sinks/sources,
- new player funnel,
- purchase funnel.

### Content update

- new machine,
- new cosmetic set,
- new city challenge,
- QoL.

### Seasonal

P2:

- themed city visuals,
- temporary quest chain,
- deterministic reward track.

Nie robić płatnych random seasonal crates.

## 10. Rollback strategy

Każdy release powinien mieć:

- version tag,
- previous config snapshot,
- economy version,
- migration code reversible w bezpiecznym zakresie,
- feature flags dla nowych systemów.

Przykład:

```lua
FeatureFlags = {
    EnableCityEventV2 = false,
    EnableOfflineIncome = false,
}
```

## 11. Post-launch decision rules

### Jeśli D1 jest słabe

Najpierw sprawdź:

- tutorial drop-off,
- first session length,
- pacing zakupów,
- czy gracz widzi kolejny cel.

Nie rozwiązuj automatycznie D1 przez większe daily rewards.

### Jeśli monetyzacja jest słaba

Najpierw sprawdź:

- czy gracze zostają wystarczająco długo,
- czy produkt jest zrozumiały,
- czy benefit jest atrakcyjny,
- czy shop pojawia się w sensownym momencie.

Nie dodawaj mechaniki losowej tylko po to, żeby zwiększyć spend.

## 12. Launch checklist

- [ ] DataStore production test.
- [ ] Purchase receipts test.
- [ ] Mobile performance test.
- [ ] Remote security pass.
- [ ] Economy sanity check.
- [ ] Tutorial funnel events.
- [ ] Content maturity questionnaire.
- [ ] Compliance re-review.
- [ ] Store description review.
- [ ] Thumbnail/icon review.
- [ ] Update rollback plan.
