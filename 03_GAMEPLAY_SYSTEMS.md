# Gameplay Systems & Logic

## 1. Currency model

### Soft currency

**Credits** — główna waluta progresji.

Źródła:

- NPC revenue,
- skill minigames,
- city quests,
- multiplayer events,
- achievement milestones.

Sinks:

- machine purchase,
- machine upgrades,
- plot expansion,
- staff upgrades,
- decor/attraction upgrades.

## 2. Economy equations

### 2.1 Revenue per NPC

Proponowana funkcja:

```text
Revenue = BaseRevenue
        × MachineLevelMultiplier
        × PlotMultiplier
        × VisitorTierMultiplier
        × TemporaryBoostMultiplier
```

Startowe wartości testowe:

```text
MachineLevelMultiplier = 1 + 0.25 × (Level - 1)
```

Przykład:

- BaseRevenue = 20
- Level = 5 → 2.0x
- PlotMultiplier = 1.2x
- Visitor = VIP 1.5x

```text
20 × 2.0 × 1.2 × 1.5 = 72 Credits
```

### 2.2 Upgrade cost

```text
UpgradeCost(level) = BaseUpgradeCost × Growth^(level - 1)
```

Punkt startowy:

```text
Growth = 1.45
```

Należy stroić tak, aby gracz w early game otrzymywał upgrade średnio co 30–90 sekund aktywnej rozgrywki.

### 2.3 Machine throughput

```text
ThroughputPerMinute = Capacity × 60 / CycleSeconds
```

Expected machine income:

```text
IncomePerMinute = ThroughputPerMinute × AverageRevenuePerNPC × Utilization
```

`Utilization` powinien wynikać z ruchu NPC i kolejek, nie być stale równy 1.

## 3. Attraction Score

Działka posiada `AttractionScore`.

Składniki:

- liczba i tier maszyn,
- decor score,
- plot tier,
- cleanliness/service placeholder,
- event buff.

Przykład:

```text
AttractionScore = MachinesScore + DecorScore + PrestigeScore + Buffs
```

Attraction wpływa na:

- częstotliwość spawnów,
- szansę na wyższy tier NPC,
- wizualny „crowd level”.

## 4. NPC AI

### 4.1 State machine

```text
Idle
→ Entering
→ ChoosingMachine
→ WalkingToQueue
→ Queueing
→ UsingMachine
→ Paying
→ ChoosingNextAction
→ Exiting
```

### 4.2 Machine selection score

```text
Score = PreferenceWeight
      + MachineQualityWeight
      - QueuePenalty
      + VarietyBonus
```

NPC wybiera najwyższy score z dostępnych maszyn.

### 4.3 Anti-stuck

Każdy stan ma timeout.

Przykład:

- WalkingToQueue: 15 s,
- Queueing: 60 s,
- UsingMachine: cycle + 5 s.

Po timeout:

- re-path,
- wybór innej maszyny,
- ostatecznie despawn z logiem diagnostycznym.

## 5. Machine data model

Przykładowa definicja:

```lua
MachineConfig = {
    Id = "memory_table_01",
    DisplayName = "Memory Pair Table",
    BaseCost = 500,
    BaseRevenue = 18,
    BaseCycleSeconds = 14,
    Capacity = 1,
    MaxLevel = 10,
    UpgradeGrowth = 1.45,
    Category = "SkillAttraction",
}
```

Runtime state:

```lua
{
    InstanceId = "uuid",
    MachineId = "memory_table_01",
    Level = 4,
    SlotId = 3,
    CurrentUsers = 0,
    IsActive = true,
}
```

## 6. Player progression

### Tier 1 — Starter Hall

- 2–3 machine slots,
- starter NPC,
- basic upgrades.

### Tier 2 — Neon Lounge

- większy ruch,
- VIP Visitors,
- minigame terminal,
- decor bonuses.

### Tier 3 — Skyline Floor

- więcej capacity,
- bardziej złożone synergie,
- event boosts.

### Tier 4+ — post MVP

- Luxury Tower,
- rooftop,
- prestige loop.

## 7. Active minigames

### 7.1 Pair Match Cards

Mechanika:

- 8/12/16 kart,
- ikony zamiast klasycznych kart do gry,
- gracz odkrywa dwie,
- reward zależy od czasu i błędów.

Reward:

```text
Reward = BaseReward + TimeBonus + AccuracyBonus
```

Bez stake. Bez losowej wygranej.

### 7.2 Neon Timing

- ruchomy marker,
- jawne strefy punktowe,
- gracz wciska przycisk,
- wynik wynika z miejsca zatrzymania.

### 7.3 Pattern Recall

- 3–8 elementów sekwencji,
- poziom zwiększa długość,
- stałe progi nagród.

### 7.4 Stack Master

- element przesuwa się lewo/prawo,
- klik powoduje upuszczenie,
- overlap określa score.

### 7.5 Service Rush

- NPC dają krótkie requesty,
- gracz wybiera odpowiednie ikony,
- streak daje bonus.

## 8. City jobs

### Job A — Courier Run

- odbierz 3 paczki,
- dostarcz do punktów,
- fixed reward + time threshold bonus.

### Job B — Maintenance

- napraw 5 paneli w mieście,
- proste QTE/timing,
- fixed reward.

### Job C — Power Restore

- znajdź skrzynki,
- połącz pattern,
- reward po wykonaniu.

### Job D — VIP Escort

- zaprowadź NPC do lokacji,
- brak walki i ryzyka ekonomicznego.

## 9. Multiplayer competition

### 9.1 Zasady

- zero entry fee,
- zero utraty Credits,
- każdy zna reward table,
- wynik = performance.

### 9.2 Event types

1. Service Sprint — obsługa NPC.
2. Pattern Clash — sekwencje.
3. City Dash — checkpoint race.
4. Build Rush — ułóż układ według wzorca.
5. Crowd Manager — skieruj NPC do poprawnych stanowisk.

## 10. Leaderboards

Rankingi:

- LifetimeCredits,
- ResortValue,
- EventWins,
- WeeklyServiceScore.

Nie rankować po wydanych Robux.

## 11. Social features

P1:

- visit friend plot,
- like/favorite plot,
- friend boost np. +5% Attraction podczas wspólnej sesji,
- party event queue.

Nie pozwalać innym graczom:

- zabierać pieniędzy,
- sprzedawać cudzych maszyn,
- blokować wejścia,
- griefować NPC.

## 12. Offline earnings — P1

Proponowany model:

```text
OfflineReward = AverageRecentIncomePerMinute
              × OfflineMinutesCapped
              × 0.25
```

Cap startowy: 120 minut.

Nie opierać go o losowy wynik.

## 13. Quest framework

Quest posiada:

```text
Id
Type
Target
Count
RewardCredits
RewardCosmeticToken
RepeatPolicy
UnlockRequirement
```

Przykłady:

- Serve 25 NPC.
- Upgrade any machine 3 times.
- Complete Pattern Recall once.
- Earn 5,000 Credits from NPC.
- Finish one City Job.

## 14. Daily system — P1

Zamiast losowego daily spin:

**Daily Choice Board**

Gracz wybiera 1 z 3 jawnych nagród:

- Credits,
- 15-min boost,
- cosmetic token.

Każda nagroda jest widoczna przed wyborem.
