# Technical Architecture — Roblox / Luau

## 1. Założenia

- Roblox Universe z jednym Place w MVP.
- Serwer jest źródłem prawdy dla ekonomii.
- Klient odpowiada za UI, prezentację i input.
- Każda operacja ekonomiczna jest walidowana server-side.
- Persistent state: DataStoreService.
- Ephemeral/global coordination po MVP: MemoryStoreService.

## 2. Proponowana struktura projektu

```text
ReplicatedStorage/
  Shared/
    Config/
      MachineConfig.lua
      EconomyConfig.lua
      QuestConfig.lua
      ProductConfig.lua
    Types/
      PlayerDataTypes.lua
    Utils/
      NumberFormat.lua
      TableUtils.lua
  Remotes/
    BuyMachine
    UpgradeMachine
    PlayMinigame
    ClaimQuest
    JoinEvent

ServerScriptService/
  Services/
    DataService.lua
    PlotService.lua
    EconomyService.lua
    MachineService.lua
    NPCService.lua
    QuestService.lua
    EventService.lua
    MonetizationService.lua
    AnalyticsService.lua
    AntiExploitService.lua
  ServerBootstrap.server.lua

StarterPlayer/
  StarterPlayerScripts/
    Controllers/
      HUDController.client.lua
      PlotController.client.lua
      ShopController.client.lua
      TutorialController.client.lua
      MinigameController.client.lua
      EventController.client.lua

StarterGui/
  HUD/
  Shop/
  UpgradePanel/
  QuestPanel/
  EventUI/

Workspace/
  Plots/
  City/
  CompetitionPlaza/
  NPCSpawns/
```

## 3. Service architecture

### DataService

Odpowiedzialność:

- load/save,
- schema migration,
- UpdateAsync,
- session state,
- dirty flag,
- autosave,
- player leaving flush.

### PlotService

- przydzielenie wolnego plotu,
- odtworzenie maszyn,
- kupowanie zone unlocks,
- reset runtime przy wyjściu.

### EconomyService

Jedyny serwis mogący legalnie zmieniać Credits.

API wewnętrzne:

```lua
EconomyService:AddCredits(player, amount, reason)
EconomyService:SpendCredits(player, amount, reason)
EconomyService:GetBalance(player)
```

Każda zmiana zapisuje `reason` do telemetrii/debug log.

### MachineService

- purchase validation,
- upgrade validation,
- runtime machine state,
- revenue calculation.

### NPCService

- spawn budget,
- state machines,
- queue reservations,
- pathfinding,
- despawn.

### QuestService

- event listeners,
- progress,
- rewards,
- daily/weekly reset P1.

### EventService

- tworzenie lobby,
- countdown,
- scoring server-side,
- reward payout.

### MonetizationService

- Pass entitlement checks,
- Developer Product receipt handling,
- idempotency,
- product grants.

### AntiExploitService

- per-remote rate limit,
- payload validation,
- impossible state detection,
- suspicious activity logs.

## 4. Player data schema

```lua
local DefaultData = {
    SchemaVersion = 1,

    Credits = 0,
    LifetimeCredits = 0,

    Plot = {
        Tier = 1,
        UnlockedZones = {1},
        Machines = {},
        GlobalUpgrades = {},
        Decor = {},
    },

    Progression = {
        TutorialStep = 0,
        CityUnlocked = false,
        PrestigeLevel = 0,
    },

    Quests = {
        Active = {},
        Completed = {},
    },

    Stats = {
        NPCServed = 0,
        MinigamesCompleted = 0,
        EventWins = 0,
        PlaySeconds = 0,
    },

    Monetization = {
        GrantedReceiptIds = {},
    },

    Settings = {
        Music = true,
        SFX = true,
    },
}
```

## 5. Save strategy

Roblox DataStore calls są asynchroniczne i podlegają limitom, więc nie zapisujemy każdej pojedynczej transakcji bezpośrednio do DataStore.

Strategia:

1. Load przy join.
2. Trzymaj authoritative session data na serwerze.
3. Oznacz `dirty` po zmianie.
4. Autosave np. cyklicznie w kontrolowanych odstępach.
5. Save przy PlayerRemoving.
6. Save przy BindToClose.
7. Używaj `UpdateAsync()` tam, gdzie ważne jest bezpieczne modyfikowanie stanu.
8. Retry z backoff przy błędach.

## 6. Data migration

Każdy zapis posiada `SchemaVersion`.

Przykład:

```lua
if data.SchemaVersion == 1 then
    data.Plot.Decor = data.Plot.Decor or {}
    data.SchemaVersion = 2
end
```

