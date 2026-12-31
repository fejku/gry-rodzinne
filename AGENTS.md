# AGENTS.md — Projekt gry Taboo na Androida

## 1. Rola agenta

Jesteś programistą Android odpowiedzialnym za implementację gry imprezowej typu Taboo.

Twoim zadaniem jest stworzenie działającej aplikacji Android na podstawie istniejącego projektu, z zachowaniem już napisanej logiki i modeli danych, o ile są poprawne.

Pracuj bezpośrednio na istniejącym kodzie. Nie twórz niepotrzebnie nowych struktur ani nie przepisuj działających elementów.

Najważniejszy cel: dostarczyć kompletną, stabilną i estetyczną grę, którą można uruchomić na telefonie i wykorzystać podczas spotkania towarzyskiego.

---

## 2. Koncepcja gry

Gra jest polską wersją gry typu Taboo.

### Zasady rozgrywki

- W grze uczestniczy minimum 2 osoby.
- Każdy uczestnik jest osobnym graczem.
- Nie ma drużyn.
- Jedna osoba w danym momencie czyta hasła z telefonu.
- Pozostali uczestnicy próbują odgadnąć hasło.
- Osoba czytająca nie może używać słów zakazanych.
- Za każde poprawnie odgadnięte hasło osoba czytająca otrzymuje 1 punkt.
- Za pominięte hasło nie przyznaje się punktu.
- Każdy gracz otrzymuje jedną rundę na turę.
- Po zakończeniu rundy następuje kolejka kolejnego gracza.
- Po rozegraniu rund przez wszystkich graczy wyświetlany jest ranking.

### Język

- Aplikacja jest wyłącznie w języku polskim.
- Nie implementować wyboru języka.
- Nie implementować tłumaczeń.
- Wszystkie komunikaty, przyciski i etykiety muszą być po polsku.

### Zakres aplikacji

Aplikacja ma być prosta i szybka w obsłudze.

Nie implementować:
- Ekranu instrukcji i zasad gry.
- Systemu drużyn.
- Logowania.
- Kont użytkowników.
- Serwera ani backendu.
- Trybu online.
- Synchronizacji między urządzeniami.
- Reklam.
- Niepotrzebnych ustawień.

Gra ma działać offline.

---

## 3. Technologie

Preferowany stos technologiczny:

- Kotlin.
- Android Studio.
- Jetpack Compose.
- Material 3.
- ViewModel.
- Kotlin Coroutines.
- StateFlow.
- kotlinx.serialization do odczytu JSON.

Nie dodawać bibliotek bez uzasadnienia.

Jeżeli projekt już wykorzystuje inne poprawne rozwiązanie, zachować istniejącą konfigurację, zamiast wymuszać migrację.

---

## 4. Struktura ekranów

Aplikacja powinna mieć cztery główne widoki.

### 4.1 HomeScreen

Ekran startowy.

Elementy:
- Nazwa gry: TABOO.
- Krótki podtytuł.
- Duży przycisk START.

Nie dodawać przycisku zasad, ustawień języka ani zbędnych opcji.

Kliknięcie START przechodzi do konfiguracji graczy.

### 4.2 SetupScreen

Ekran konfiguracji rozgrywki.

Elementy:

1. Nagłówek „Kto gra?”.
2. Pole tekstowe do wpisania imienia gracza.
3. Przycisk „Dodaj gracza”.
4. Lista dodanych graczy.
5. Możliwość usunięcia gracza z listy.
6. Wybór czasu rundy.
7. Przycisk „Zaczynamy!”.

Dostępne czasy rundy:
- 30 sekund.
- 60 sekund.
- 90 sekund.
- 120 sekund.

Wymagania:
- Minimum 2 graczy.
- Maksymalnie 4 graczy na początek.
- Nie można dodać pustego imienia.
- Usuwanie gracza musi aktualizować listę.
- Nie dopuszczać do przypadkowego dodania pustych lub powtarzających się imion.
- Po rozpoczęciu gry punkty wszystkich graczy wynoszą 0.

### 4.3 GameScreen

Najważniejszy ekran aplikacji.

Wyświetlane informacje:

- Imię aktualnego gracza.
- Informacja „TERAZ CZYTA”.
- Licznik czasu w formacie MM:SS.
- Aktualny wynik gracza.
- Główne hasło.
- Lista słów zakazanych.

Przyciski:

- „START RUNDY”.
- „ZGADNIĘTE +1 PKT”.
- „POMIŃ”.
- „ZAKOŃCZ RUNDĘ”.

Zachowanie:

