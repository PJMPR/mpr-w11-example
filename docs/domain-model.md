# Model domenowy

## Granice agregatow

Granice wynikaja z niezmiennikow wymagajacych natychmiastowej spójnosci. Konflikt zachodzi pomiedzy roznymi wydarzeniami, dlatego samodzielny agregat `ScheduledEvent` nie moze go bezpiecznie wykluczyc. Proponowany root `Schedule` atomowo kontroluje rezerwacje w jednej partycji harmonogramu.

**Propozycja do zatwierdzenia:** poczatkowa partycja obejmuje cala edycje `Convention`. Podzial dla duzego programu wymaga mechanizmu nadal gwarantujacego unikalnosc rezerwacji. Regula „jeden rzeczownik = jeden agregat” nie chroni niezmiennikow.

```mermaid
classDiagram
    class Schedule {
      +ScheduleId id
      +ConventionId conventionId
      +ConventionWindow window
      +long version
      +scheduleEvent()
      +rescheduleEvent()
      +assignRoom()
      +cancelEvent()
    }
    class ScheduledEvent {
      +ScheduledEventId id
      +ProgramItemId programItemId
      +EventTitle title
      +TimeSlot timeSlot
      +RoomId roomId
      +Set~SpeakerId~ speakerIds
      +EventStatus status
    }
    class TimeSlot
    class ConventionWindow
    class CancellationReason
    class SpeakerAvailability
    Schedule "1" *-- "0..*" ScheduledEvent
    Schedule *-- ConventionWindow
    ScheduledEvent *-- TimeSlot
    ScheduledEvent o-- CancellationReason
    Schedule ..> SpeakerAvailability : policy input
```

## Agregat `Schedule`

`Schedule` jest jedynym wejsciem do zmian rezerwacji. Chroni brak kolizji sal, brak kolizji prelegentow, zgodnosc stanu wydarzenia z zajetymi zasobami, atomowa zamiane terminu lub sali oraz zgodnosc z `ConventionWindow`. `version` wspiera optimistic locking.

`ScheduledEvent` jest encja wewnetrzna: ma tozsamosc i cykl zycia, ale jego samodzielna zmiana moglaby naruszyc reguly obejmujace inne wydarzenia. Zawiera `ScheduledEventId`, `ProgramItemId`, snapshot `EventTitle`, `TimeSlot`, opcjonalny `RoomId`, zbior `SpeakerId`, `EventStatus` i opcjonalny `CancellationReason`.

## Value Objects

| Value Object | Odpowiedzialnosc |
|---|---|
| `ScheduleId`, `ConventionId`, `ScheduledEventId`, `ProgramItemId`, `RoomId`, `SpeakerId` | Typowane identyfikatory. |
| `TimeSlot` | Niezmienny przedzial i operacja `overlaps`. |
| `ConventionWindow` | Dozwolony zakres czasu oraz `ZoneId`. |
| `EventTitle` | Niepusty snapshot nazwy. |
| `CancellationReason` | Kod i opcjonalny opis przyczyny. |
| `SpeakerAvailability` | Snapshot przedzialow wraz z wersja lub czasem pozyskania. |
| `ScheduleConflict` | Typ konfliktu, zasob i kolidujace identyfikatory; wynik walidacji. |

**Propozycja do zatwierdzenia:** model zapisuje czas jako `Instant`, a prezentuje go w `ConventionWindow.zoneId`.

## Polityki domenowe

- `RoomConflictPolicy` - nakladanie rezerwacji, opcjonalnie z buforem;
- `SpeakerConflictPolicy` - kolizje wydarzen prelegenta;
- `SpeakerAvailabilityPolicy` - zawieranie `TimeSlot` w dostepnosci.

Warstwa aplikacyjna pobiera aktualne snapshoty przez porty i przekazuje je domenie. Model domenowy nie wywoluje infrastruktury.

## Zdarzenia domenowe

| Zdarzenie | Kluczowa tresc | Cel |
|---|---|---|
| `EventScheduled` | IDs, `timeSlot`, `roomId`, `speakerIds`, `occurredAt` | Fakt umieszczenia punktu programu. |
| `EventRescheduled` | IDs, poprzedni i nowy `TimeSlot` | Jawny fakt zmiany terminu. |
| `RoomAssigned` | IDs, `roomId`, `timeSlot` | Pierwsze przypisanie sali. |
| `EventRoomChanged` | poprzedni i nowy `RoomId` | Zmiana istniejacej rezerwacji. |
| `EventCancelled` | IDs, termin, sala, powod | Publikacja, audyt i zwolnienie projekcji zasobow. |

Zdarzenia powstaja dopiero po skutecznej zmianie. `RoomConflictDetected` nie jest zwyklym domain eventem, bo odrzucone polecenie nie zmienia stanu; moze byc metryka. Osobny proces rozwiazywania konfliktow wymaga decyzji biznesowej.

```mermaid
stateDiagram-v2
    [*] --> Scheduled: ScheduleEvent
    Scheduled --> Scheduled: RescheduleEvent
    Scheduled --> Scheduled: AssignRoom / ChangeRoom
    Scheduled --> Cancelled: CancelEvent
    Cancelled --> [*]
```

`ScheduleRepository` zapisuje agregat z wersja optymistyczna. Zdarzenia integracyjne powinny trafic do transactional outbox w tej samej transakcji.

## Decyzje wymagajace akceptacji

1. Partycja agregatu: edycja, dzien czy kalendarze zasobow?
2. Czy `roomId` i `speakerIds` moga byc puste w szkicu?
3. Czy istnieja stany `Draft`, `Published`, `Locked` i jakie operacje dopuszczaja?
4. Czy anulowanie mozna cofnac?
5. Czy `Instant` + `ZoneId` odpowiada regulom biznesowym?
6. Czy odbiorcy potrzebuja osobnych `RoomAssigned` i `EventRoomChanged`?
7. Jaka jest retencja powodow anulowania i audytu?
8. Czy odrzucone konflikty maja stac sie osobnym procesem biznesowym?
