# Monetization & Economy Design

## 1. Założenie

Monetyzacja ma sprzedawać:

- wygodę,
- przyspieszenie,
- kosmetykę,
- dodatkową personalizację,
- jawne, deterministyczne korzyści.

Nie powinna sprzedawać:

- zakładów,
- spinów,
- szans na wygraną,
- płatnych prób minigry losowej,
- waluty wykorzystywanej do gry o losowy rezultat.

## 2. Hierarchia monetyzacji

### P0 — Game Passes

#### Builder Pro

Przykładowe korzyści:

- +1 construction/upgrade queue,
- dodatkowy preset wyglądu,
- ekskluzywny dekoracyjny nameplate.

Startowa cena testowa: **99–199 Robux**.

#### VIP Manager

- +10% NPC service speed,
- specjalny kolor UI/nameplate,
- 1 dodatkowy daily quest choice,
- VIP cosmetic pack.

Startowa cena testowa: **149–299 Robux**.

Nie przesadzać z permanentnym multiplikatorem cash, żeby F2P nie tracił sensu.

### P0 — Developer Products

#### Small Credit Pack

- natychmiastowa, jawna ilość Credits.

Start test: 39–59 Robux.

#### Medium Credit Pack

- jawna ilość Credits.

Start test: 99–149 Robux.

#### 15-min Productivity Boost

- np. 2x machine throughput przez 15 min.

Start test: 49–79 Robux.

**Wartości i ceny są hipotezami do testowania, nie finalną wyceną.**

## 3. P1 products

- extra decor slots,
- additional plot theme,
- extended offline earnings cap,
- temporary city job boost,
- cosmetic machine skin bundles.

## 4. Produkty zakazane projektowo

Nawet jeżeli technicznie dałoby się je zrobić, nie wdrażać bez ponownej analizy polityk:

- Spin Pack,
- Lucky Chips,
- Mystery Jackpot,
- Paid Wheel,
- paid random chest,
- roulette tokens,
- paid card draw z losową wartością,
- Robux → premium currency → losowa maszyna.

## 5. Premium currency?

Na MVP: **nie**.

Jedna soft currency upraszcza:

- onboarding,
- balancing,
- compliance,
- telemetrykę.

Później można dodać walutę kosmetyczną, ale najlepiej zdobywaną przez eventy/achievements i używaną do jawnych zakupów.

## 6. Economy pacing

### Early game

Cel:

- częste zakupy,
- szybki feedback,
- widoczna ekspansja.

### Mid game

Cel:

- decyzje „co ulepszyć najpierw”,
- budowanie throughput,
- city quests jako aktywne przyspieszenie.

### Late game

Cel:

- dłuższe upgrade goals,
- prestige,
- kosmetyka,
- social flex,
- events.

## 7. Ekonomiczne guardraile

### 7.1 Brak jednego dominującego sinka

Jeśli zawsze opłaca się tylko kupować jedną maszynę, ekonomia jest płaska.

### 7.2 Diminishing returns

Wyższe levele powinny być coraz droższe, aby odblokowanie nowej maszyny czasem było lepszą decyzją.

### 7.3 Catch-up

Nowi gracze nie powinni czekać godzin na pierwszy sensowny upgrade.

### 7.4 Robux nie zastępuje core loop

Zakup może przyspieszać, ale gracz F2P musi normalnie dojść do endgame.

## 8. Suggested conversion funnel

```text
Join
→ Tutorial Complete
→ First Upgrade
→ First City Visit
→ First Event
→ 10–20 min engagement
→ Soft shop exposure
→ First optional purchase
```

Nie pokazuj popupu zakupowego po 30 sekundach.

## 9. Store UX

Każdy produkt pokazuje:

- dokładną korzyść,
- czas trwania, jeśli czasowy,
- ilość Credits, jeśli currency pack,
- informację, czy benefit jest permanentny.

Unikać copy:

- „Feeling lucky?”
- „Double your bet”
- „Hit the jackpot”
- „Risk it all”

Lepsze copy:

- „Boost production for 15 minutes”
- „Unlock another builder slot”
- „Get 25,000 Credits now”

## 10. Regional pricing

Roblox posiada narzędzia managed/regional pricing dla części produktów. Ceny bazowe powinny być testowane z uwzględnieniem aktualnych narzędzi platformy.

Referencja:
https://create.roblox.com/docs/production/monetization/regional-pricing

## 11. Paid random items

Roblox ma osobną politykę dotyczącą paid random items i wymaga m.in. ujawniania outcome/odds oraz uwzględniania ograniczeń regionalnych.

Dla tego projektu rekomendacja jest prostsza:

**nie używać paid random items w MVP ani P1**.

To zmniejsza ryzyko moderacyjne, prawne i projektowe.

Referencja:
https://create.roblox.com/docs/production/monetization/paid-random-items

## 12. KPI monetyzacyjne

Śledzić:

- payer conversion,
- ARPPU,
- ARPDAU,
- revenue by product,
- purchase timing from first session,
- product attach rate,
- post-purchase retention.

Oficjalny dashboard Roblox pokazuje m.in. revenue, conversion rate, paying users, ARPPU i ARPDAU.

Referencja:
https://create.roblox.com/docs/production/analytics/monetization

## 13. Revenue scenario model

Nie przewidywać przychodu wyłącznie z CCU.

Model:

```text
DailyRevenueRobux ≈ DAU × PayerConversion × ARPPU_Daily
```

Przykład czysto modelowy:

```text
DAU = 10,000
Payer conversion = 1.5%
Paying users/day = 150
ARPPU daily = 120 Robux
Gross in-experience purchase volume = 18,000 Robux/day
```

To nie jest prognoza wyniku projektu. Faktyczny payout twórcy zależy od zasad platformy, typu sprzedaży i aktualnych warunków Roblox/DevEx.

## 14. A/B testing priorities

1. timing pierwszego shop exposure,
2. price/value Credit Pack,
3. 15-min boost vs 30-min boost,
4. permanent utility pass vs cosmetic bundle,
5. shop layout.

Nie testować dark patterns.

## 15. Creator monetization sources

Projekt może z czasem korzystać z więcej niż jednego źródła:

- passes,
- developer products,
- subscriptions P2,
- Creator Rewards, jeśli kwalifikuje się według aktualnych zasad,
- immersive ads, jeśli pasują do doświadczenia i audience.

Każdy kanał należy ponownie zweryfikować przed wdrożeniem.
