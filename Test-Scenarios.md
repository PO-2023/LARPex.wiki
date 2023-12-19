## Przykładowe dane:
#### Item<br>

id	name	[type]	description	picture_url	weight
1	Dzida laserowa	Spear	Pyk pyk z dzidy laserowej	https://img1.cgtrader.com/items/105961/8feeac6974/large/laser-lance-dzida-laserowa-3d-model-stl-sldprt-sldasm-slddrw.jpg	10.0<br>
2	Lion Shield	Shield	Pretty strong	https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSjIoNaHMtDZvYQurIRIaf0OhG7ZXeIGpBdbQ&usqp=CAU	20.0<br>
3	Powerful stick of darkness	Sword	Really powerful stick	https://openseauserdata.com/files/4ca73a620612849a89b5794ad40ca8b0.png	5.0<br>
4	Helmet of justice	Helmet	It's better than hat	https://dinopixel.com/preload/0622/diamond-helmet.png	7.0<br>
5	Ducat	Money	Money	https://www.google.com/search?q=coin&tbm=isch&hl=pl&tbs=ic:trans&sa=X&ved=0CAMQpwVqFwoTCPCA8oi0m4MDFQAAAAAdAAAAABAC&biw=1903&bih=933#imgrc=NzgA9-Ysy3QblM	0.01<br>

#### Event<br>

id	[size]<br>
1	140<br>
2	200<br>
3	110<br>
4	320<br>

#### Door<br>

id	status<br>
1	closed<br>
2	closed<br>
3	open<br>
4	closed<br>


#### Equipment_item<br>
id	equipment_id	quantity	item_id<br>
1	1	1	1<br>
3	2	1	1<br>
5	1	4	1<br>
6	1	3	1<br>
7	2	2	1<br>
8	2	2	1<br>
9	3	3	1<br>
11	3	2	1<br>
21	1	2	1<br>
24	4	1	1<br>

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
### Wyświetlanie panelu rozgrywki
1. Użytkownik wybiera w menu przycisk dołącz do gry
2. System wyświetla panel gracza zawierający opcje: Scan, Wyświetl ekwipunek, Wyświetl mapę lokacji, Sprawdź aktualny stan gry

### Wyświetl ekwipunek
#### 1. Warunek: użytkownik znajduje się w panelu rozgrywki
1. Użytkownik wybiera przycisk "Wyświetl ekwipunek"
2. System wyświetla ekwipunek gracza
"
Powerful stick of darkness | 1
Lion Shield | 1
"

### Skanuj kod QR
#### 1. Warunek: użytkownik znajduje się w panelu rozgrywki
#### 1. Przypadek: kod QR otwierający drzwi
1. Baza danych w tabeli door drzwi z id 1 mają status "closed"
2. Użytkownik wybiera przycisk "Scan"
3. Użytkownik skanuje kod QR qr_1
4. System wyświetla komunikat o otwarciu drzwi, w tabeli door drzwi z id 1 mają status open

### Skanuj kod QR
#### 1. Warunek: użytkownik znajduje się w panelu rozgrywki
#### 1. Przypadek: kod QR dodający pojedyńczy egzemplarz przedmiotu
1. Użytkownik wybiera przycisk "Wyświetl ekwipunek"
2. System wyświetla ekwipunek gracza
"
Powerful stick of darkness | 1
Lion Shield | 1
"
3. Użytkownik cofa się do panelu rozgrywki
2. Użytkownik wybiera przycisk "Scan"
3. Użytkownik skanuje kod QR qr_2
4. System wyświetla komunikat o dodaniu przedmiotu "Dzida laserowa"
5. Użytkownik wybiera przycisk "Wyświetl ekwipunek"
6. System wyświetla ekwipunek gracza w który widoczny jest nowo dodany przedmiot w ilości 1

### Skanuj kod QR
#### 1. Warunek: użytkownik znajduje się w panelu rozgrywki
#### 1. Przypadek: kod QR dodający wiele egzemplarzy przedmiotu
1. Użytkownik wybiera przycisk "Wyświetl ekwipunek"
2. System wyświetla ekwipunek gracza
"
Powerful stick of darkness | 1
Lion Shield | 1
Dzida laserowa | 1
"
3. Użytkownik cofa się do panelu rozgrywki
2. Użytkownik wybiera przycisk "Scan"
3. Użytkownik skanuje kod QR qr_3
4. System wyświetla komunikat o dodaniu przedmiotu "Ducat"
5. Użytkownik wybiera przycisk "Wyświetl ekwipunek"
6. System wyświetla ekwipunek gracza w który widoczny jest nowo dodany przedmiot w ilości 20