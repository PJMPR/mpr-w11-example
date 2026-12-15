# Domena: Schedule Planning

## Kontekst biznesowy i granice

Organizator konwentu uklada wiele rownoleglych wydarzen prowadzonych przez prelegentow w salach o ograniczonej dostepnosci. `Schedule Planning` odpowiada za decyzje, **kiedy** i **gdzie** odbedzie sie przyjety punkt programu, oraz za wykrywanie konfliktow harmonogramu.

W zakresie sa planowanie wydarzenia, zmiana terminu, przypisanie lub zmiana sali, odwolanie wydarzenia, konflikt rezerwacji sal i dostepnosc prelegentow. Poza zakresem sa ocena zgloszen, profile prelegentow, wyposazenie sal, bilety, publikacja i powiadomienia.

```mermaid
flowchart LR
    PS[Program Submission] -->|AcceptedProgramItem| SP[Schedule Planning]
    RM[Room Management] -->|Room data| SP
    SM[Speaker Management] -->|Speaker availability| SP
    SP -->|Schedule changes| PP[Program Publication]
    SP -->|Cancellation| NT[Notifications]
```

Integracje sa propozycja podzialu odpowiedzialnosci. Kontekst planowania przechowuje tylko potrzebne identyfikatory i snapshoty, nie pelne modele innych kontekstow.

## Aktorzy

| Aktor | Cel |
|---|---|
| `Schedule Planner` | Uklada harmonogram, zmienia terminy i sale, analizuje konflikty. |
| `Program Coordinator` | Zleca zmiany i odwoluje wydarzenia. |
| `Speaker` | Deklaruje dostepnosc w zewnetrznym kontekscie. |
| `Room Management` | Dostarcza katalog i dostepnosc sal. |
| `Program Publication` | Odbiera zatwierdzone zmiany harmonogramu. |

**Propozycja do zatwierdzenia:** `Schedule Planner` i `Program Coordinator` maja rozne uprawnienia, a odwolanie opublikowanego wydarzenia wymaga roli koordynatora.

## Ubiquitous Language

| Termin | Znaczenie |
|---|---|
| `Convention` | Konkretna edycja konwentu i jej ramy czasowe. |
| `Schedule` | Harmonogram edycji oraz granica spójnosci rezerwacji zasobow. |
| `ScheduledEvent` | Punkt programu umieszczany w harmonogramie; nie domain event. |
| `TimeSlot` | Polotwarty przedzial `[startsAt, endsAt)`; stykajace sie przedzialy nie koliduja. |
| `RoomBooking` | Rezerwacja `RoomId` dla aktywnego wydarzenia w `TimeSlot`. |
| `SpeakerAvailability` | Przedzialy, w ktorych `SpeakerId` moze prowadzic wydarzenie. |
| `Scheduled` | Stan aktywnego wydarzenia. |
| `Cancelled` | Stan wydarzenia, ktore nie zajmuje juz zasobow. |
| `RoomConflict` | Nakladanie sie aktywnych rezerwacji tej samej sali. |
| `SpeakerConflict` | Nakladanie sie aktywnych wydarzen tego samego prelegenta. |
| `Reschedule` | Atomowa zmiana terminu z ponowna walidacja ograniczen. |
| `AssignRoom` | Atomowe przypisanie lub zmiana sali. |

W kodzie nalezy unikac niejednoznacznego `Event`: `ScheduledEvent` oznacza punkt programu, a `EventRescheduled` zdarzenie domenowe.

## Przypadki uzycia

### `ScheduleEvent`

Planista wskazuje przyjety punkt programu, `TimeSlot`, prelegentow i opcjonalnie sale. System sprawdza ramy konwentu, dostepnosc i inne wydarzenia prelegentow oraz - gdy podano sale - jej rezerwacje. Po sukcesie tworzy `ScheduledEvent` i `EventScheduled`.

### `RescheduleEvent`

System sprawdza nowy `TimeSlot` wzgledem ram konwentu, dostepnosci prelegentow, ich innych wydarzen i przypisanej sali. Zmiana jest atomowa; blad zachowuje poprzedni termin i rezerwacje. Sukces tworzy `EventRescheduled`.

### `AssignRoom`

System odrzuca operacje dla wydarzenia odwolnego lub przy konflikcie sali. Nowa sala zastepuje poprzednia w jednej transakcji. Powstaje `RoomAssigned` albo `EventRoomChanged`.

### `CancelEvent`

Uprawniony aktor podaje powod. System ustawia `Cancelled`, zwalnia ograniczenia sali i prelegentow oraz tworzy `EventCancelled`.

**Propozycja do zatwierdzenia:** anulowanie jest nieodwracalne; ponowne zaplanowanie wymaga nowego `ScheduledEvent`.

## Reguly biznesowe i niezmienniki

1. Poczatek `TimeSlot` poprzedza koniec.
2. Aktywne wydarzenie miesci sie w ramach konwentu.
3. Jedna sala nie obsluguje dwoch nieodwolanych wydarzen o nakladajacym sie czasie.
4. Kazdy przypisany prelegent jest dostepny przez caly `TimeSlot`.
5. Prelegent nie prowadzi nakladajacych sie, aktywnych wydarzen.
6. Zmiana terminu sprawdza ponownie sale i wszystkich prelegentow.
7. Zmiana sali jest atomowa i nie pozostawia czesciowej rezerwacji.
8. `Cancelled` nie zajmuje zasobow i nie moze byc dalej przenoszone.
9. Czasy sa porownywane w jawnej strefie konwentu.

### Propozycje do zatwierdzenia

- `TimeSlot` jest polotwarty.
- Wydarzenie ma co najmniej jednego prelegenta.
- Szkic moze zawierac wydarzenie bez sali, ale publikacja nie.
- Miedzy rezerwacjami sal obowiazuje konfigurowalny bufor.
- Dostepnosc prelegenta jest twardym ograniczeniem, nie ostrzezeniem.
- Zmiana dostepnosci po zaplanowaniu zglasza konflikt, lecz nie przesuwa wydarzen.
- Konflikt odrzuca polecenie z lista kolidujacych wydarzen; system niczego nie przesuwa automatycznie.
- Optimistic locking odrzuca zmiane oparta na nieaktualnej wersji.

## Decyzje wymagajace akceptacji

1. Czy szkic dopuszcza brak sali i jakie sa warunki publikacji?
2. Czy kazde wydarzenie musi miec prelegenta (co z przerwami i blokami technicznymi)?
3. Czy dostepnosc prelegenta jest twarda, czy mozna zaakceptowac wyjatek?
4. Czy wymagany jest bufor sali i jak go wyznaczac?
5. Czy anulowanie jest nieodwracalne i kto moze anulowac po publikacji?
6. Jak obslugiwac pozniejsza zmiane dostepnosci prelegenta?
7. Czy `Schedule` obejmuje edycje, dzien, czy inna partycje transakcyjna?
8. Czy system tylko odrzuca konflikty, czy proponuje alternatywy?
9. Ktore systemy sa zrodlami prawdy dla konwentu, sal i prelegentow?
