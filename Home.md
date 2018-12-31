Prvi izvestaj

Postavila sam raniju verziju projekta za pocetak. U njemu je odradjeno sledece: 
Dodala sam iscrtavanje slike, kretanje igraca na 'a' i 'd' i skupljanje blokova(padaju blokovi razlicitih boja i gubis zivote ako propustis dobar blok ili pokupis pogresan).Odradjenje osnovne stvari po pitanju logike,kretanje i hvatanje blokova, iscrtavanje. Od 6 boja(crvena,zelena,plava,zuta,crna, bela) se biraju dve koje ce se koristiti za formiranje slike.Blok koji se pomera je one boje koju treba sakupiti i ako se pokupi ispravan blok on se dodaje u sliku.Blokovi na dnu matrice imaju indeks 0.(u ranijim verzijama koje sam kacila bio je 8 pa sam to sredila) Ispisuje se you win ako napunimo sliku.Dodata logika za zivote(ako pokupis onaj pogresan ili ne pokupis onaj koji je trebalo gubis zivot). Dodato je osvetljenje, animacije. Dodati ukrasi da bi igra izgledala zanimljivije.(Ova srca sto menjaju boju je bilo slucajno zbog koda iznad koji postavlja neku boju, ali je meni izgledalo bas zanimljivo pa sam ostavila tako).

Ono sto planiram da uradim za sledecu nedelju: Sistem za vise nivoa i da napravim drugi nivo(level).On ce takodje formirati neku sliku, kao i svaki naredni do krajnje verzije unapredjenog projekta gde ce sve te slike formirati jednu koja se sastoji iz svih tih prethodnih slika :)

Par slika sto se tice prvog izvestaja

![](slika1.png)

![](slika2.png)


Drugi izvestaj:

Odradila sam naredni(drugi) nivo igrice.Sustinski je ista logika koriscena kao u prvom sem sto se sada formira drugacija slika koja ce predstavljati telo finalne slike koju dobijamo ako igrac uspesno predje igricu. Ima oblik strelice  sto cu kasnije mozda malo i modifikovati.
Naredne nedelje je u planu sledeci nivo ili cu se pozabaviti poenima i mozda malo modifikovati ovaj drugi nivo.

Par slika sto se tice drugog izvestaja:

![](slika3.png)

![](slika4.png)

Treci izvestaj:

Odradjena je verzija sa ucitavanjem levela iz fajla levels.txt posto fajl moze da se menja u bilo kom trenutku, ne mora program ponovo da se kompilira da bi imao drugaciji level. Format levels.txt je n-broj levela, svaki level je predstavljen kao 9x9 matrica 0 i 1. Odradjen je i treci level, slika predstavlja "noge" nase finalne slike, odnosno tela.. Mozda slika sada deluje malo drugacije to je zato sto su blokovi jedne boje malo priblizeni kameri.
Za sledecu nedelju imam u planu da odradim jos neku animaciju kada se predje nivo, nekako kao da se kamera pomera na dole, kao neki prelaz na sledeci level...A u nekoj narednoj i da se odzumira slika i da se vidi sve.

Par slika sto se tice treceg izvestaja:

![](slika5.png)

![](slika6.png)

Cetvrti izvestaj:

Primetila sam bag u prethodnom commit-u gde kada se napuni ceo level iz nekog razloga se popuni polje koje se pokupi na kraju prethodnog levela. Sada je to reseno, kao sto je i dodata jedna linija koda koja je bila izostavljena sto se tice promenljive brojLevela...Izostavljena je dodela brojLevela=n;
Za sledecu nedelju imam u planu da odradim napomenuti prelaz na sledeci level iz prethodnog izvestaja.

Trenutno stanje ekrana(nepromenjeno u odnosu na prethodnu nedelju).
Slika:

![](slika7.png)

Peti izvestaj:
Odradjena je animacija prelaza na sledeci level i animacija odzumiranja kada igrac zavrsi sve levele.Takodje promenila sam logiku padanja blokova tako da svaki put pada blok koji nam treba posto ako padaju random blokovi(koji treba i koji ne treba) mnogo dugo bi trajalo da se predje igra.
Dodala sam i jedan commit gde se komandom space popune svi blokovi u levelu.
Za sledecu u nedelju je u planu da dodam neke poene ili mogucnost da se dobije zivot ukoliko igrac ne promasi neki broj blokova za redom ili tako nesto..

Par slika sto se tice trenutnog stanja ekrana:
![](slika8.png)

![](slika9.png)

![](slika10.png)

Sesti izvestaj:

Dodat je komboBrojac koji broji koliko blokova za redom je igrac uhvatio i potrebnoZaNoviZivot koji oznacava na koliko blokova dobijamo nov zivot. Dodat je i bar sa leve strane koji nam vizuelno pokazuje koliko smo blokova za redom pokupili i kada se on napuni onda dobijamo nov zivot.
Za sledecu nedelju imam u planu da odradim deo sa poenima npr svaki blok je 10 poena i ako ne propusti igrac blokove neko vreme to se duplira ili tako nesto.

Par slika sto se tice trenutnog stanja ekrana:
![](slika11.png)

![](slika12.png)

Sedmi izvestaj:

Dodate su int poeni i potrebnoZaScoreKombo i funkcija dodaj poene u kojoj se na osnovu komboBrojac(ovaj brojac koristimo i za dodavanje zivota) racuna koliko poena treba da se doda. Tako da se na svakih potrebnoZaScoreKombo poena duplira broj poena koji se dobija. Krece od 10 poena, ako pokupis 10 za redom onda sledece dobijas 20 pa 40 itd...

Slika trenutnog ekrana:
![](slika13.png)

----------------------------------------------KRAJ PROJEKTA-----------------------------------------------------------
