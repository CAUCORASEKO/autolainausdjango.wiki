## 1. Johdanto

Autolainaus-järjestelmä on suunniteltu helpottamaan ajoneuvojen hallintaa ja lainausprosessia. Järjestelmä mahdollistaa:

Ajoneuvojen lisäämisen ja muokkaamisen.

Asiakastietojen hallinnan.

Lainausten hallinnan ja palautukset.

Viivakoodien generoinnin ja tulostamisen.

## 2. Järjestelmän vaatimukset

Selaimet

Järjestelmä toimii seuraavilla selaimilla:

Google Chrome (suositeltu)

Mozilla Firefox

Microsoft Edge

Palvelimen vaatimukset

PHP 7.4 tai uudempi.

MySQL-tietokanta.

Apache- tai Nginx-palvelin.

## 3. Käyttöohjeet

### 3.1 Kirjautuminen

Siirry kirjautumissivulle.

Syötä käyttäjänimi ja salasana.

Paina "Kirjaudu".

### 3.2 Ajoneuvojen hallinta

Ajoneuvon lisäys

Siirry hallintapaneeliin.

Täytä seuraavat tiedot:

Merkki

Malli

Rekisterinumero

Vuosi

Kunto

Paina "Lisää ajoneuvo".

Ajoneuvon muokkaus

Valitse ajoneuvo listasta.

Tee tarvittavat muutokset.

Paina "Tallenna muutokset".

Ajoneuvon poistaminen

Valitse poistettava ajoneuvo listasta.

Paina "Poista".

Tällä toiminnolla voit poistaa ajoneuvon, joka ei ole enää käytettävissä, esimerkiksi jos ajoneuvo ei ole enää saatavilla autotallissa.

### 3.3 Lainauksen hallinta

Lainauksen luominen

Siirry Lainaukset-osioon.

Valitse asiakas ja ajoneuvo pudotusvalikosta.

Täytä lainauksen tiedot:

Lainauksen aloituspäivä

Lainauksen päättymispäivä

Paina "Luo laina".

Tulosta lainauslomake ja viivakoodi.

Lainauksen luomisen jälkeen ajoneuvon tietoihin lisätään vaihtoehto "Lainaus", joka vie suoraan lainauksen luontisivulle.

Lainauksen palautus

Siirry Manuaalinen palautus -osioon.

Tätä vaihtoehtoa käytetään, jos viivakoodin lukeminen ei ole mahdollista palautushetkellä.

Syötä viivakoodin numero tai valitse ajoneuvo.

Täytä palautuksen tiedot.

Paina "Palauta".

### 3.4 Viivakoodien käyttö

Jokainen laina generoi yksilöllisen viivakoodin.

Viivakoodi sisältää lainaustiedot nopeaa käsittelyä varten.

Voit tulostaa viivakoodin lainauksen luomisen yhteydessä.

## 4. Järjestelmän ylläpito

### 4.1 Käyttäjäoikeudet

Ylläpitäjä voi luoda uusia käyttäjiä ja hallita nykyisiä käyttäjäoikeuksia.

Käyttäjäoikeudet määrittelevät, kuka voi muokata ajoneuvoja tai luoda lainauksia.

### 4.2 Tietojen varmuuskopiointi

Suositellaan varmuuskopioimaan tietokanta säännöllisesti.

Voit käyttää MySQL-dump-työkalua tai kolmannen osapuolen ohjelmistoja.

## 5. Yleisiä ongelmia ja ratkaisuja

Ongelma: En pääse kirjautumaan

Tarkista käyttäjänimi ja salasana.

Ota yhteyttä ylläpitäjään, jos salasana on unohtunut.

Ongelma: Viivakoodia ei voi tulostaa

Tarkista tulostimen yhteys ja toiminta.

Varmista, että selaimessa on sallittu tulostaminen.

Ongelma: Ajoneuvoa ei voi lisätä

Varmista, että kaikki pakolliset kentät on täytetty.

Tarkista, onko rekisterinumero jo käytössä.

## 6. Lisätiedot ja tuki

Dokumentaatio: Katso lisäohjeita projektin GitHub-sivulta.

Tuki: Ota yhteyttä ylläpitäjätiimiin ongelmatilanteissa.

Kiitos, että käytät Autolainaus-järjestelmää!

![autolainaus-wiki_page-0001](https://github.com/user-attachments/assets/3657326b-b4de-4b37-8234-7a37aae5dbb2)
