### Wyświetlanie listy wydarzeń
#### default
00: Użytkownik **`wybiera`** w menu <<`przycisk`>> wydarzenia <br>
01:  System **<<`pobiera`>>** <<`listę bieżących wydarzeń`>> <br>
02: System **<<`wyświetla`>>** <<`ekran`>> listy wydarzeń <br>
03: Użytkownik **`wybiera`** <<`przycisk`>> wróć <br>
04: System **<<`cofa się`>>** do poprzedniego <<`ekranu`>> <br>
-> [koniec] <br>
 <br>
#### alt 1
00-02: -"- <br>
A1: Użytkownik **<<`naciska`>>** <<`przycisk`>> filtrowania <br>
A2: System **<<`pobiera`>>** <<`listę przefiltrowanych wydarzeń`>> <br>
A3: System **<<`wyświetla`>>** <<`listę przefiltrowanych wydarzeń`>> <br>
->[wróć do 03] <br>
 <br>
#### alt 2
00-02: -"- <br>
A1: Użytkownik **<<`zmienia`>>** zakres dat <br>
A2: System **<<`pobiera`>>** <<`listę wydarzeń`>> z ustawionego zakresu <br>
A3: System **<<`wyświetla`>>** <<`listę przefiltrowanych wydarzeń`>> <br>
->[wróć do 03] <br>
 <br>
#### alt 3
00-02: -"- <br>
A1: Użytkownik **<<`wywołuje`>>** <<`przypadek użycia`>> Wyświetlenie opisu wydarzenia  <br>
<<`sukces`>> <br>
->[wróć do 03] <br>
 <br>
#### alt 4
00-02: -"- <br>
A1: Użytkownik **<<`wywołuje`>>** <<`przypadek użycia`>> Zapisanie się na wydarzenie <br>
<<`sukces`>> <br>
->[wróć do 03] <br>
 <br>
#### alt 5
00-02: -"- <br>
A1: Użytkownik **<<`wywołuje`>>** <<`przypadek użycia`>> Wypisanie się z wydarzenia <br>
<<`sukces`>> <br>
->[wróć do 03] <br>
 <br>
### Zapis na wydarzenie
#### default
{użytkownik jest zalogowany} <br>
00: Użytkownik **`klika`** <<`przycisk`>> zapisz się na wydarzenie <br>
01: System **`sprawdza`** dostępność miejsc na <<`wydarzenie`>> <br>
[istnieją wolne miejsca] <br>
02: System **<<`wywołuje`>>** <<`przypadek użycia`>> dokonanie płatności <br>
[płatność się powiodła] <br>
03: System **`zapisuje`** użytkownika na <<`wydarzenie`>> <br>
04: System **<<`pokazuje`>>** <<`komunikat`>> o pomyślnym zapisaniu na wydarzenie <br>
05: Użytkownik **`wybiera`** <<`przycisk`>> ok <br>
06: System **<<`zamyka`>>** <<`komunikat`>> o pomyślnym zapisaniu na wydarzenie <br>
-> [koniec] <br>
 <br>
#### alt 1
02-06: -- <br>
[brak wolnych miejsc] <br>
A1: System **<<`pokazuje`>>** <<`komunikat`>> o braku miejsc na wydarzenie <br>
A2: Użytkownik **`wybiera`** <<`przycisk`>> ok <br>
A3: System **<<`zamyka`>>** <<`komunikat`>> o braku miejsc na wydarzenie <br>
-> [wróć do 00] <br>
 <br>
#### alt 2
{użytkownik jest niezalogowany} <br>
00-06: -- <br>
B1: System **<<`pokazuje`>>** <<`komunikat`>> o konieczności zalogowania lub zarejestrowania się <br>
B2: Użytkownik **`wybiera`** <<`przycisk`>> ok <br>
B3: System **<<`zamyka`>>** <<`komunikat`>> o konieczności zalogowania lub zarejestrowania się <br>
-> [wróć do "Przypadek użycia: Zalogowanie się" lub "Przypadek użycia: Zarejestrowanie się"] <br>
 <br>
#### alt 3
03-06: -||- <br>
[płatność się nie powiodła] <br>
C1: System **<<`pokazuje`>>** <<`komunikat`>> o nieudanej płatności <br>
C2: Użytkownik **`wybiera`** <<`przycisk`>> ok <br>
C3: System **<<`zamyka`>>** <<`komunikat`>> o nieudanej płatności <br>
-> [wróć do 01] <br>
 <br>
### Dokonanie płatności
#### default
00: Użytkownik **`naciska`** <<`przycisk`>> "Zapłać" <br>
01: System **`pobiera`** <<`informację`>> o płatności <br>
02: System **<<`wyświetla`>>** <<`ekran`>> podsumowania opłaty <br>
03: Użytkownik **`wybiera`** metodę płatności <br>
04: Użytkownik **`naciska`** <<`przycisk`>> "Płatność" <br>
05: System **`wysyła`** <<`informację`>> o transakcji do Systemu płatności <br>
06: System **`odbiera`** <<`informację`>> o rezultacie transakcji <br>
[płatność zakończona sukcesem] <br>
07: System **`wysyła`** <<`informację`>> o dokonaniu płatności do Systemu finansowo-księgowy <br>
08: System **`zapisuje`** <<`informację`>> o dokonaniu płatności  <br>
09: System **<<`wyświetla`>>** <<`komunikat`>> o pomyślnym zakończeniu płatności <br>
-> [sukces] <br>
 <br>
#### alt 1
06: -"- <br>
[płatność zakończona niepowodzeniem] <br>
B1: System **<<`wyświetla`>>** <<`komunikat`>> o niepowodzeniu płatności <br>
-> wróć do 02 <br>
 <br>
### Dołączenie do rozgrywki
#### default
00: Gracz **`klika`** przycisk dołączenia do wydarzenia **<<`trigger`>>** <br>
01: System **<<`wyświetla`>>** ekran panelu gracza **<<`screen`>>** <br>