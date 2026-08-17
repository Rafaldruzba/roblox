# Art Direction, UX & Content

## 1. Visual identity

Kierunek: **neon luxury entertainment resort**.

Inspiracje wizualne:

- nowoczesne lobby hotelowe,
- nocne centrum miasta,
- premium arcade,
- skyline,
- LED/neon signage,
- złote i chromowane akcenty jako materiały, bez kopiowania realnych marek.

## 2. Dlaczego nie literalne kasyno

Literalne sloty, ruletki i stoły hazardowe tworzą niepotrzebne ryzyko moderacyjne i mogą wpływać na maturity. To nie jest potrzebne do głównej fantazji „buduję luksusowy biznes”.

Zamiast tego maszyny powinny przypominać:

- futuristic terminals,
- puzzle stations,
- timing attractions,
- memory tables,
- interactive light installations.

## 3. Color system

Przykładowy kierunek, nie techniczny constraint:

- dark navy/graphite background,
- neon cyan/purple accents,
- gold dla premium/luxury,
- green tylko dla income/success,
- red głównie dla error/destructive action.

## 4. Plot visual progression

### Tier 1

- mały lokal,
- proste ściany,
- kilka stanowisk,
- mało światła.

### Tier 2

- neon signs,
- lepsza podłoga,
- dekoracje,
- więcej NPC.

### Tier 3

- duże witryny,
- efektowne ceiling lights,
- lounge,
- VIP lane.

Każdy tier musi być wizualnie oczywisty bez czytania statystyk.

## 5. Machine visual tiers

Poziomy 1–3: podstawowy model.

Poziomy 4–6:

- dodatkowe światła,
- bardziej premium obudowa.

Poziomy 7–9:

- animowane ekrany,
- particles ograniczone wydajnościowo.

Poziom 10:

- charakterystyczny mastery look.

## 6. HUD

Stałe elementy:

- Credits,
- current quest,
- plot level/progress,
- City/Event button po unlocku.

Nie pokazywać 8 różnych walut.

## 7. Purchase UX

Po kliknięciu maszyny:

```text
[Machine Name]
Level 4 → 5
Revenue: 48 → 60
Cycle: 12.0s → 11.2s
Cost: 3,500 Credits
[UPGRADE]
```

Gracz widzi konkretną zmianę przed zakupem.

## 8. Tutorial UX

Tutorial nie powinien być ścianą tekstu.

Flow:

1. kamera pokazuje pusty plot,
2. highlight first purchase pad,
3. po zakupie kamera pokazuje nadchodzącego NPC,
4. floating income +20,
5. upgrade pulse,
6. odblokowanie City button.

## 9. Feedback loop

Każdy zakup powinien mieć przynajmniej 2 z 3:

- visual change,
- audio feedback,
- number/income change.

Najlepsze upgrade'y mają wszystkie 3.

## 10. NPC readability

Archetypy rozpoznawalne po:

- outfit,
- icon nad głową,
- movement style,
- reward tier indicator opcjonalny.

Nie używać nazw sugerujących gambler/high roller.

Lepsze:

- Visitor,
- Enthusiast,
- VIP Guest.

## 11. City map layout

```text
[Player Plots]
      |
[Main Avenue]
  /    |     \
Jobs  Plaza  Showroom
        |
 Competition
```

City ma być małe w MVP — dojście do eventu nie powinno być długim pustym spacerem.

## 12. Content cadence

Każdy większy update powinien preferować:

1. 1 nową atrakcję,
2. 1 nowy quest/event,
3. 1 kosmetyczny set,
4. balans/QoL.

Nie dokładać wyłącznie kolejnych mnożników.

## 13. Store page positioning

Marketing powinien sprzedawać:

- budowę,
- tłumy NPC,
- rozwój od małego lokalu do wieżowca,
- multiplayer city,
- eventy.

Przykładowe claimy:

- Build your entertainment empire.
- Upgrade attractions and attract VIP guests.
- Compete in city challenges.
- Grow from a tiny venue to a luxury tower.

Nie używać w materiałach promocyjnych motywów „win big”, „bet”, „jackpot”.

## 14. Audio

- upbeat electronic/lounge,
- krótkie reward cues,
- osobny SFX upgrade,
- delikatny crowd ambience,
- minigame timing ticks bez imitowania slot machine sounds.

## 15. Accessibility

- informacje nie mogą opierać się tylko na kolorze,
- toggles dla music/SFX,
- czytelna czcionka mobile,
- małe ilości tekstu w action UI,
- countdown także wizualny,
- nie wymagać ekstremalnie szybkiego timingu w podstawowym progression path.
