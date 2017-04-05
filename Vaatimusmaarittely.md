# Vaatimusmäärittely

## Johdatus
Työn tilaaja (Karo Saharinen) on pyytänyt, että hänelle suunniteltaisiin järjestelmä, jonka toiminto on päättötyön arviointi.
### Palvelukuvaus
Asiakas haluaa mahdollisimman automatisoidun järjestelmän, jossa ensimmäinen askel on, että käyttäjä: Oppilas submittaa järjestelmään päättötyöehdotuksen, joka menee automaattisesti siitä vaiheittain eteenpäin, ensin KV-vastaavalle, joka lähettää sen eteenpäin ohjaajille (2kpl) työn hyväksymisen jälkeen. Pääohjaaja neuvottelee päättötyöstä opiskelijan kanssa, kunnes lopullinen versio on valittu ja tämä lähetetään kakkos ohjaajalle, joka tarkastaa päättötyön läpi ja lähettää vielä viimeiset korjausehdotukset. Opiskelija korjaa viimeiset ehdotukset ja lähettää korjatun version arviointiin. Arviointikone lähettää sähköpostia kaikille arvioijille joissa on linkki arvionti lomakkeeseen, vastaukset saatuaan arviointi kone lähettää arvostelun eteenpäin, arviointijärjestelmän ulkopuolelle.
## Asiakastarina
[[Linkki asiakastarinaan | Asiakastarina Opiskelija]]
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

## Touchpoint
![](http://imgur.com/fDUCTpa.png)

## Palveluun liittyvät toiminnalliset vaatimukset

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| TV001 | Järjestelmän käyttö pitää olla opastettu tarpeeksi selvästi | Käytettävyys | Kuka vastaa | 
| TV002 | Järjestelmän tulee ilmoittaa kaikille osapuolille jos työn tarkistusta ei ole suoritettu tietyllä aikavälillä | Käytettävyys | Kuka vastaa | 
| TV003 | Salasanan pitää olla vaihdettavissa | Käytettävyys | Kuka vastaa | 
| TV004 | Opiskelija ei pysty näkemään muiden töitä | Käytettävyys | Kuka vastaa | 
| TV005 | Opiskelija pystyy lataamaan työnsä tiettyinä tiedostomuotoina järjestelmään | Käytettävyys | Kuka vastaa | 
| TV006 | Arvioitava työ on mahdollista lukea järjestelmän sisällä ilman sen lataamista tietokoneelle | Käytettävyys | Kuka vastaa | 
| TV007 | Työn pystyy arvioimaan vain siihe valtuutetut käyttäjät | Käytettävyys | Kuka vastaa | 
| TV008 | Koko järjestelmällä tulee olla vähintään yksi Admin-käyttäjä jolla on oikeudet muokata muita käyttäjiä ja niiden oikeuksia | Käytettävyys | Kuka vastaa | 
| TV009 | Opiskelija pystyy lataamaan aikaisemmat versiot järjestelmästä | Käytettävyys | Kuka vastaa |
| TV010 | Järjestelmän tulee aina ilmoittaa kuittaukset kaikille osapuolille | Käytettävyys | Kuka vastaa | 

## Palveluun liittyvät ei-toiminnalliset vaatimukset
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ETV001 | Järjestelmän pitää toimia kaikilla selaimilla samanlaisesti |
| ETV002 | Järjestelmää voi käyttää muillakin kielillä kuin suomi esim. englanti,ruotsi  |
| ETV003 | Arviointityökalun käyttö ei voi olla monimutkainen  |
| ETV004 | Arviointityökalun toimintoja voidaan ohjeistaa "ajatuskuplilla"  |
| ETV005 | Arviointityökalun ulkoasu pitää olla asiallinen  |

## Palvelun ei-toimminalliset tietoturvavaatimukset
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ETTV001 | Yhteyden pitää olla aina HTTPS |
| ETTV002 | Kirjautuessa kysytään tunnistus esim. JAMK:in tunnuksilla |

## Palvelun ei-toiminnallisia suorituskykyvaatimuksia
| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| ETSV001 | Palvelun sivujen pitää latautua tietyssä ajassa esim. 3s |
| ETSV002 | Palvelun kaikki toiminnot tulee toimia kaikissa selaimissa |

## Testitapaukset
| Id | Testin kuvaus |
|:-:|:-:|
| [[TTI001 | Testitapaus 1]] | Sisäänkirjautuminen |
| [[TTI002 | Testitapaus 2]] | Uloskirjautuminen |
| [[TTI003 | Testitapaus 3]] | Työn lataus järjestelmään |
| [[TTI004 | Testitapaus 4]] | Arvionti prosessi |
| [[TTI005 | Testitapaus 5]] | Salasanan vaihto |

## Mockup-toteutus

[[Linkki mockuppiin | https://www.fluidui.com/editor/live/livePreview/cF9MTzNLZVBMVjhFQ2U1dzlIUlJNVldNRE12THlpeW5GUg==]]
## Tärkeimmät ominaisuudet
| Ominaisuus | Prioriteetti |
|:-:|:-:|
|[[Ominaisuus 1 | Ominaisuus 1]]| 1 |
|[[Ominaisuus 2 | Ominaisuus 2]]| 1 |
|[[Ominaisuus 3 | Ominaisuus 3]]| 2 |