Nigdy nie zakładać, że wszyscy gracze mają najnowszą strukturę.

## 7. Client-server contract

### Zła architektura

Klient wysyła:

```text
"Dodaj mi 10000 Credits"
```

### Dobra architektura

Klient wysyła intencję:

```text
"Chcę kupić upgrade X dla maszyny Y"
```

Serwer sprawdza:

- czy maszyna należy do gracza,
- czy upgrade istnieje,
- aktualny level,
- poprawny koszt,
- aktualny balance,
- cooldown/rate limit,
- czy request nie jest duplikatem.

Dopiero serwer zmienia stan.

## 8. Remote validation checklist

Dla każdego RemoteEvent/RemoteFunction:

- type check,
- range check,
- ownership check,
- state check,
- cooldown,
- distance check jeśli interakcja wymaga bliskości,
- server-computed price/reward,
- reject NaN/inf i absurdalne wartości,
- log anomalii.

## 9. Purchase flow

### Machine purchase

```text
Client click
→ Remote BuyMachine(machineId, slotId)
→ Server validates config
→ Server validates slot ownership/free
→ Server computes current cost
→ EconomyService SpendCredits
→ MachineService create machine
→ Data marked dirty
→ Server returns success state
```

### Upgrade

```text
Client request
→ validate machine ownership
→ calculate price server-side
→ spend
→ increment level
→ recompute stats
→ replicate visual update
```

## 10. Developer Product receipt safety

Developer Product grant musi być idempotentny.

Praktyczna zasada:

- identyfikuj receipt/purchase token,
- sprawdź, czy wcześniej przyznano,
- przyznaj benefit tylko raz,
- zapisz stan trwały bezpiecznie,
- dopiero wtedy potwierdź przetworzenie.

Nie opierać grantowania na samym `PromptProductPurchaseFinished` jako źródle prawdy.

## 11. NPC performance

Największe ryzyko techniczne: zbyt wielu humanoidów/pathfindingów.

MVP:

- ogranicz NPC per plot,
- preferuj prostą sieć waypointów,
- unikaj ciągłego PathfindingService dla każdego frame,
- re-path tylko przy potrzebie,
- pooling modeli NPC,
- aktualizuj ekonomię tickowo, nie per-frame.

Przykład budżetu startowego:

```text
8 plots × 10 active NPC = 80 NPC max/server
```

Wydajność trzeba zmierzyć na mobile przed zwiększeniem limitu.

## 12. Revenue simulation optimization

Poza dystansem renderowania gracza można rozważyć „statistical simulation” zamiast pełnej AI:

- blisko gracza: fizyczne NPC,
- daleko: licznik throughput generowany z modelu ekonomii,
- stan wizualny synchronizowany po powrocie.

P1/P2, jeśli profiling pokaże potrzebę.

## 13. Multiplayer events

P0 na tym samym serwerze:

- lokalne lobby,
- event state server-side,
- uczestnicy w tabeli,
- wynik kontrolowany przez serwer.

P2 cross-server:

- MemoryStore queues,
- TeleportService,
- oddzielny Event Place.

## 14. Observability

Każdy krytyczny system powinien emitować:

- structured event name,
- player UserId,
- amount/value,
- reason,
- timestamp,
- version/build.

Przykładowe eventy:

```text
currency_earned
currency_spent
machine_bought
machine_upgraded
quest_completed
minigame_completed
event_started
event_completed
purchase_granted
save_failed
remote_rejected
npc_stuck
```

## 15. Configuration-first design

Koszty, mnożniki i produkty trzymamy w config modules, nie hardcodowane w wielu skryptach.

Korzyści:

- szybki balancing,
- mniej bugów,
- łatwiejsze testy,
- łatwiejszy live ops.

## 16. Versioning

Każdy release:

```text
GameVersion = "0.1.0-alpha"
EconomyVersion = 1
DataSchemaVersion = 1
```

Telemetry powinna zawierać wersję, żeby można było porównać zachowanie po update.

## 17. Oficjalne referencje

- DataStoreService: https://create.roblox.com/docs/reference/engine/classes/DataStoreService
- Data stores: https://create.roblox.com/docs/cloud-services/data-stores
- MemoryStoreService: https://create.roblox.com/docs/cloud-services/memory-stores
- Remote events: https://create.roblox.com/docs/scripting/events/remote
- Client/server security: https://create.roblox.com/docs/scripting/security/client-server-boundary
- Security tactics: https://create.roblox.com/docs/scripting/security/security-tactics
- MarketplaceService: https://create.roblox.com/docs/reference/engine/classes/MarketplaceService
