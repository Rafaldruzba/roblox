# Resort Empire — dokumentacja projektu Roblox

> Wersja dokumentacji: 1.0  
> Data: 2026-08-17  
> Status: pre-production / MVP design

## 1. Cel dokumentacji

Ten pakiet opisuje kompletny plan stworzenia gry typu tycoon/management na Roblox, inspirowanej rozwojem luksusowego kasyna/resortu, ale zaprojektowanej tak, aby **nie opierać rozgrywki na grywalnym hazardzie ani symulowanym hazardzie**.

Robocza rekomendowana nazwa produktu: **Resort Empire** / **Neon Resort Tycoon** / **Entertainment Empire**.

Wewnętrznie można traktować projekt jako „casino-management inspired tycoon”, natomiast publiczny gameplay powinien skupiać się na:

- budowie i ulepszaniu własnego lokalu,
- obsłudze NPC,
- kupowaniu maszyn i atrakcji,
- rozwijaniu mnożników ekonomii,
- wykonywaniu zadań w mieście,
- rywalizacji bez stawek i bez utraty przedmiotów,
- opcjonalnych minigrach opartych o skill, pamięć i timing,
- monetyzacji przez bezpośrednie, jawne korzyści.

## 2. Najważniejsza decyzja compliance

Aktualne zasady Roblox wskazują, że doświadczenia nie mogą zawierać grywalnego hazardu, w tym symulowanego hazardu. Sam fakt, że nagroda „zawsze wypada”, nie sprawia automatycznie, że mechanika koła, slotu lub ruletki będzie bezpieczna.

Dlatego w MVP:

- nie ma obstawiania,
- nie ma wpłacania waluty za szansę wygrania większej wartości,
- nie ma grywalnej ruletki, slotów, blackjacka, pokera ani zakładów,
- nie sprzedajemy spinów, ticketów, skrzynek, kluczy ani waluty do losowych rozgrywek,
- minigry mają jasne reguły i wynik oparty o wykonanie gracza,
- zakup za Robux daje z góry znaną korzyść.

Koło fortuny może być rozważone wyłącznie po ponownej weryfikacji polityk i najlepiej zastąpione mechaniką deterministyczną, np. „Reward Dial”, w której gracz wybiera cel przez timing, a nie losowanie.

## 3. Struktura plików

- `01_GAME_BRIEF.md` — wizja produktu, grupa docelowa, filary, core loop.
- `02_MVP_SPEC.md` — dokładny zakres MVP, DoD i rzeczy poza MVP.
- `03_GAMEPLAY_SYSTEMS.md` — ekonomia, NPC, maszyny, questy, multiplayer, progression.
- `04_TECHNICAL_ARCHITECTURE.md` — architektura Roblox/Luau, DataStore, serwer, remotes, bezpieczeństwo.
- `05_MONETIZATION_AND_ECONOMY.md` — model zarobkowy, produkty Robux, balans i guardraile.
- `06_COMPLIANCE_AND_CONTENT.md` — zasady Roblox i matryca bezpiecznych/ryzykownych mechanik.
- `07_ROADMAP_AND_TODO.md` — etapy produkcji i backlog P0/P1/P2.
- `08_ART_UX_AND_CONTENT.md` — styl świata, UI/UX, onboarding, audio i content plan.
- `09_TESTING_ANALYTICS_LIVEOPS.md` — QA, telemetryka, KPI, live ops, release checklist.

## 4. Proponowany model świata

### MVP: jeden Place

Jeden serwer zawiera:

1. **Player Plots** — osobna działka dla każdego gracza na serwerze.
2. **City Hub** — wspólne centrum z zadaniami i sklepami.
3. **Competition Plaza** — eventy multiplayer bez wpisowego i bez stawek.
4. **Showroom** — podgląd maszyn i upgrade'ów.

To pozwala zachować wrażenie własnego „stałego” biznesu dzięki zapisowi DataStore, a jednocześnie daje multiplayer bez komplikowania architektury.

### Po MVP

Jeżeli skala będzie wymagała rozdzielenia świata:

- Place A — Home Resort / personal plot,
- Place B — City Multiplayer,
- Place C — Event Arena,
- MemoryStore — kolejki/eventy,
- TeleportService — przechodzenie pomiędzy Places.

## 5. Filary produktu

1. **Build** — gracz widzi fizyczny rozwój lokalu.
2. **Automate** — NPC generują cash dzięki posiadanym atrakcjom.
3. **Optimize** — układ, poziomy i synergie zwiększają throughput.
4. **Play** — krótkie skillowe minigry dają aktywny dochód.
5. **Compete** — rankingi i eventy multiplayer bez hazardu.
6. **Collect** — skórki, dekoracje, prestiż i kolekcje.

## 6. North-star experience

W ciągu pierwszych 10 minut gracz powinien:

- odebrać własną działkę,
- postawić pierwszą atrakcję,
- zobaczyć pierwszych NPC,
- zarobić pierwsze Credits,
- kupić pierwszy upgrade,
- zagrać jedną minigrę,
- odblokować kawałek nowej przestrzeni,
- zobaczyć ranking lub aktywność innych graczy.

## 7. Referencje oficjalne Roblox

- Content maturity and compliance: https://create.roblox.com/docs/production/promotion/content-maturity
- Paid random items: https://create.roblox.com/docs/production/monetization/paid-random-items
- Monetization overview: https://create.roblox.com/docs/production/monetization
- Passes: https://create.roblox.com/docs/production/monetization/passes
- Developer Products: https://create.roblox.com/docs/production/monetization/developer-products
- Data stores: https://create.roblox.com/docs/cloud-services/data-stores
- Memory stores: https://create.roblox.com/docs/cloud-services/memory-stores
- Securing client-server boundary: https://create.roblox.com/docs/scripting/security/client-server-boundary
- Analytics: https://create.roblox.com/docs/production/analytics

## 8. Zasada projektowa

Jeżeli mechanika wygląda jak „zapłać X, aby mieć szansę dostać Y”, należy uznać ją za **red flag** i przeprojektować przed implementacją.
