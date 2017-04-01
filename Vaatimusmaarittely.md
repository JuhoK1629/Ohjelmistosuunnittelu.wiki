# Vaatimusmäärittely

## Johdatus
Työn tilaaja (Karo Saharinen) on pyytänyt, että hänelle suunniteltaisiin järjestelmä, jonka toiminto on päättötyön arviointi.
### Palvelukuvaus
Asiakas haluaa mahdollisimman automatisoidun järjestelmän, jossa ensimmäinen askel on, että käyttäjä: Oppilas submittaa järjestelmään päättötyöehdotuksen, joka menee automaattisesti siitä vaiheittain eteenpäin, ensin KV-vastaavalle, joka lähettää sen eteenpäin ohjaajille (2kpl) työn hyväksymisen jälkeen. Pääohjaaja neuvottelee päättötyöstä opiskelijan kanssa, kunnes lopullinen versio on valittu ja tämä lähetetään kakkos ohjaajalle, joka tarkastaa päättötyön läpi ja lähettää vielä viimeiset korjausehdotukset. Opiskelija korjaa viimeiset ehdotukset ja lähettää korjatun version arviointiin. Arviointikone lähettää sähköpostia kaikille arvioijille joissa on linkki arvionti lomakkeeseen, vastaukset saatuaan arviointi kone lähettää arvostelun eteenpäin, arviointijärjestelmän ulkopuolelle.
## Asiakastarina
- Opiskelija aloittaa opinnäytetyön tekemisen
- Opiskelijalle määrätään ohjaavat opettajat
- Työn aihe hyväksytään
- Opiskelija tekee työnsä valmiiksi
- Opiskelija kirjautuu arviointi-ohjelmaan sisään
- Sitten opiskelija lataa opinnäytetyönsä ohjelmaan.
- Opinnäytetyön ohjaaja tarkastaa työn ja antaa siitä korjausehdotukset jos on tarve

 - Jos työ on puuttellinen
    - Opiskelija jatkaa työtään ehdotusten mukaan, kunnes se on hyväksyttävässä kunnossa
    - Kun työ on täyttänyt vaatimukset hän saa numeron

 - Jos työ on hyvä
    - Urkundilla tarkastus
    - Seminaari aiheesta
    - Työn arkistointi
    - Opiskelija saa numeron

- Valmistuminen

## Sidosryhmäkuva
![](http://i.imgur.com/Xwa9zXe.png)

### Asiakasprofiilit
- [[Jaakko Oja (Opiskelija)|Profiili1 Jaakko Oja]]
- [[Jasse Ranta (Opiskelija)|Profiili2 Jasse Ranta]]  
- [[Kalle Tie (Opiskelija)|Profiili3 Kalle Tie]]  
- [[Olavi Joki (Ohjaaja)|Profiili4 Olavi Joki]]  
- [[Ville Kulma (Koulutusvastaava)|Profiili5 Ville Kulma]]  
- [[Kovan luokan häkkeri (Uhka)|Profiili6 Kovan luokan häkkeri]]  

## Asiakaspolku (Customer Journey)
![](http://i.imgur.com/1JqrZuG.png)

## Käyttötapauksia
### Työn tekemisen käyttötapaus [[Linkki | Käyttötapaus 1]]
![](http://i.imgur.com/CHupYC1.png)
### Työn arvioinnin käyttötapaus [[Linkki | Käyttötapaus 2]]
![](http://imgur.com/YTQL5WU.png)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TV001 | Järjestelmän käyttö pitää olla opastettu tarpeeksi selvästi | Käytettävyys | Kuka vastaa | 
| TV002 | Järjestelmän tulee ilmoittaa kaikille osapuolille jos työn tarkistusta ei ole suoritettu tietyllä aikavälillä | Käytettävyys | Kuka vastaa | 
| TV003 | Epäselvissä kohdissa täytyy olla joku, joka osaa ohjata miten jatketaan | Käytettävyys | Kuka vastaa | 
| TV004 | Opiskelija ei pysty näkemään muiden töitä | Käytettävyys | Kuka vastaa | 
| TV005 | Opiskelija pystyy lataamaan työnsä tiettyinä tiedostomuotoina järjestelmään | Käytettävyys | Kuka vastaa | 
| TV006 | Arvioitava työ on mahdollista lukea järjestelmän sisällä ilman sen lataamista tietokoneelle | Käytettävyys | Kuka vastaa | 
| TV007 | Työn pystyy arvioimaan vain siihe valtuutetut käyttäjät | Käytettävyys | Kuka vastaa | 
| TV008 | Koko järjestelmällä tulee olla vähintään yksi Admin-käyttäjä jolla on oikeudet muokata muita käyttäjiä ja niiden oikeuksia | Käytettävyys | Kuka vastaa | 
| TV009 | Opiskelija pystyy lataamaan aikaisemmat versiot järjestelmästä | Käytettävyys | Kuka vastaa |
| TV010 | Järjestelmän tulee aina ilmoittaa kuittaukset kaikille osapuolille | Käytettävyys | Kuka vastaa | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ETV001 | Järjestelmän pitää toimia kaikilla selaimilla samanlaisesti |
| ETV002 | Järjestelmää voi käyttää muillakin kielillä kuin suomi esim. englanti,ruotsi  |
| ETV003 | Arviointityökalun käyttö ei voi olla monimutkainen  |
| ETV004 | Arviointityökalun toimintoja voidaan ohjeistaa "ajatuskuplilla"  |
| ETV005 | Arviointityökalun ulkoasu pitää olla asiallinen  |

## Ominaisuudet

[[Ominaisuus 1 | Ominaisuus 1]]  
[[Ominaisuus 2 | Ominaisuus 2]]  
[[Ominaisuus 3 | Ominaisuus 3]]
