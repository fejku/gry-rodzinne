

# AGENTS.md

## 1. Cel projektu

Tworzysz aplikację mobilną na Androida, która będzie zawierała kilka różnych gier towarzyskich.

W przyszłości planowane jest dodawanie kolejnych gier, np. gry na literę „P” oraz innych minigier.

**Na obecnym etapie implementujesz wyłącznie grę Taboo.**

Architektura aplikacji powinna jednak od początku uwzględniać możliwość dodawania kolejnych gier bez konieczności przebudowywania całego projektu.

Nie implementuj teraz żadnych innych gier ani ich mechanik. Przygotuj jedynie rozsądną strukturę, która pozwoli je później dodawać.

## 2. Technologia

Preferowany stos technologiczny:

- Kotlin
- Android Studio
- Jetpack Compose
- Material 3
- ViewModel
- Kotlin Coroutines
- StateFlow
- kotlinx.serialization

Aplikacja ma działać na Androidzie.

## 3. Język aplikacji

- Cała aplikacja ma być w języku polskim.
- Nie dodawaj wyboru języka.
- Nazwy ekranów, przyciski, komunikaty i teksty mają być po polsku.

## 4. Architektura aplikacji

Aplikacja ma mieć główny ekran, z którego użytkownik będzie mógł w przyszłości wybierać różne gry.

Przykładowa docelowa struktura:

- Ekran główny aplikacji – lista dostępnych gier.
- Moduł Taboo – pierwsza zaimplementowana gra.
- Kolejne moduły gier – dodawane w przyszłości.

Na obecnym etapie:

- Na ekranie głównym umieść Taboo jako dostępną grę.
- Możesz przygotować miejsce na przyszłe gry, ale nie implementuj ich.
- Nie twórz fikcyjnych mechanik ani niepotrzebnych ekranów dla niezrealizowanych gier.
- Nie mieszaj logiki Taboo z logiką głównej nawigacji aplikacji.

Zadbaj o oddzielenie odpowiedzialności:

- Główna aplikacja odpowiada za ekran wyboru gry i nawigację.
- Moduł Taboo odpowiada za konfigurację, przebieg rozgrywki i wyniki.
- Logika poszczególnych gier powinna być możliwie niezależna.

Nie twórz nadmiernie rozbudowanej architektury. Ma być prosta, czytelna i łatwa do rozwijania.

## 5. Zasady gry Taboo

Taboo to gra towarzyska na jednym telefonie.

Przebieg:

1. Użytkownik dodaje graczy.
2. Użytkownik wybiera czas rundy.
3. Rozpoczyna się gra.
4. Pierwszy gracz otrzymuje hasło oraz listę słów zakazanych.
5. Gracz próbuje przekazać hasło pozostałym osobom, nie używając słów zakazanych.
6. Pozostali gracze próbują odgadnąć hasło.
7. Za każde poprawnie odgadnięte hasło osoba czytająca otrzymuje 1 punkt.
8. Za pominięte hasło nie przyznaje się punktu.
9. Po zakończeniu czasu następuje koniec tury gracza.
10. Kolejka przechodzi do następnego gracza.
11. Każdy gracz rozgrywa jedną turę.
12. Po zakończeniu tur wszystkich graczy wyświetla się ranking wyników.

Gra odbywa się na jednym urządzeniu. Nie potrzeba logowania ani połączenia z internetem.

## 6. Konfiguracja gry

Przed rozpoczęciem użytkownik może:

- Dodać od 2 do 4 graczy.
- Wpisać nazwy graczy.
- Wybrać czas rundy: 30, 60, 90 lub 120 sekund.

Nie dodawaj:

- Drużyn.
- Logowania.
- Serwera.
- Reklam.
- Kategorii haseł wybieranych przez użytkownika.
- Wyboru języka.

## 7. Ekrany gry Taboo

### Ekran konfiguracji

Powinien umożliwiać:

- Dodawanie graczy.
- Usuwanie graczy.
- Edytowanie nazw.
- Wybór czasu rundy.
- Rozpoczęcie gry.

Walidacja:

- Minimum 2 graczy.
- Maksimum 4 graczy.
- Nazwy nie mogą być puste.
- Nie pozwalaj rozpocząć gry, jeśli konfiguracja jest nieprawidłowa.

### Ekran rozgrywki

Powinien wyświetlać:

- Nazwę aktualnego gracza.
- Aktualne hasło.
- Słowa zakazane.
- Pozostały czas.
- Liczbę zdobytych punktów.
- Przycisk „Dobrze”.
- Przycisk „Pomiń”.

Przycisk „Dobrze” przyznaje aktualnemu graczowi 1 punkt i wyświetla kolejne hasło.

Przycisk „Pomiń” wyświetla kolejne hasło bez przyznawania punktu.

Timer powinien automatycznie zakończyć turę po upływie wybranego czasu.

### Ekran wyników

Po zakończeniu tur wszystkich graczy wyświetl:

