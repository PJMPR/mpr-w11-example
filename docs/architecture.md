# Architektura

## Styl i kierunek zaleznosci

Proponowana jest architektura ports and adapters. Model domenowy nie zalezy od Springa, bazy, HTTP ani brokera. Zaleznosci kodu wskazuja do domeny.

```mermaid
flowchart TB
    REST[REST / message adapter] --> APP[Application]
    APP --> DOM[Domain]
    APP --> RP[ScheduleRepository port]
    APP --> AV[SpeakerAvailabilityProvider port]
    APP --> RO[RoomCatalogProvider port]
    APP --> EP[DomainEventPublisher port]
    RP --> DB[(PostgreSQL)]
    AV --> EXT[External contexts]
    RO --> EXT
    EP --> OB[(Outbox / broker)]
```

## Warstwy

### `domain`

`Schedule`, `ScheduledEvent`, value objects, polityki, zdarzenia i bledy jezyka domeny. Bez adnotacji frameworka.

### `application`

Handlery `ScheduleEvent`, `RescheduleEvent`, `AssignRoom`, `CancelEvent`; transakcje, autoryzacja, pobieranie agregatu i danych przez porty, idempotencja oraz publikacja zdarzen. Koordynuje, ale nie implementuje regul konfliktow.

### `adapters.in`

Kontrolery i konsumenci; walidacja formatu, mapowanie DTO na polecenia i bledow na kontrakt API.

### `adapters.out`

Persystencja, klienci katalogu sal i dostepnosci prelegentow, outbox, broker, czas i telemetria.

### `bootstrap`

Start Spring Boot, wiring, profile, bezpieczenstwo, migracje i konfiguracja obserwowalnosci.

```text
pl.example.convention.schedule
|- domain/model, domain/policy, domain/event
|- application/port.in, application/port.out, application/service
|- adapter/in.web, adapter/in.messaging
|- adapter/out.persistence, adapter/out.integration
`- bootstrap
```

**Propozycja do zatwierdzenia:** demonstrator jest modularnym monolitem. Granice pakietow egzekwuja testy architektury; mikroserwis nie jest warunkiem DDD.

## Przeplyw `RescheduleEvent`

```mermaid
sequenceDiagram
    actor Planner
    participant API as Inbound Adapter
    participant UC as RescheduleEvent Handler
    participant AV as Availability Port
    participant Repo as ScheduleRepository
    participant S as Schedule
    participant OB as Outbox
    Planner->>API: eventId, newTimeSlot, expectedVersion
    API->>UC: RescheduleEventCommand
    UC->>AV: availabilityFor(speakerIds)
    AV-->>UC: snapshots
    UC->>Repo: load(scheduleId)
    Repo-->>UC: Schedule(version)
    UC->>S: rescheduleEvent(...)
    S->>S: validate room, speakers, window
    S-->>UC: EventRescheduled
    UC->>Repo: save(schedule, expectedVersion)
    UC->>OB: append in the same transaction
```

## Proponowany stos

Numery wersji nalezy uzgodnic ze standardem organizacji.

- Java w aktualnie wspieranej wersji LTS i Spring Boot;
- Spring Web;
- Spring Data JDBC albo swiadomie skonfigurowane JPA;
- PostgreSQL i Flyway;
- Bean Validation na granicy wejscia, nie zamiast domeny;
- Spring Security, jesli demonstrator obejmie role;
- Micrometer/OpenTelemetry;
- JUnit 5, AssertJ, Testcontainers i ArchUnit;
- broker tylko jesli wymagaja go integracje.

**Propozycja do zatwierdzenia:** Spring Data JDBC jest prostym punktem wyjscia dla jawnej granicy agregatu. JPA wymaga kontroli ladowania i zakazu zmian encji poza rootem.

## Persystencja i wspolbieznosc

- Jeden przypadek uzycia i zapis agregatu stanowia transakcje.
- Wersja realizuje optimistic locking; konflikt daje kontrolowany blad.
- Ograniczenia bazy sa dodatkowa ochrona, nie zamiennikiem domeny.
- Outbox jest zapisywany z agregatem i publikowany asynchronicznie.
- Konsumenci sa idempotentni.

**Propozycja do zatwierdzenia:** polecenia integracyjne zawieraja `commandId`, a API edycyjne `expectedVersion`.

## Strategia testowania

### Testy jednostkowe domeny

Bez Springa i bazy: granice `TimeSlot`, stykajace sie przedzialy, konflikt tej samej sali, brak konfliktu roznych sal, niedostepnosc i kolizje prelegenta, ponowna walidacja po zmianie terminu, atomowa zmiana sali, zwolnienie zasobow po anulowaniu i zakaz zmian `Cancelled`. Warto dodac testy parametryzowane/property-based dla `overlaps`.

### Testy przypadkow uzycia

Porty fake sprawdzaja orkiestracje, brak agregatu, przekazanie snapshotow, zapis wersji, idempotencje i zebranie zdarzen. Mocki tylko tam, gdzie interakcja sama jest kontraktem.

### Testy integracyjne

- repozytorium i optimistic locking na PostgreSQL przez Testcontainers;
- migracje Flyway od pustej bazy;
- atomowy zapis agregatu i outboxa;
- klienty zewnetrzne ze stub serverem;
- serializacja i kompatybilnosc zdarzen.

### Testy architektury, kontraktowe i E2E

ArchUnit blokuje zaleznosc domeny od Springa i omijanie aplikacji. Testy API sprawdzaja walidacje i format bledow. Kontrakty obejmuja konteksty sal, prelegentow i publikacji. Nieliczne E2E pokrywaja zaplanowanie, odrzucenie konfliktu, zmiane terminu i anulowanie.

## Decyzje wymagajace akceptacji

1. Modularny monolit czy osobna jednostka wdrozeniowa?
2. Spring Data JDBC czy JPA i jaki ksztalt mapowania?
3. Synchroniczne pobieranie dostepnosci czy lokalna projekcja zdarzen?
4. Czy jest potrzebny broker i jakie ma gwarancje dostarczenia?
5. Czy transactional outbox jest wymagany w demonstratorze?
6. Jakie sa role, autoryzacja i audyt?
7. Czy konflikt wersji oznacza odswiezenie, retry czy merge?
8. Jak dlugo przechowywac outbox i historie?
9. Jakie wersje Java, Spring Boot i bazy sa standardem organizacji?
