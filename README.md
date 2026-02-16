# Ohjelmistorobotiikka ja -automaatio

## Projektin tavoite

Projektin tavoitteena on automatisoida paperisten ostolaskujen käsittely. Yrityksessä paperilaskut skannataan PDF-muotoon ja tallennetaan yhteiseen hakemistoon odottamaan käsittelyä.

Projektissa toteutetaan RPA-ratkaisu, joka:
- lukee PDF-laskut hakemistosta
- muuntaa laskutiedot yhtenäiseen CSV-muotoon
- validoi laskujen tiedot
- tallentaa laskut MySQL-tietokantaan

Ratkaisu toteutetaan kahdella RPA-teknologialla:
- UiPath (PDF → CSV)
- Robot Framework (CSV → validointi → MySQL)

## Projektin arkkitehtuuri

1. PDF-laskut tallennetaan `input_pdfs`-hakemistoon.
2. UiPath lukee PDF-tiedostot ja muodostaa CSV-tiedoston.
3. CSV tallennetaan `temp_csv`-hakemistoon.
4. Robot Framework:
   - lukee CSV-tiedoston
   - tarkistaa IBAN-numeron
   - validoi viitenumeron
   - tarkistaa rivisummien ja kokonaissumman täsmäävyyden
   - määrittää laskun statuksen
   - kirjoittaa tiedot MySQL-tietokantaan

Tietokantaan tallennetaan myös:
- Status (OK / ERROR)
- Comments (mahdolliset virheilmoitukset)

Projektin prosessi päättyy tähän. Laskut siirtyvät myöhemmin erilliseen hyväksyntäjärjestelmään.

## Hakemistorakenne

Projektissa käytetään seuraavaa kansiorakennetta:

invoice-automation/
├── input_pdfs/
├── temp_csv/
├── rpa_uipath/
├── rpa_robotframework/
├── db/
└── GitHub/

## Käytetyt teknologiat

Projektissa käytetyt teknologiat:
- UiPath
- Robot Framework
- MySQL
- CSV
- GitHub

## Tietokantarakenne

MySQL-tietokantaan luodaan taulu:

CREATE TABLE invoices (
  id INT AUTO_INCREMENT PRIMARY KEY,
  invoice_number VARCHAR(50),
  iban VARCHAR(34),
  reference VARCHAR(50),
  total_sum DECIMAL(10,2),
  row_sum DECIMAL(10,2),
  status VARCHAR(20),
  comments TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

### Status-arvot
- OK – Lasku läpäisi kaikki validoinnit
- ERROR – Laskulla havaittiin virheitä
Comments-kenttään tallennetaan tarkemmat virhetiedot.

## Validointisäännöt

Robot Framework tarkistaa seuraavat asiat:
- IBAN-numeron oikeellisuus
- Viitenumeron oikeellisuus
- Rivisummien ja kokonaissumman täsmäävyys

Jos jokin tarkistus epäonnistuu:
- Status = ERROR
- Comments = selite virheestä

## Versionhallinta

GitHubia käytetään projektin versionhallintaan. Repository sisältää vain lähdekoodin ja dokumentaation. Testiaineistoja tai tunnistetietoja ei tallenneta GitHubiin.

## Projektin vastuunjako

- UiPath: PDF-tietojen lukeminen ja CSV-muodostus
- Robot Framework: Validointi ja tietokantaan kirjoitus
- MySQL: Laskutietojen tallennus

## Yhteenveto

Projektissa automatisoidaan paperisten ostolaskujen käsittely hyödyntämällä kahta eri RPA-teknologiaa. Ratkaisu mahdollistaa laskujen validoinnin ennen niiden siirtymistä hyväksyntäprosessiin, parantaen prosessin tehokkuutta ja vähentäen manuaalista työtä.

