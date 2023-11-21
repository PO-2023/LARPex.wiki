## Przykładowe dane:
####Game<br>

id	description	author	max_players	estimated_time	difficulty<br>
1	Board Game 1	Author A	4	1 hour	Medium<br>
2	Card Game 2	Author B	10	30 minutes	Easy<br>
3	Strategy Game 3	Author C	3	2 hours	Hard<br>
4	Role-playing Game 4	Author D	8	3 hours	Medium<br>
5	Party Game 5	Author E	10	45 minutes	Easy<br>

#### Event<br>

name price start_time end_time status game_id<br>
Game Night 1	10.99	2023-11-12 18:00:00.000	2023-11-25 22:00:00.000	Active	1<br>
Tournament 2	25.5	2023-11-15 14:00:00.000	2023-11-15 18:00:00.000	Inactive	3<br>
Meetup 3	5.0	2023-11-20 19:30:00.000	2023-11-20 21:30:00.000	Active	2<br>
Convention 4	15.99	2023-11-25 10:00:00.000	2023-11-25 18:00:00.000	Active	4<br>
Party 5	8.5	2023-12-01 20:00:00.000	2023-12-01 23:00:00.000	Inactive	5<br>

####Play<br>

id	event_id	number_of_players<br>
1	1	4<br>
2	2	6<br>
3	3	3<br>
4	4	8<br>
5	5	10<br>
#### Character<br>

id	name	description	game_id<br>
1	Warrior	A strong and skilled fighter	1<br>
2	Wizard	A master of magic and spells	4<br>
3	Thief	Stealthy and cunning	3<br>
4	Knight	Loyal and heavily armored	2<br>
5	Sorcerer	Harnesses the power of the elements	5<br>

#### Enroll<br>

id user_id event_id payment_id payment_status<br>
1	1	1	101	Paid<br>
2	2	3	102	Pending<br>
3	3	2	103	Paid<br>
4	4	4	104	Pending<br>
5	5	5	105	Paid<br>

#### User<br>
id	name	surname	nickname	password	email<br>
1	John	Doe	johnny	password123	john.doe@example.com<br>
2	Jane	Smith	janesmith	pass456	jane.smith@example.com<br>
3	Alice	Johnson	alicej	qwerty789	alice.j@example.com<br>
4	Bob	Williams	bobby	secret321	bob.w@example.com<br>
5	Charlie	Brown	charlieb	p@ssword	charlie.b@example.com<br>

#### Player<br>

id	user_id	character_id	play_id	[rank]<br>
1	1	1	2<br>
2	2	2	3<br>
3	3	1	1<br>
4	4	3	4<br>
5	5	2	5<br>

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
#### 1. Przypadek: Brak wolnych miejsc na wydarzenie
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 5
4. Użytkownik klika przycisk zapisz na wydarzenie
5. System wyświetla komunikat o braku miejsc na wydarzenie
6. Użytkownik wybiera przycisk ok
7. System zamyka komunikat i powraca do ekranu listy wydarzeń

#### 2. Przypadek: Dostępne miejsca na wydarzenia; Niepowodzenie płatności (BLIK jest zmockowany aby nie działał na tę chwilę)
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz na wydarzenie, wybiera metodę płatności BLIK
5. Użytkownik klika przycisk zapłać
6. System wyświetla ekran z podsumowaniem opłaty
7. Użytkownik naciska przycisk zapłać
8. System wyświetla komunikat o niepowodzeniu płatności
9. System wyświetla ekran z podsumowaniem płatności

#### 3. Przypadek: Dostępne miejsca na wydarzenie; Powodzenie płatności
1. Użytkownik wybiera w menu przycisk wydarzenia
2. System wyświetla na ekranie listę dostępnych wydarzeń
3. Użytkownik wybiera wydarzenie 1
4. Użytkownik klika przycisk zapisz na wydarzenie, wybiera metodę płatności (inną niż BLIK)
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