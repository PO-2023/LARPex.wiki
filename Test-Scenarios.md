## Przykładowe dane:
#### Wydarzenia

Nazwa wydarzenia: Wydarzenie 1<br>
Nazwa gry: Gra<br>
Data: (data uruchomienia frontendu)<br>
Godzina: (czas uruchomienia frontendu)<br>
Liczba uczestników: 12/33<br>
Cena: 13 zł<br>

Nazwa wydarzenia: Wydarzenie 2<br>
Nazwa gry: Gra 2<br>
Data: (data uruchomienia frontendu)<br>
Godzina: (czas uruchomienia frontendu)<br>
Liczba uczestników: 12/88<br>
Cena: 55 zł<br>

Nazwa wydarzenia: Wydarzenie 3<br>
Nazwa gry: Gra 2<br>
Data: (data uruchomienia frontendu)<br>
Godzina: (czas uruchomienia frontendu)<br>
Liczba uczestników: 33/88<br>
Cena: 101 zł<br>

Nazwa wydarzenia: Wydarzenie 4<br>
Nazwa gry: Gra 2<br>
Data: (data uruchomienia frontendu)<br>
Godzina: (czas uruchomienia frontendu)<br>
Liczba uczestników: 33/88<br>
Cena: 101 zł<br>

Nazwa wydarzenia: Wydarzenie 5<br>
Nazwa gry: Gra 2<br>
Data: (data uruchomienia frontendu)<br>
Godzina: (czas uruchomienia frontendu)<br>
Liczba uczestników: 88/88<br>
Cena: 101 zł<br>

#### Gracz

Nazwa gracza: Jan Kowalski<br>
Ranga: 5<br>
Klasa: Rycerz<br>

## Scenariusze testów
### Wyświetlanie listy wydarzeń
#### 1. Przypadek: Istnieją wydarzenia dostępne dla użytkownika
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń: od 1 do 5

#### 2. Przypadek: Brak wydarzeń dostępnych dla użytkownika
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla komunikat z informacją o braku dostępnych wydarzeń

#### 3. Przypadek: Istnieją dostępne wydarzenia dla użytkownika pasujące do filtrów
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik naciska przycisk filtrowania i wyszukuje wydarzenia które kosztują mniej niż 100 zł
4. System wyświetla listę wydarzeń spełniających kryteria filtrowania: wydarzenie 1 i 2

#### 4. Przypadek: Istnieją dostępne wydarzenia dla użytkownika ale nie pasujące do filtrów
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik naciska przycisk filtrowania i wyszukuje wydarzenia które kosztują mniej niż 10 zł
4. System wyświetla komunikat o braku wydarzeń spełniających kryteria wyszukiwania

#### 5. Przypadek: Istnieją dostępne wydarzenia dla użytkownika nie pasujące do obecnych kryteriów wyszukiwania, użytkownik wprowadza nowe kryteria
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik naciska przycisk filtrowania i wyszukuje wydarzenia które kosztują mniej niż 10 zł
4. System wyświetla komunikat o braku wydarzeń spełniających kryteria wyszukiwania
5. Użytkownik naciska przycisk filtrowania i wyszukuje wydarzenia które kosztują mniej niż 100 zł
6. System wyświetla listę wydarzeń spełniających kryteria filtrowania: wydarzenie 1 i 2

### Zapis na wydarzenie
#### 1. Przypadek: Użytkownik niezalogowany
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz się na wydarzenie
5. System pokazuje komunikat o konieczności zalogowania
6. Użytkownik klika przycisk ok i wraca do listy wydarzeń

#### 2. Przypadek: Użytkownik zalogowany; Brak wolnych miejsc na wydarzenie
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 5
4. Użytkownik klika przycisk zapisz na wydarzenie
5. System wyświetla komunikat o braku miejsc na wydarzenie
6. Użytkownik wybiera przycisk ok
7. System zamyka komunikat i powraca do ekranu listy wydarzeń

#### 3. Przypadek: Użytkownik zalogowany; Dostępne miejsca na wydarzenia; Niepowodzenie płatności (należy zmockować odpowiedź systemu płatności)
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz na wydarzenie, wybiera metodę płatności
5. Użytkownik klika przycisk zapłać
6. System wyświetla ekran z podsumowaniem opłaty
7. Użytkownik naciska przycisk zapłać
8. System wyświetla komunikat o niepowodzeniu płatności
9. System wyświetla ekran z podsumowaniem płatności

#### 4. Przypadek: Użytkownik zalogowany; Dostępne miejsca na wydarzenie; Powodzenie płatności
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz na wydarzenie, wybiera metodę płatności
5. Użytkownik klika przycisk zapłać
6. System wyświetla ekran z podsumowaniem opłaty
7. Użytkownik naciska przycisk zapłać
8. System wyświetla komunikat o pomyślnym zakończeniu płatności
9. Użytkownik wybiera przycisk ok
10. System wyświetla komunikat o pomyślnym zapisaniu na wydarzenie
11. Użytkownik wybiera przycisk ok
12. System wraca do ekranu listy wydarzeń

### Dokonanie płatności
#### 1. Przypadek: Niepowodzenie płatności
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz na wydarzenie, wybiera metodę płatności
5. Użytkownik klika przycisk zapłać
6. System wyświetla ekran podsumowania opłaty
7. Użytkownik wprowadza dane płatności
8. Użytkownik naciska przycisk zapłać
9. System wyświetla komunikat o niepowodzeniu płatności, użytkownik nie pojawia się na liście uczestników
10. System wyświetla ekran podsumowania płatności

#### 2. Przypadek: Powodzenie płatności
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz na wydarzenie, wybiera metodę płatności
5. Użytkownik klika przycisk zapłać
6. System wyświetla ekran podsumowania opłaty
7. Użytkownik wprowadza dane płatności
8. Użytkownik naciska przycisk zapłać
9. System wyświetla komunikat o pomyślnym zakończeniu płatności, użytkownik pojawia się na liście uczestników
10. System wyświetla listę wydarzeń

### Dołączenie do rozgrywki
#### 1. Przypadek: Gracz zapisany na wydarzenie; Wydarzenie się zaczyna/trwa
1. Gracz klika przycisk dołączenia do wydarzenia
2. System wyświetla ekran panelu gracza z danymi odpowiadającymi przykładowym danym