- Ranking graczy.
- Liczbę punktów każdego gracza.
- Wyróżnienie zwycięzcy.
- Przycisk „Zagraj ponownie”.
- Przycisk „Powrót do menu”.

Ranking powinien być sortowany malejąco według liczby punktów.

## 8. Ponowna gra i reset

Przycisk „Zagraj ponownie”:

- Zachowuje nazwy graczy.
- Zachowuje wybrany czas rundy.
- Zeruje punkty wszystkich graczy.
- Rozpoczyna nową rozgrywkę od pierwszego gracza.

Przycisk „Powrót do menu”:

- Zatrzymuje timer.
- Czyści stan aktualnej rozgrywki.
- Wraca do głównego ekranu aplikacji.

## 9. Modele danych

W projekcie istnieją już modele danych dostarczone przez użytkownika.

Przeanalizuj istniejący kod przed wprowadzaniem zmian.

### Player

```kotlin
data class Player(
    val id: Int,
    val name: String,
    val points: Int = 0
)
```

### TabooCard

```kotlin
@Serializable
data class TabooCard(
    val haslo: String,
    val zakazane: List<String>,
    val kategoria: String? = null
)
```

### GameState

Docelowy model stanu gry Taboo:

```kotlin
data class GameState(
    val players: List<Player> = emptyList(),
    val currentPlayerIndex: Int = 0,
    val currentCard: TabooCard? = null,
    val timeLeft: Int = 60,
    val roundDuration: Int = 60,
    val roundActive: Boolean = false,
    val gameStarted: Boolean = false,
    val gameFinished: Boolean = false
) {
    val currentPlayer: Player?
        get() = players.getOrNull(currentPlayerIndex)
}
```

Jeżeli w istniejącym projekcie modele mają inne nazwy lub dodatkowe pola, najpierw sprawdź ich wykorzystanie i dopiero potem zdecyduj o koniecznych zmianach.

Nie usuwaj istniejących danych ani funkcjonalności bez uzasadnienia.



10. Plik JSON – baza danych gier

W projekcie istnieje jeden wspólny plik JSON zawierający dane dla różnych gier.

Plik jest przygotowany tak, aby w przyszłości można było dodawać kolejne gry bez konieczności zmiany jego podstawowej struktury.

Przykładowa struktura:

[
  {
    "tytul": "Rodzinny zestaw gier",
    "wiek": "około 10 lat",
    "jezyk": "pl",
    "gry": {
      "gra_na_p": {
        "zasady": "Opisz hasło wyłącznie słowami zaczynającymi się na literę P. Zestaw dostosowany do dzieci około 10 lat.",
        "hasla": [
          "Kot",
          "Pies"
        ]
      },
      "taboo": {
        "zasady": "Opisz hasło, nie używając pięciu zakazanych słów. Zestaw dostosowany do dzieci około 10 lat.",
        "karty": [
          {
            "haslo": "Kot",
            "zakazane": [
              "miauczy",
              "mruczy",
              "mleko",
              "mysz",
              "zwierzę"
            ]
          },
          {
            "haslo": "Pies",
            "zakazane": [
              "szczeka",
              "buda",
              "kość",
              "ogon",
              "zwierzę"
            ]
          }
        ]
      }
    }
  }
]

Wymagania dotyczące odczytu danych

Zachowaj istniejący format JSON.

Nie zmieniaj nazw pól ani struktury pliku bez wyraźnej potrzeby.

Plik zawiera tablicę zestawów gier.

Każdy zestaw posiada tytuł, informację o wieku, język oraz obiekt gry.

Każda gra ma własne zasady i własne dane.

Gry są identyfikowane przez klucze, np. taboo i gra_na_p.

Implementacja Taboo

Na obecnym etapie zaimplementuj odczyt wyłącznie danych z:

gry.taboo

Wykorzystuj:

zasady – opis zasad gry.

karty – listę kart Taboo.

haslo – hasło do odgadnięcia.

zakazane – listę pięciu słów zakazanych.

Dane kart powinny być mapowane na istniejący model TabooCard, jeśli jego struktura jest zgodna.

Przykładowy model:

@Serializable
data class TabooCard(
    val haslo: String,
    val zakazane: List<String>
)

Można również przygotować model opisujący dane gry:

@Serializable
data class TabooGameData(
    val zasady: String,
    val karty: List<TabooCard>
)

Oraz modele reprezentujące strukturę całego pliku:

@Serializable
data class GameCollection(
    val tytul: String,
    val wiek: String,
    val jezyk: String,
    val gry: GamesData
)

@Serializable
data class GamesData(
    val taboo: TabooGameData
)

Jeżeli plik zawiera więcej niż jeden zestaw, repozytorium powinno obsługiwać listę GameCollection, a nie pojedynczy obiekt.

Uwaga: model GamesData może być na obecnym etapie ograniczony do Taboo, ale rozwiązanie powinno umożliwiać późniejsze dodanie kolejnych pól odpowiadających innym grom.

Wybór zestawu

