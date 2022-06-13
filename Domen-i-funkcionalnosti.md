## Domen

Domen koji aplikacija pokušava da reši je onlajn prodavnica čajeva i propratnih prozvoda. Oni su raspoređeni u kategorije, a za svaku kategoriju definisano je kojim specifikacijama raspolaže. Korisnici mogu da pretražuju i razgledaju proizvode, dodaju ih u korpu i eventualno kreiranju narudžbinu. 

## Funkcionalnosti

* Dodeljivanje JWT tokena u skladu sa tim koji korisnik se ulogovao, koji definiše njegov identitet i privilegije
* Korisnici sa inicijalnim privilegijama mogu da dodaju i izmenjuju svoje adrese za isporuku, dodaju proizvode u korpu, kreiraju i otkazuju (u skladu sa statusom) narudžbine i razgledaju proizvode, kategorije i specifikacije.
* Korisnik sa privilegijom 31 (za upravljanje svim korisnicima) može da menja podatke o svim korisnicima i dodeljuje im UseCase privilegije
* Svaki prikaz koji je namenjen da vrati više rezultata - uključuje straničenje i pretragu po ključnim rečima, a u nekim slučajevima i više od toga (npr. pretraga po datumu)
* U zavisnosti od privilegija korisnici mogu da menjaju celokupan sadržaj aplikacije (npr. izmena proizvoda, specifikacija, kategorija itd.)
* Audit Log (odnosno beleženje pristupa korisnika, sa mogućnošću pretraživanja)