### Przykładowe dane:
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
Liczba uczestników: 33/88<br>
Cena: 101 zł<br>

#### Gracz

Nazwa gracza: Jan Kowalski
Ranga: 5
Klasa: Rycerz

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
1. Użytkownik klika przycisk zapisz się na wydarzenie
2. System pokazuje komunikat o konieczności zalogowania
3. Użytkownik klika przycisk ok i wraca do listy wydarzeń

#### 2. Przypadek: Użytkownik zalogowany; Brak wolnych miejsc na wydarzenie
1. Użytkownik klika przycisk zapisz na wydarzenie
2. System wyświetla komunikat o braku miejsc na wydarzenie
3. Użytkownik wybiera przycisk ok
4. System zamyka komunikat i powraca do ekranu listy wydarzeń

#### 3. Przypadek: Użytkownik zalogowany; Dostępne miejsca na wydarzenia; Niepowodzenie płatności (należy zmockować aby nie testować jednocześnie przypadku płatności)
1. Użytkownik klika przycisk zapisz na wydarzenie, następnie zapłać
2. System wyświetla ekran z podsumowaniem opłaty
3. Użytkownik naciska przycisk płatność
4. System wyświetla komunikat o niepowodzeniu płatności
5. System wyświetla ekran z podsumowaniem płatności

#### 4. Przypadek: Użytkownik zalogowany; Dostępne miejsca na wydarzenie; Powodzenie płatności
1. Użytkownik klika przycisk zapisz na wydarzenie, następnie zapłać
2. System wyświetla ekran z podsumowaniem opłaty
3. Użytkownik naciska przycisk płatność
4. System wyświetla komunikat o pomyślnym zakończeniu płatności
5. Użytkownik wybiera przycisk ok
6. System wyświetla komunikat o pomyślnym zapisaniu na wydarzenie
7. Użytkownik wybiera przycisk ok
8. System wraca do ekranu listy wydarzeń

### Dokonanie płatności
#### 1. Przypadek: Niepowodzenie płatności
1. Użytkownik naciska przycisk zapłać
2. System wyświetla ekran podsumowania opłaty
3. Użytkownik wybiera metodę płatności i dane płatności
4. Użytkownik naciska przycisk płatność
5. System wyświetla komunikat o niepowodzeniu płatności, użytkownik nie pojawia się na liście uczestników
6. System wyświetla ekran podsumowania płatności

#### 2. Przypadek: Powodzenie płatności
1. Użytkownik naciska przycisk zapłać
2. System wyświetla ekran podsumowania opłaty
3. Użytkownik wybiera metodę płatności i dane płatności
4. Użytkownik naciska przycisk płatność
5. System wyświetla komunikat o pomyślnym zakończeniu płatności, użytkownik pojawia się na liście uczestników
6. System wyświetla listę wydarzeń

### Dołączenie do rozgrywki
#### 1. Przypadek: Gracz zapisany na wydarzenie; Wydarzenie się zaczyna/trwa
1. Gracz klika przycisk dołączenia do wydarzenia
2. System wyświetla ekran panelu gracza z danymi odpowiadającymi przykładowym danym