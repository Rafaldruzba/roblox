# MVP Specification

## 1. Cel MVP

MVP ma odpowiedzieć na cztery pytania:

1. Czy rozbudowa własnego lokalu daje satysfakcję?
2. Czy NPC tworzą wystarczająco czytelny feedback ekonomiczny?
3. Czy gracz rozumie, co kupić jako następne?
4. Czy wspólne miasto zwiększa retencję bez komplikowania core loopu?

MVP nie ma być „małą wersją wszystkich pomysłów”. Ma być pełną, grywalną pętlą z ograniczonym contentem.

## 2. Must-have P0

### 2.1 Player Plot

- automatyczne przydzielenie działki po wejściu,
- 6–8 slotów na maszyny,
- 3 unlockable sections,
- prosty system kupowania przyciskami 3D lub UI,
- zapis stanu działki.

### 2.2 Currency

Jedna soft currency: **Credits**.

Credits są używane do:

- kupowania atrakcji,
- upgrade'ów,
- odblokowywania przestrzeni,
- zatrudniania podstawowego personelu.

Nie są używane jako stawka w losowych grach.

### 2.3 Machine System

Minimum 4 typy atrakcji:

1. Starter Terminal
2. Memory Pair Table
3. Neon Timing Station
4. Pattern Console

Każda posiada:

- purchase cost,
- level,
- base revenue,
- cycle duration,
- capacity,
- visual tier.

### 2.4 NPC System

Minimum 3 archetypy NPC:

- Casual,
- Enthusiast,
- VIP Visitor.

MVP behavior:

`Spawn → Enter Plot → Find Available Machine → Queue → Use → Pay → Exit`

NPC nie podejmują decyzji o hazardzie. Korzystają z atrakcji jako klienci lokalu.

### 2.5 Upgrade System

Każda maszyna: poziom 1–10.

Upgrade wpływa na:

- revenue,
- speed,
- appearance co kilka poziomów.

Globalne ulepszenia działki:

- Attraction +X%,
- NPC walk speed,
- capacity,
- staff efficiency.

### 2.6 City Hub

Minimum:

- centralny plac,
- sklep/dekoracje placeholder,
- 2 repeatable quests,
- leaderboard,
- wejście do jednego eventu multiplayer.

### 2.7 Multiplayer Event

Jedna konkurencja P0:

**Service Sprint**

- czas: 2–3 min,
- 2–8 graczy,
- brak wpisowego,
- wynik = liczba poprawnie obsłużonych NPC,
- reward jawny przed startem,
- każdy uczestnik dostaje podstawową nagrodę,
- dodatkowy bonus za top 3.

### 2.8 Save System

Zapisywane:

- Credits,
- LifetimeCredits,
- purchased zones,
- machines,
- machine levels,
- upgrades,
- owned monetization entitlements,
- tutorial state,
- settings,
- stats.

### 2.9 Basic Monetization

MVP maksymalnie:

- 2 Game Passes,
- 3 Developer Products,
- brak randomized paid items,
- brak płatnych spinów.

### 2.10 Tutorial

Pierwsze 5–7 minut:

1. Podejdź do działki.
2. Kup pierwszą maszynę.
3. Poczekaj na pierwszego NPC.
4. Odbierz pierwszy income feedback.
5. Ulepsz maszynę.
6. Odblokuj drugie pole.
7. Otwórz City Hub.

## 3. Definition of Done MVP

MVP jest gotowe do zamkniętej alfy, gdy:

- gracz może wejść bez ręcznej administracji,
- otrzymuje działkę,
- tutorial da się ukończyć od zera,
- progres zapisuje się i odtwarza,
- nie ma możliwości duplikacji Credits przez reconnect,
- zakup Robux nie może zostać przyznany podwójnie,
- 8 graczy może równolegle prowadzić ploty,
- NPC nie blokują się permanentnie,
- multiplayer event kończy się i wypłaca reward,
- UI działa na mobile/PC,
- podstawowe telemetrie są emitowane,
- brak mechanik oznaczonych jako czerwone w compliance matrix.

## 4. Poza MVP

Nie implementować w P0:

- tradingu między graczami,
- marketplace'u przedmiotów,
- aukcji,
- gildii,
- wielopiętrowego edytora budynku,
- zaawansowanego prestige,
- 20+ typów maszyn,
- osobnych światów single/multi,
- proceduralnego miasta,
- UGC economy,
- PvP z utratą zasobów,
- pełnego systemu pracowników,
- subscriptions,
- seasonal battle pass.

## 5. P1 po pozytywnym MVP

- 8–12 maszyn,
- dekoracje z bonusami setowymi,
- daily quests,
- login streak bez elementu losowego,
- 3 eventy multiplayer,
- prestiż,
- kolekcja skórek maszyn,
- offline earnings,
- friend boost,
- party system,
- większy City Hub.

## 6. P2 / scale

- multi-place architecture,
- global eventy,
- MemoryStore matchmaking,
- sezonowe strefy,
- kluby/grupy,
- creator codes lub afiliacja, jeśli polityki i narzędzia na to pozwalają,
- live-event calendar,
- bardziej zaawansowane ekonomiczne A/B testy.

## 7. MVP content budget

### Environment

- 1 plot template,
- 1 city hub,
- 3 plot zones,
- 1 competition arena.

### Machines

- 4 modele,
- po 3 visual upgrade tiers.

### NPC

- 3 archetypy,
- 6–10 outfit wariantów.

### UI

- HUD,
- shop,
- upgrades,
- quests,
- event scoreboard,
- tutorial,
- settings.

### Audio

- 1 ambient loop,
- 6–10 SFX UI,
- 8–12 machine/interaction SFX.