Na obecnym etapie nie dodawaj ekranu wyboru zestawu, jeśli nie jest potrzebny do podstawowej rozgrywki.

Możesz przyjąć pierwszy dostępny zestaw z pliku JSON.

Nie dodawaj teraz obsługi gra_na_p do logiki gry ani interfejsu. Jej implementacja nastąpi w przyszłości.

Repozytorium danych

Odczyt pliku JSON powinien być oddzielony od logiki rozgrywki.

Zalecane rozwiązanie:

GameRepository – odpowiada za odczyt wspólnego pliku JSON.

TabooGameData – reprezentuje dane potrzebne grze Taboo.

TabooCard – reprezentuje pojedynczą kartę.

Repozytorium powinno obsługiwać błędy odczytu i deserializacji oraz przekazywać czytelny komunikat o problemie.

Gra ma działać offline, korzystając z lokalnego pliku JSON.



## 11. Logika gry i timer

Logika rozgrywki powinna znajdować się w ViewModelu, a nie bezpośrednio w komponentach UI.

Zalecane funkcje:

- `startGame()`
- `startTimer()`
- `correctAnswer()`
- `skipCard()`
- `nextCard()`
- `endRound()`
- `finishGame()`
- `playAgain()`
- `returnToMenu()`

Stan gry udostępniaj przez StateFlow.

Timer powinien być realizowany przy użyciu Coroutines.

Ważne:

- Timer nie może działać po zakończeniu rundy.
- Timer nie może działać po powrocie do menu.
- Nie można zdobywać punktów po zakończeniu rundy.
- Zakończenie rundy musi być bezpieczne przy jednoczesnym wywołaniu przez timer i przycisk.
- Zakończenie rundy nie może zostać wykonane wielokrotnie.
- Po zakończeniu ostatniej rundy należy wyświetlić wyniki.
- Po zmianie gracza należy poprawnie zresetować czas.

## 12. Wygląd aplikacji

Interfejs powinien być:

- Nowoczesny.
- Czytelny.
- Estetyczny.
- Intuicyjny.
- Dopasowany do telefonu.
- Zbudowany w Jetpack Compose i Material 3.

Zadbaj o spójność wizualną głównego ekranu aplikacji i modułu Taboo.

Ekran gry powinien przede wszystkim eksponować hasło i słowa zakazane, ponieważ są najważniejsze podczas rozgrywki.

Przyciski „Dobrze” i „Pomiń” powinny być łatwo dostępne.

Nie komplikuj interfejsu niepotrzebnymi elementami.

## 13. Ważne zasady implementacji

1. Najpierw przeanalizuj cały istniejący projekt.
2. Sprawdź aktualną strukturę katalogów i plików.
3. Sprawdź istniejące modele danych.
4. Sprawdź plik JSON z hasłami.
5. Nie nadpisuj bez potrzeby istniejących plików.
6. Nie twórz duplikatów klas i funkcji.
7. Nie zmieniaj nazw istniejących elementów bez uzasadnienia.
8. Nie usuwaj działających funkcjonalności.
9. Nie dodawaj bibliotek, jeśli nie są potrzebne.
10. Nie implementuj innych gier niż Taboo.
11. Nie twórz rozbudowanych abstrakcji tylko na potrzeby przyszłych funkcji.
12. Kod powinien być czytelny, uporządkowany i łatwy do dalszego rozwijania.
13. Zadbaj o poprawne importy i kompilację projektu.

## 14. Testowanie

Sprawdź przede wszystkim:

- Dodawanie i usuwanie graczy.
- Walidację liczby graczy.
- Wybór czasu rundy.
- Przyznawanie punktów.
- Pomijanie haseł.
- Automatyczne zakończenie rundy.
- Przechodzenie do kolejnego gracza.
- Zakończenie całej gry.
- Poprawność rankingu.
- Ponowną grę.
- Powrót do menu.
- Zatrzymywanie timera.
- Ładowanie haseł z JSON.
- Działanie bez internetu.

Jeśli to możliwe, dodaj testy jednostkowe logiki ViewModelu.

## 15. Kryteria zakończenia

Implementacja jest zakończona, gdy:

- Aplikacja uruchamia się poprawnie.
- Na ekranie głównym można wybrać Taboo.
- Można skonfigurować graczy i czas rundy.
- Można rozegrać pełną grę.
- Punkty są prawidłowo naliczane.
- Timer działa poprawnie.
- Po zakończeniu wszystkich tur wyświetla się ranking.
- Można rozpocząć ponowną grę.
- Można wrócić do głównego menu.
- Gra działa offline.
- Projekt poprawnie się kompiluje.
- Struktura projektu pozwala w przyszłości dodawać kolejne gry bez przebudowywania całej aplikacji.

**Najważniejsze:** obecnie priorytetem jest kompletna, stabilna i dobrze działająca gra Taboo. Przygotuj aplikację na przyszłe rozszerzenia, ale nie implementuj ich przedwcześnie.

