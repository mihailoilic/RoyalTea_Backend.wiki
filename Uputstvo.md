### DEPRECATED ###
### !!! Obavezno u Api/appsettings.Development.json izmeniti podatke o konekciji ka SQL serveru u skladu sa lokalnom mašinom i ostaviti parametar MultipleActiveResultSets=true

Ako se projekat pokreće u Debug režimu - prilikom neuspešne validacije podataka prijavljivaće se Exception (ali aplikacija neće pući i može nastavi sa radom) zato što to još uvek nije došlo do globalnog exception handlera koji vraća odgovarajući response. U Release režimu ovo radi ispravno.


# Podeševanje baze podataka


### 1. Način - Migracije i Seeder

U SSMS-u napraviti praznu bazu sa imenom RoyalTea

Unutar DataAccess/AppDbContext zakomentarisati konstruktor koji prihvata parametre, a otkomentarisati konstruktor bez parametara, kao i metod OnConfiguring.
U navedenom metodu izmeniti SQL string za konekciju u skladu sa lokalnim SQL serverom
![image](https://user-images.githubusercontent.com/58343482/173419366-d736a617-7c01-4f5f-b3c6-0bfac9938c33.png)

Unutar Api/Extensions/ServiceContainer zakomentarisati jedinu naredbu unutar metoda AddAppDbContext()
![image](https://user-images.githubusercontent.com/58343482/173419664-083e9dd8-f940-4788-9fd8-54c8567a5acf.png)

Podesiti za solution da se pokreće DataAccess projekat i u konzoli pokrenuti pravljenje migracije i azuriranje baze: 

add-migration initial

update-database

Vratiti sve u prvobitno stanje i pokrenuti API.

POST metodom ka adresi /api/seed vrši se seedovanje.

### 2. Način - Skripta

U SSMS-u napraviti praznu bazu sa imenom RoyalTea

Pokrenuti priloženi SQL upit:
[https://pastebin.com/yysk2Fzr](https://pastebin.com/yysk2Fzr)