- Przed rozpoczęciem rundy wyświetlany jest przycisk START RUNDY.
- Po uruchomieniu timera pojawiają się przyciski ZGADNIĘTE i POMIŃ.
- ZGADNIĘTE zwiększa wynik aktualnego gracza o 1 i wyświetla kolejne hasło.
- POMIŃ wyświetla kolejne hasło bez przyznawania punktu.
- ZAKOŃCZ RUNDĘ kończy aktualną rundę.
- Po upływie czasu runda kończy się automatycznie.
- Po zakończeniu rundy przechodzimy do następnego gracza.
- Po ostatnim graczu przechodzimy do ekranu wyników.

Timer nie może resetować się przy ponownym renderowaniu Compose.

Timer powinien być kontrolowany przez ViewModel.

Nie pozwalać na wielokrotne uruchomienie tego samego timera.

### 4.4 ResultScreen

Ekran końcowy.

Elementy:

- Nagłówek „KONIEC GRY!”.
- Wyróżniony zwycięzca.
- Liczba zdobytych punktów zwycięzcy.
- Ranking wszystkich graczy.
- Przycisk „ZAGRAJ PONOWNIE”.
- Przycisk „MENU GŁÓWNE”.

Ranking sortowany malejąco według liczby punktów.

Przy remisie należy pokazać wszystkich graczy z równą liczbą punktów na tej samej pozycji.

Ponowna gra:
- Zachowuje listę graczy.
- Zachowuje wybrany czas rundy.
- Zeruje wszystkie punkty.
- Rozpoczyna grę od pierwszego gracza.

Powrót do menu:
- Zatrzymuje timer.
- Czyści aktualny stan gry.
- Przechodzi do ekranu startowego.

---

## 5. Modele danych

Istniejące modele:

### Player.kt

```kotlin
data class Player(
    val id: Int,
    val name: String,
    val points: Int = 0
)
```

### TabooCard.kt

```kotlin
import kotlinx.serialization.Serializable

@Serializable
data class TabooCard(
    val haslo: String,
    val zakazane: List<String>,
    val kategoria: String? = null
)
```

### GameState.kt

Docelowa struktura:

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

Uwaga: wcześniejsza właściwość `teams` ma zostać zastąpiona przez `players`.

Nie implementować drużyn.

---

## 6. GameViewModel

GameViewModel odpowiada za całą mechanikę gry.

Wymagane funkcje:

```kotlin
startGame(players, duration)
startTimer()
correctAnswer()
skipCard()
endRound()
finishRound()
playAgain()
returnToMenu()
```

### Zasady implementacji

- Stan udostępniać przez StateFlow.
- Aktualizować stan przez MutableStateFlow.
- Timer implementować przy użyciu viewModelScope i coroutines.
- Nie umieszczać logiki gry w composable.
- Nie wykonywać operacji blokujących główny wątek.

### Punktacja

Za każde poprawnie odgadnięte hasło:

```kotlin
points = points + 1
```

Punkt otrzymuje aktualny czytający, nie osoba zgadująca.

Pominięcie hasła nie zmienia punktacji.

### Timer

- Uruchamia się po kliknięciu START RUNDY.
- Odlicza sekundy.
- Przy osiągnięciu 0 automatycznie kończy rundę.
- Po zakończeniu rundy nie może dalej odliczać.
- Nie może działać kilka timerów jednocześnie.
- Musi zostać zatrzymany przy opuszczeniu gry i usunięciu ViewModelu.

### Losowanie haseł

- Hasła losowane z lokalnego JSON.
- Nie powinny powtarzać się w ramach jednego cyklu talii.
- Po wykorzystaniu całej talii można ponownie ją potasować.
- Nie pokazywać tej samej karty bezpośrednio po sobie, jeżeli dostępne są inne karty.
- Pusta baza haseł powinna zostać obsłużona jako błąd, a nie powodować crash aplikacji.

### Zakończenie rundy

Po zakończeniu rundy:

- Zatrzymać timer.
- Zablokować przyciski punktacji.
- Przejść do następnego gracza.
- Przywrócić początkowy czas rundy.
- Wylosować następne hasło.

Po zakończeniu rundy ostatniego gracza:

- Ustawić gameFinished = true.
- Pokazać ResultScreen.

---

## 7. JSON i dane gry

Hasła są już dostarczone w pliku JSON.

Nie generować nowej bazy haseł i nie zmieniać jej struktury bez potrzeby.

Oczekiwany format pojedynczej karty:

```json
{
  "haslo": "SAMOCHÓD",
  "zakazane": [
    "AUTO",
    "POJAZD",
    "KOŁA",
    "SILNIK",
    "DROGA"
  ],
  "kategoria": "Transport"
}
```

Plik powinien znajdować się w:

`app/src/main/assets/`

Użyć istniejącego WordRepository, jeżeli jest już zaimplementowany.

W przeciwnym wypadku utworzyć repozytorium odpowiedzialne za:
- Odczyt JSON z assets.
- Deserializację do List<TabooCard>.
- Obsługę błędów odczytu i deserializacji.

