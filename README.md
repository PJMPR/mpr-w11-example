# Fantasy Convention Schedule

Projekt demonstracyjny wspierajacy organizacje konwentu fanow fantastyki. Dotyczy subdomeny **planowania harmonogramu wydarzen**: planowania punktow programu, zmiany terminow, przypisywania sal i odwoływania wydarzen, z uwzglednieniem konfliktow sal oraz dostepnosci prelegentow.

Model domenowy uzywa nazw angielskich, a opis jest prowadzony po polsku. Projekt ma ilustrowac Domain-Driven Design w aplikacji Java/Spring Boot. Repozytorium startowe nie zawieralo kodu ani konfiguracji aplikacji.

## Cel i zakres

- modelowanie na podstawie regul i niezmiennikow, a nie listy rzeczownikow;
- `ScheduleEvent`, `RescheduleEvent`, `AssignRoom` i `CancelEvent`;
- kontrola kolizji sal i dostepnosci prelegentow;
- oddzielenie domeny od integracji, persystencji i interfejsow.

Poza zakresem sa m.in. nabor programu, bilety, rejestracja uczestnikow, rozliczenia, publikacja programu i wysylanie powiadomien. Moga to byc osobne bounded contexts.

## Dokumentacja

- [Domena](docs/domain.md) - kontekst, Ubiquitous Language, przypadki uzycia, reguly i decyzje.
- [Model domenowy](docs/domain-model.md) - agregaty, encje, value objects i zdarzenia domenowe.
- [Architektura](docs/architecture.md) - warstwy, zaleznosci, stos i testowanie.

## Status zalozen

Elementy wykraczajace poza zakres zadania sa oznaczone jako **Propozycja do zatwierdzenia** i zebrane w sekcjach „Decyzje wymagajace akceptacji”. Nie sa uzgodnionymi wymaganiami biznesowymi.
