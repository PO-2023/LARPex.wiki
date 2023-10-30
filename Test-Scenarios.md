## Pozytywne scenariusze testowe
### Wyświetlanie listy wydarzeń
#### 1. Warunek: Istnieją wydarzenia dostępne dla użytkownika
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń

#### 2. Warunek: Brak wydarzeń dostępnych dla użytkownika
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla komunikat z informacją o braku dostępnych wydarzeń

#### 3. Warunek: Istnieją dostępne wydarzenia dla użytkownika pasujące do filtrów; Wyświetlona lista wydarzeń
1. Użytkownik naciska przycisk filtrowania i wprowadza kryteria wyszukiwania
2. System wyświetla listę wydarzeń spełniających kryteria filtrowania

#### 4. Warunek: Istnieją dostępne wydarzenia dla użytkownika ale nie pasujące do filtrów; Wyświetlona lista wydarzeń
1. Użytkownik naciska przycisk filtrowania i wprowadza kryteria wyszukiwania
2. System wyświetla komunikat o braku wydarzeń spełniających kryteria wyszukiwania

#### 5. Warunek: Istnieją dostępne wydarzenia dla użytkownika nie pasujące do obecnych kryteriów wyszukiwania; Wyświetlona lista wydarzeń
1. Użytkownik zmienia kryteria filtrowania
2. System wyświetla wydarzenia spełniające nowe kryteria

### Zapis na wydarzenie
#### 1. Warunek: Użytkownik niezalogowany
1. Użytkownik klika przycisk zapisz się na wydarzenie
2. System pokazuje komunikat o konieczności zalogowania
3. Użytkownik klika przycisk ok i wraca do listy wydarzeń

#### 2. Warunek: Użytkownik zalogowany; Brak wolnych miejsc na wydarzenie
1. Użytkownik klika przycisk zapisz na wydarzenie
2. System wyświetla komunikat o braku miejsc na wydarzenie
3. Użytkownik wybiera przycisk ok
4. System zamyka komunikat i powraca do ekranu listy wydarzeń

#### 3. Warunek: Użytkownik zalogowany; Dostępne miejsca na wydarzenia; Niepowodzenie płatności (należy zmockować aby nie testować jednocześnie przypadku płatności)
1. Użytkownik klika przycisk zapisz na wydarzenie, następnie zapłać
2. System wyświetla ekran z podsumowaniem opłaty
3. Użytkownik naciska przycisk płatność
4. System wyświetla komunikat o niepowodzeniu płatności
5. System wyświetla ekran z podsumowaniem płatności

#### 4. Warunek: Użytkownik zalogowany; Dostępne miejsca na wydarzenie; Powodzenie płatności
1. Użytkownik klika przycisk zapisz na wydarzenie, następnie zapłać
2. System wyświetla ekran z podsumowaniem opłaty
3. Użytkownik naciska przycisk płatność
4. System wyświetla komunikat o pomyślnym zakończeniu płatności
5. Użytkownik wybiera przycisk ok
6. System wyświetla komunikat o pomyślnym zapisaniu na wydarzenie
7. Użytkownik wybiera przycisk ok
8. System wraca do ekranu listy wydarzeń

### Dokonanie płatności
#### 1. Warunek: Niepowodzenie płatności
1. Użytkownik naciska przycisk zapłać
2. System wyświetla ekran podsumowania opłaty
3. Użytkownik wybiera metodę płatności i dane płatności
4. Użytkownik naciska przycisk płatność
5. System wyświetla komunikat o niepowodzeniu płatności, środku użytkownika nie są ściągane z jego konta, użytkownik nie zostaje zapisany na wydarzenie
6. System wyświetla ekran podsumowania płatności

#### 2. Warunek: Powodzenie płatności
1. Użytkownik naciska przycisk zapłać
2. System wyświetla ekran podsumowania opłaty
3. Użytkownik wybiera metodę płatności i dane płatności
4. Użytkownik naciska przycisk płatność
5. System wyświetla komunikat o pomyślnym zakończeniu płatności, środki zostają pobrane z konta użytkownika, użytkownik zostaje pomyślnie zapisany na wydarzenie
6. System wyświetla listę wydarzeń

### Dołączenie do rozgrywki
#### 1. Warunek: Gracz zapisany na wydarzenie; Wydarzenie się zaczyna/trwa
1. Gracz klika przycisk dołączenia do wydarzenia
2. System wyświetla ekran panelu gracza