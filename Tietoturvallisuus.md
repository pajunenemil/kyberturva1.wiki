# Tietoturvan määritelmä
Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös

4. Pääsynvalvonnasta (Access control)
5. Kiistämättömyydestä (Nonrepudiaton)

## Luottamuksellisuus
Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikeilla tavalla

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tiedot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja. 

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoittaa kuka teki muutoksia tietoihin tai katseli niitä. -> lokijärjestelmä ja sähköinen tunnistus eli autentikaatio (authentication)

# Riskien hallinta
Tietoturvalisuuden ylläpito on osa riskien hallintaa. Siihen kuuluu riskien tunnistaminen(etsiminen, assesment), niiden vaikutusten arviointi (mitä vaikuttaa, jos vahinko tapahtuu, evaluation) sekä miten riskeihin reagoidaan (counter measures)

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua -> realisoituneet riskit ja potentiaaliset riskit sekä tulevaisuus eli uhkakuvat

## Vaikutusten arviointi
Mitä vahingon tapahtumien aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski -> ei vaikutusta toimintaan
* Tavanomainen riski -> haittaa toimintaa, taloudellisa menetyksiä
* Sietämätön riski -> toiminta keskeytyy tai päättyy kokonaan, suuria taloudellisia menetyksiä, kenties konkurssi

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys
Miten usein riski todennäköisesti realisoituu esim.

*Äärimmäisen harvoin 1 pistettä.
*n. viiden vuoden sisällä 2 pistettä.
*Vuoden parin välein 3 pistettä.
*Useammin 4 pistettä.

![Riskienevaluointitaulukko](https://user-images.githubusercontent.com/97280425/187872564-3f5b28bb-4169-4c26-a4ee-31465ba8875a.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeiin voi (aina ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* **Piennenetään riskiä**, tehdään varotoimenpiteitä, ettei vahinkoa sattuisi -> varautudaan 
* Siirretään riski jonkun muun kannettavaksi -> ulkoistaminen tai vastavakuutukset

# RASEKO:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori
![RasekoTietojärjestelmä](https://user-images.githubusercontent.com/97280425/187894820-043a3c85-b82a-4ddf-aba0-53f57d80da0a.png)

## Riskikartoitus
Tehtävänäsi on lähteä ryhmän kanssa miettimään riskejä:
* "Mikä tapahtuma voisi vaarantaa tietoturvallisuuden?"
* "Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?"

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident) väliset yhteydet saadaan näkyviin.