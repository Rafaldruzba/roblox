# Roblox Compliance & Content Safety

## 1. Stan polityk

Dokument przygotowany na podstawie oficjalnych materiałów Roblox dostępnych 2026-08-17.

Najważniejsze: Roblox Creator Hub stwierdza, że doświadczenia **nie mogą zawierać grywalnej treści hazardowej, w tym symulowanego hazardu**. Unplayable gambling content może wpływać na kategorię dojrzałości treści.

Źródło:
https://create.roblox.com/docs/production/promotion/content-maturity

## 2. Kluczowe rozróżnienie

### Playable simulated gambling

Ryzykowne/niedozwolone:

- gracz „obstawia” walutę,
- rezultat jest losowy,
- wynik może dać większą lub mniejszą wartość,
- mechanika imituje slot, ruletkę, blackjack, zakład lub inne casino game.

### Skill minigame

Bezpieczniejszy kierunek:

- brak stawki,
- wynik zależy od inputu gracza,
- jawna scoring table,
- reward zależy od wyniku,
- brak „chance to win”.

## 3. Matryca mechanik

| Mechanika | Status projektu | Powód |
|---|---:|---|
| NPC generują Credits | GREEN | klasyczny tycoon income |
| Kupno maszyny za Credits | GREEN | bezpośrednia wartość |
| Upgrade mnożnika | GREEN | deterministyczna korzyść |
| Memory pairs | GREEN | skill/memory |
| Timing bar | GREEN | wynik z inputu |
| Pattern recall | GREEN | skill/memory |
| City race | GREEN | performance |
| Fixed daily reward | GREEN | brak losowości |
| Daily choice 1 z 3 jawnych nagród | GREEN | jawny wybór |
| Koło fortuny random spin | RED/HIGH RISK | imituje chance-based gambling |
| Slot machine playable | RED | symulowany hazard |
| Roulette playable | RED | symulowany hazard |
| Blackjack/poker za walutę | RED | gambling simulation |
| Robux → spin | RED | paid chance + gambling resemblance |
| Credits → random jackpot | RED | stake/chance mechanic |
| Dekoracyjny niegrywalny element kasynowy | YELLOW | może podnieść maturity / moderation risk |
| Paid random cosmetic item | YELLOW | osobna polityka i disclosure/region requirements |

## 4. Koło fortuny — rekomendacja

Użytkownik pierwotnie zakładał „koło fortuny z zawsze gwarantowaną nagrodą”. To nadal może wyglądać jak mechanika chance-based.

### Zastępstwo

**Timing Reward Dial**:

- segmenty są widoczne,
- wskaźnik porusza się w stały, przewidywalny sposób,
- gracz wybiera moment zatrzymania,
- outcome wynika z timingu,
- nie ma wpisowego.

Jeszcze bezpieczniejsza wersja:

**Daily Reward Board** — wybór jednej z kilku jawnych nagród.

## 5. Karty

Unikać:

- blackjack,
- poker,
- baccarat,
- dealer/bet UI.

Stosować:

- memory pairs,
- sequence cards,
- symbol matching,
- pattern solving.

## 6. Branding

### Ryzykowne słowa w publicznym UX

- Casino,
- Bet,
- Wager,
- Jackpot,
- Slots,
- Roulette,
- Gambling,
- Poker Room.

Samo użycie słowa nie zawsze musi być formalnie zakazane, ale zwiększa prawdopodobieństwo, że experience będzie interpretowane jako hazardowe.

### Rekomendowane słownictwo

- Resort,
- Entertainment Hall,
- Arcade,
- Lounge,
- Attraction,
- Venue,
- Manager,
- Credits,
- Score,
- Reward.

## 7. Paid random items

Roblox dopuszcza określone paid random virtual items pod dodatkowymi wymaganiami, w tym ujawnieniem możliwych wyników i rzeczywistych odds oraz uwzględnieniem regionalnej kwalifikacji przez PolicyService.

Źródła:

- https://create.roblox.com/docs/production/monetization/paid-random-items
- https://create.roblox.com/docs/production/monetization

### Decyzja projektu

MVP i P1: **bez paid random items**.

## 8. Monetization compliance

### Do

- jawny permanent pass,
- jawny boost czasowy,
- jawny pakiet Credits,
- kosmetyka direct-purchase.

### Don't

- Robux za szansę,
- sprzedaż „luck”,
- paid rerolls,
- płatne losowanie reward tier,
- paid entry do random game.

## 9. Content maturity

Jeśli experience zawiera nawet niegrywalne przedstawienia hazardu, może to wpływać na content maturity label. To może ograniczać audience i dystrybucję.

Dlatego rekomendowany MVP nie powinien nawet wizualnie odtwarzać realnych gier kasynowych.

## 10. Advertising

Roblox Advertising Standards zabraniają reklam promujących real-world casinos i gambling. Marketing gry powinien więc unikać materiałów sugerujących realny hazard.

Źródło:
https://en.help.roblox.com/hc/en-us/articles/13722260778260-Advertising-Standards

## 11. Compliance review przed releasem

Przed każdym major releasem:

- ponownie sprawdź Community Standards,
- Content Maturity,
- Monetization policies,
- Paid Random Items policy,
- Advertising Standards,
- Maturity questionnaire.

Polityki platformy mogą się zmieniać.

## 12. Internal compliance checklist

- [ ] Brak stake/wager.
- [ ] Brak playable casino games.
- [ ] Brak random reward kupowanego za Robux.
- [ ] Brak random reward kupowanego za currency purchasable with Robux.
- [ ] Każdy Robux product ma jawną korzyść.
- [ ] Minigame scoring oparty o skill/performance.
- [ ] Rewards są jasno opisane.
- [ ] Marketing nie przedstawia gry jako hazardu.
- [ ] Maturity questionnaire wypełniony zgodnie z faktycznym contentem.
- [ ] Compliance sprawdzone ponownie przed publikacją.