Ważne:
- Zachować polskie znaki.
- Używać UTF-8.
- Nie wymagać dostępu do internetu.
- Nie pobierać haseł z zewnętrznych źródeł.

---

## 8. Wygląd aplikacji

Preferowany styl:

- Nowoczesny.
- Minimalistyczny.
- Ciemny motyw.
- Fioletowy kolor akcentujący.
- Duże, czytelne hasła.
- Duże przyciski.
- Zaokrąglone karty.
- Prosta nawigacja.

Kolory bazowe:

```kotlin
private val Bg = Color(0xFF151522)
private val Panel = Color(0xFF252438)
private val Purple = Color(0xFF9B7BFF)
private val TextWhite = Color(0xFFF7F5FF)
private val Muted = Color(0xFFAAA8BD)
```

Ekran rozgrywki powinien być maksymalnie czytelny, ponieważ użytkownicy będą korzystać z niego podczas spotkań towarzyskich.

Nie stosować nadmiernych animacji ani dekoracji.

---

## 9. Architektura plików

Preferowana struktura:

```text
com.example.taboo
│
├── data
│   ├── WordCard.kt
│   └── WordRepository.kt
│
├── model
│   ├── Player.kt
│   ├── TabooCard.kt
│   └── GameState.kt
│
├── ui
│   ├── HomeScreen.kt
│   ├── SetupScreen.kt
│   ├── GameScreen.kt
│   ├── ResultScreen.kt
│   └── TabooApp.kt
│
├── viewmodel
│   ├── GameViewModel.kt
│   └── GameViewModelFactory.kt
│
└── MainActivity.kt
```

Można dostosować strukturę do istniejącego projektu.

Nie tworzyć duplikatów klas.

---

## 10. Obsługa błędów i przypadków brzegowych

Zaimplementować obsługę następujących sytuacji:

- Brak haseł w JSON.
- Niepoprawny JSON.
- Mniej niż 2 graczy.
- Próba rozpoczęcia rundy bez karty.
- Wielokrotne kliknięcie START RUNDY.
- Kliknięcie ZAKOŃCZ RUNDĘ tuż przed końcem timera.
- Szybkie kliknięcie ZGADNIĘTE.
- Zakończenie gry po ostatnim graczu.
- Remis w rankingu.
- Powrót do menu podczas rundy.
- Zmiana konfiguracji przed rozpoczęciem gry.

Nie dopuszczać do ujemnego czasu.
Nie przyznawać punktów po zakończeniu rundy.
Nie uruchamiać kilku timerów równolegle.

---

## 11. Testy

Przetestować:

1. Dodawanie i usuwanie graczy.
2. Wybór czasu rundy.
3. Odczyt haseł z JSON.
4. Losowanie kart.
5. Poprawną odpowiedź i naliczanie punktów.
6. Pomijanie karty bez naliczania punktów.
7. Automatyczne zakończenie rundy.
8. Przejście do następnego gracza.
9. Zakończenie gry po ostatnim graczu.
10. Poprawne sortowanie rankingu.
11. Ponowną grę z wyzerowanymi punktami.
12. Powrót do menu.

---

## 12. Kryteria ukończenia

Projekt można uznać za gotowy, gdy:

- Aplikacja kompiluje się bez błędów.
- Wszystkie cztery ekrany działają.
- JSON jest poprawnie odczytywany.
- Gra działa offline.
- Timer działa poprawnie.
- Punktacja przypisuje punkty właściwej osobie.
- Gracze rozgrywają swoje rundy po kolei.
- Po ostatnim graczu pojawia się ranking.
- Można rozpocząć ponowną grę.
- Aplikacja nie crashuje przy typowych interakcjach.

Na końcu:
1. Uruchom testy.
2. Skompiluj aplikację.
3. Usuń błędy kompilacji.
4. Sprawdź najważniejsze scenariusze na emulatorze lub urządzeniu.
5. Przygotuj podsumowanie wykonanych zmian.

---

## 13. Sposób pracy agenta

Przed implementacją:

1. Przeanalizuj cały istniejący projekt.
2. Sprawdź aktualne modele, ViewModel, repozytorium i konfigurację Gradle.
3. Zidentyfikuj, które elementy już istnieją.
4. Nie duplikuj istniejącego kodu.

Podczas implementacji:

1. Zachowuj istniejącą logikę, jeśli działa poprawnie.
2. Wprowadzaj zmiany stopniowo.
3. Utrzymuj oddzielenie UI od logiki.
4. Nie dodawaj niepotrzebnych funkcjonalności.
5. Dbaj o czytelność i stabilność kodu.

Po implementacji:

1. Zweryfikuj kompilację.
2. Napraw błędy.
3. Opisz zmienione pliki.
4. Wskaż ewentualne ograniczenia lub rzeczy wymagające dalszych testów.

**Priorytet: kompletna, prosta i stabilna gra Taboo na Androida, a nie rozbudowana platforma do gier.**