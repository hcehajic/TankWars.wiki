# Tank Wars # 
<br>
Projekat iz predmeta Ugradbeni sistemi na Eleketrotehničkom fakultetu u Sarajevu u akademskoj 2021/2022 godini.
<br>
<br>

![US - Projekat - Screenshot](https://user-images.githubusercontent.com/91013938/177192642-a7609db1-786f-4148-92d2-e5bbff1882d2.png)<br>

## Dokumentacija implementacije projekta ## 
Osnovna ideja revolucionarne igre Tank Wars je okršaj između tenka 1(Igrač 1) i tenka 2(Igrač 2). Igrači upravljaju tenkovima koristeči MQTT protokol. Prvi igrač koji uspije da pogodi
drugog projektilom ispaljenim iz tenka je pobjednik. Kako bi što bolje objasnili implementaciju
našeg programa podvuči ćemo osnovne funkcionalnosti i probleme koje smo iskusili:<br>
• UI<br>
• Modeliranje tenkova i projektila<br>
• Dobijanje podataka korištenjem MQTT protokola<br>
• Detekcija kolizije između objekata<br>
• Kašnjenje između ekranskog prikaza i stanja engin-a<br> <br>
Problem modeliranja tenkova i projektila smo realizovali putem klasa Tank i Missile
respektivno. Klasa Tank kao atribute sadrži:<br>
• Širinu (width)<br>
• Visinu (height)<br>
• Real-time pomaknuće tenka po x i y osi (speedX, speedY)<br>
• x i y koordinate na osnovu kojih se vrši iscrtavanje (x,y)<br>
• smijer prema kojem je okrenut tenk, koji predstavlja instancu Direction klase (direction)<br>
• boja tenka (color)<br>
• vektor ispaljenih projektila (missiles)<br><br>
Interfejs ove klase izgleda ovako:<br>
-Tank(int width, int height, Direction dir, int x = 0, int y = 0) – ovo predstavlja <br>
konstruktor klase<br>
-void setColor(int color) – metoda za postavljanje boje tenka<br>
-void draw() – metoda za iscrtavanje tenka na display<br>
-void provjeraKolizije() – metoda za provjeru kolizije sa drugim objektima i zidovima. <br> <br>
Provjera se izvršava vršeći test da li se pozicija tenka nalazi na kordinatama prepreka, 
koje su predefinisane. U prevodu, dosta ifologije.<br>
-void updatePos() – metoda za obnavljanje koordinata tenka na osnovu brzine kretanja po <br>
osama. <br>
-void updateScreen() – metoda koja vrši osvježavanje displaya, te poziv svih drugih 
funkcija koje su važne za updejt stanja igre. Jedna važna funkcionalnost ove funkcije je 
upravljanje ispaljenim projektilom, te testiranje da li je taj projektil doživio koliziju sa 
drugim tenkom ili sa preprekom. U oba slučaja će biti urađene odgovarajuće akcije.<br>
-void moveUp() – metoda za kretanje prema gore<br>
-void moveDown() – metoda za kretanje prema dolje<br>
-void moveLeft() – metoda za kretanje u lijevo<br>
-void moveRight() – metoda za kretanje u desno<br>
-void shoot() – metoda za ispaljivanje projektila<br><br>
Klasa Missile od atributa posjeduje:<br>
• koordinate (x, y)<br>
• brzinu kretanja po osama (speedX, speedY)<br>
• smijer u kojem leti, koji je instanca klase Direction (direction)<br><br>
Njen interfejs izgleda ovako:<br>
-Missile(Direction dir, int x, int y) – ovo predstavlja konstruktor klase<br>
-void draw() – metoda za iscrtavanje projektila na display<br>
-void updatePos() – metoda za obnavljanje koordinata projektila na osnovu brzine 
kretanja po osama<br>
-void moveUp() – metoda za kretanje prema gore<br>
-void moveDown() – metoda za kretanje prema dolje<br>
-void moveLeft() – metoda za kretanje u lijevo<br>
-void moveRight() – metoda za kretanje u desno<br><br>
Razni problemi koji su iskoćili prilikom implementacije su rješeni koristeći navedene funkcije. 
Prvi od problema koji čemo razješiti je problem kašnjenje ekranskog prikaza u odnostu na stanje 
engin-a. Ovaj problem je riješen koristeči atribute x, y, speedY, speedX, i funkcije updatePos() i 
funckije za kretanje. Ideja rješenja problema je sljedeća:<br>
Kako bi se ekran mogao updejtati između dva frame-a potrebno je sve promjene koje su se desile 
između frameova updaejtovati. To je urađeno na način da se u atributima speedX i speedY, 
pamti kretanje koje se desilo „između“ framova, dok atributi x i y, pamte stanje prethodnog 
frame-a. Kada dođe vrijeme za ponovo iscrtavanje poziva se funkcija „updatePos“. Zadatak ove 
funkcije je da izvrši updejt kordinata koji se desio „behind the scenes“, te ga prosljedi dijelu 
klase koji je odgovoran za iscrtavanje na ekran.<br>
Sljedeći problem na koji čemo se osvrnuti je problem detekcija kolizije između objekata. Ovaj 
problem ima veoma jednostavno rješenje, ali koje zahtjeva veliku količinu raznih provjera. 
Naime osnovno rješenje je sljedeće: Ako se dva modela pronađu na istom mjestu na ekranu, 
mora se desiti neki događaj. Zbog ovoga, potrebna je velika količina testiranja da li se to upravo 
desilo u bilo kojem trenutku aplikacije. Ovaj problem je riješen kroz funkcije „provjeraKolizije“ 
koja testira pozicije svakog tenka, te funkcije „updateScreen“ koja vrši testiranje pozicije 
projektila.<br><br>
Što se tiče povezivanja sa MQTT Dashom i problemom dobijanja podataka korištenjem MQTT 
protokola, u tu svhru su napisane sljedeće funckije koje su odgovorne za procesiranje primljenih 
signala sa MQTT Dasha:<br>
-messageArrived_up_player1(MQTT::MessageData& md)<br>
-messageArrived_down_player1(MQTT::MessageData& md)<br>
-void messageArrived_left_player1(MQTT::MessageData& md)<br>
-void messageArrived_right_player1(MQTT::MessageData& md)<br>
-void messageArrived_shoot_player1(MQTT::MessageData& md)<br>
-messageArrived_up_player2(MQTT::MessageData& md)<br>
-messageArrived_down_player2(MQTT::MessageData& md)<br>
-void messageArrived_left_player2(MQTT::MessageData& md)<br>
-void messageArrived_right_player2(MQTT::MessageData& md)<br>
-void messageArrived_shoot_player2(MQTT::MessageData& md)<br>
-void messageArrived_pause(MQTT::MessageData& md)<br><br>
Prilikom početka svog rada uspostavlja se konekcija sa MQTT brokerom, te se nakon toga rad 
prepušta već navedenim funkcijama. Sve ove funkcije obrađuju signale koje prime korištenjem 
MQTT protokola. Simpatičan problem na koji smo naišli prilikom impementacije je probem 
održanja signala, tj, kada funkcija primi signal 1, funkcija Tank klase koja odgovara tom signalu
se treba ponavljati sve dok ne bude primljen signal 0. Problem je riješen na sljedeći naćin. Nakon 
što prime signal 1, svaka respektivna funkcija će postaviti Ticker, koji će izvršavati datu 
komandu sve dok opet ne bude primljen signal 0. Naprimjer, ako igrač1 prisitne dugme „Dole“, 
funkcija messageArrived_down_player1(MQTT::MessageData& md), će postaviti Ticker na 
funkciju članicu moveDown instance klase tenk1. Kada bude primljen signal 0, taj Ticker će biti 
detachovan.<br>
Problem UI smo riješili na sljedeći način. Korisnike aplikacije prilikom pokretanja aplikacije
dočeka MainMenu ekran sa kojeg imaju mogućnost pokrenuti igru, promjeniti boju tenkova i 
otvoriti About sekciju u kojoj se nalaze osnovni podaci o projektu. Za sve te mogućnosti kreirane 
su sljedeće metode koje vrše prikaz potrebnih podataka i objekata na display:<br>
-void MainMenu()<br>
-void ChangeColor()<br>
-void About()<br>
-void RenderScene()<br>
-void PauseMenu()<br>
-void NewGame()<br>
-void WinningScreen(int color) – ovdje boja predstavlja igrača koji je pobijedio<br><br>
Upravljanje ovim ekranima i prebacivanje sa jednog na drugi vrši metoda void
MenuController(). Glavna ideja ovog kontrolera je da posmatra stanje ekrana, te klikove koji su
izvršeni na njega. Nakon što klik bude registrovan korditante klika će biti upoređene sa 
kordinatama odgovarajućih opcija. Opcija čiji opseg budu sadržavao kordinate klika će biti 
pozvana.<br> <br> 
## Korisničko uputstvo ## 
<br>
Prije svega, kako bi se igra doživjela u potpunom iskustvu, developeri ove fan-favorite igrice 
preporućuju igranje sa dva igrača. Kako bi igrači mogli unositi komande svome tenku, potrebno 
je da na svoj android uređaj skinu MQTT Dash aplikaciju. Podešavanje svog MQTT brokera 
treba uraditi na sljedeći način:<br>
 
![slika1](https://user-images.githubusercontent.com/91013938/177194274-1bd20b78-cf12-49b9-bcc0-a427723af2fc.JPG)
<br>
Zatim igrači trebaju da dodaju odgovarajuće grafičke kontrole u vidu 6 switch/button elemenata <br>
te da svaki od njih, konfigurišu na sljedeće teme i to igrač 1 na:<br>
• g3/igrac1/up - slanje signala na ovu temu pokreće tenka prema gore<br>
• g3/igrac1/down - slanje signala na ovu temu pokreće tenka prema dolje<br>
• g3/igrac1/left - slanje signala na ovu temu pokreće tenka u lijevo<br>
• g3/igrac1/right - slanje signala na ovu temu pokreće tenka u desno<br>
• g3/igrac1/shoot - slanje signala na ovu temu ispaljuje projektil iz tenka<br>
• g3/pause - slanje signala na ovu temu otvara ekran pauze<br><br>
Igrač 2 se treba povezati na:<br>
• g3/igrac2/up - slanje signala na ovu temu pokreće tenka prema gore<br>
• g3/igrac2/down slanje signala na ovu temu pokreće tenka prema dolje<br>
• g3/igrac2/left - slanje signala na ovu temu pokreće tenka u lijevo<br>
• g3/igrac2/right - slanje signala na ovu temu pokreće tenka u desno<br>
• g3/igrac2/shoot - slanje signala na ovu temu ispaljuje projektil iz tenka<br>
• g3/pause - slanje signala na ovu temu otvara ekran pauze<br><br>
Nakon što pokrenu aplikaciju, igrače će prilikom pokretanja aplikacije dočekati sljedeći ekran:<br>

![slika2](https://user-images.githubusercontent.com/91013938/177194389-2dfe668b-8145-4745-aa33-6169a5a837fe.JPG)
<br>
Igrači zatim korištenjem kursora mogu na simulatoru odabrati neku od ponuđenih opcija.
Ukoliko odaberu opciju NEW GAME, igra će biti zapoćeta. Prikazati će se ekran za igru, te že 
tenkovi oba respektivna igraća biti prikazani. Tenk igraća 1 će biti prikazan u donjem lijevom 
uglu, dok će tenk igraća dva biti prikazan u gornjem desnom uglu.
Izgleda ekrana kada igraći pritisnu na opciju „NEW GAME“:<br>
![slika3](https://user-images.githubusercontent.com/91013938/177194523-9e5e351b-d2b2-496c-8ec8-07d4964ca444.JPG)

<br>
Igrači pritiskom na odgovarajuće grafičke kontrole će poslati signal svojim tenkovima. Igra će 
trajati sve do trenutka kada projektil tenka jednog igrača ne pogodi tenk drugog igrača. Tada se 
igra završava. te se igrač koji je ispalio projektil uzima za pobjednik i prikazuje se sljedeći ekran:<br>

![slika4](https://user-images.githubusercontent.com/91013938/177194626-569a9870-b22f-4217-8806-e228b00ba2a8.JPG)
<br>
Iz ovog prikaza, igrači se jedino mogu rutirati na glavni meni (Slika 2.). Ukoliko neko od igrača 
prije kraja igre pošalje signal za pauzu otvorit će se ekran pauze i on ima sljedeći izgled:<br>
![slika5](https://user-images.githubusercontent.com/91013938/177194728-8b843d23-9136-48e6-9593-fe8ce8723f46.JPG)

<br>
Sa ovog ekrana moguće je odabrati jednu od 2 ponuđene opcije. Ako se odabere opcija 
CONTINUE igra će se nastaviti, no ako se odabere opcija MAIN MENU igračima će ponovo biti 
prezentiran glavni meni (Slika 2.)<br>
Sa glavnoj menija (Slika 2.) moguće je odabrati opciju CHANGE COLOR koja otvara sljedeći 
ekran:<br>

![slika6](https://user-images.githubusercontent.com/91013938/177194834-7a6ec63a-ae31-4e9c-bbd7-18f0398106de.JPG)
<br>
Ovdje igrači klikom na neku od boja mijenjaju boju tenka sa kojim će igrati. Tu je i dugme 
BACK kojim se vraćaju na glavni meni (Slika 2.)<br>
Odabirom opcije About na glavnom meniju (Slika 7.) i ima sljedeći izgled:<br>
![slika7](https://user-images.githubusercontent.com/91013938/177194970-d3659276-e8f1-45ea-a2ee-9713992d29e7.JPG)

<br>
Ekran About sadrži osnovne podatke o aplikaciji. Sa ovog ekrana moguće se ponovo vratiti na 
glavni meni (Slika 2.) klikom na dugme BACK.

 


