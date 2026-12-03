
# Hockey Center 2.0

**Tekijä: Lisette Täks

## Projektisuunnitelma

### Projektin idea

Projektin ideana oli toteuttaa NHL-aiheinen verkkosovellus, jossa käyttäjä voi seurata NHL-joukkueita, otteluita, sarjataulukkoa ja joukkueiden otteluohjelmia yhdestä paikasta.

Sovellus on suunnattu jääkiekosta ja erityisesti NHL:stä kiinnostuneille käyttäjille.

Projektin tavoitteena oli hyödyntää ulkoisia JavaScript-kirjastoja, erityisesti jQueryä ja Bootstrapia.

### Suunnitellut toiminnot

- NHL-joukkueiden tietojen hakeminen rajapinnasta.
- Joukkueiden logojen ja tilastojen näyttäminen.
- Joukkueiden hakeminen hakukentän avulla.
- Päivän NHL-otteluiden ja tulosten näyttäminen.
- NHL-sarjataulukon näyttäminen.
- Joukkuekohtaisen otteluohjelman näyttäminen.
- Suosikkijoukkueen tallentaminen selaimen localStorageen.
- Responsiivinen käyttöliittymä.

### Rautalankamalli / luonnos

![Rautalankamalli](img/wireframe.png)

## Verkkolinkit

- **Julkaistu sovellus:** [Hockey Center 2.0](https://hockey-center-2-0.netlify.app/)
- **GitHub-repositorio:** [Hockey Center 2.0 GitHub](https://github.com/takslisette/Hockey-Center-2.0)
- **Projektin videoesittely:** https://video.laurea.fi/media/t/0_u88os53h


## Tietoja sovelluksesta

**Hockey Center 2.0** on verkkosovellus, jonka avulla käyttäjä voi tarkastella NHL-joukkueiden tietoja, otteluita ja sarjataulukkoa.

Sovellus hakee tietoja ulkoisesta NHL-rajapinnasta AJAX-kutsujen avulla. Tiedot näytetään käyttäjälle dynaamisesti ilman, että koko verkkosivua tarvitsee ladata uudelleen.

Käyttäjä voi etsiä joukkueita hakukentän avulla, tarkastella joukkueiden otteluohjelmia sekä tallentaa suosikkijoukkueensa selaimen muistiin.

Sovelluksessa on tumma, jääkiekkoaiheinen käyttöliittymä, jonka toteutuksessa on hyödynnetty Bootstrapia ja omaa CSS-tyylitiedostoa.

## Teknologiat

- **HTML5** – verkkosivun rakenne ja sisältö.
- **CSS3** – sovelluksen ulkoasu, värit, kortit, animaatiot ja responsiivisuus.
- **JavaScript** – sovelluksen toiminnallisuus ja tietojen käsittely.
- **jQuery 3.7.1** – DOM-skriptaus, tapahtumankuuntelijat ja AJAX-kutsut.
- **Bootstrap 5.3.3** – käyttöliittymän komponentit, asettelu ja responsiivisuus.
- **NHL API** – joukkueiden, otteluiden ja sarjataulukon tietojen hakeminen.
- **CORS-proxy** – rajapintakutsujen mahdollistaminen selaimessa.
- **localStorage** – suosikkijoukkueen tallentaminen selaimeen.
- **Git ja GitHub** – versionhallinta ja ohjelmakoodin julkaiseminen.
- **Netlify** – verkkosovelluksen julkaiseminen.

## Sovelluksen käyttö

1. Avaa julkaistu sovellus yllä olevasta linkistä.
2. Selaa NHL-joukkueita ja niiden tilastoja.
3. Etsi haluamasi joukkue hakukentän avulla.
4. Tarkastele päivän NHL-otteluita ja tuloksia.
5. Tutustu NHL-sarjataulukkoon.
6. Valitse joukkue tarkastellaksesi sen otteluohjelmaa.
7. Valitse suosikkijoukkueesi.
8. Päivitä sivu ja tarkista, että suosikkijoukkueen valinta säilyy selaimen muistissa.

## Sovelluksen käynnistäminen paikallisesti

1. Kloonaa tai lataa repositorio GitHubista omalle koneellesi.
2. Avaa projektikansio esimerkiksi Visual Studio Codessa.
3. Avaa index.html selaimessa tai käytä Live Server -laajennusta.
4. Varmista, että internetyhteys toimii, sillä sovellus käyttää ulkoista rajapintaa ja CDN-kirjastoja.


## Tunnetut virheet / puutteet

Sovellus on riippuvainen ulkoisen NHL-rajapinnan ja CORS-proxyn toiminnasta. Jos jokin näistä palveluista ei ole käytettävissä, NHL-tietojen lataaminen voi epäonnistua.

Sovelluksen käyttämiseen tarvitaan internetyhteys.

## Oma arvio ja oppimisen reflektointi

### Missä onnistuin?

Mielestäni onnistuin toteuttamaan monipuolisen NHL-aiheisen verkkosovelluksen, jossa yhdistyvät ulkoisesta rajapinnasta haettavat tiedot ja visuaalinen käyttöliittymä.

Sovelluksessa hyödynnetään jQueryä AJAX-kutsuihin, DOM-skriptaukseen ja tapahtumankuuntelijoihin sekä Bootstrapia käyttöliittymän toteuttamiseen.

### Mikä oli haastavaa?

Haastavinta loppuen lopuksi oli ulkoasun muokkaaminen omannäköiseksi. Halusin sellaisen, mikä ei olisi niin tunnettu jo entuudestaan, mutta osattaisiin silti tunnistaa jääkiekkoaiheisena. Olen itse hieman tyytymätön visuaaliseen ulkoasuun, mutta kokeilen eri variaatioita tämän projektin jälkeen. 

### Mitä parantaisin, jos aikaa olisi enemmän?

Jos aikaa olisi enemmän, lisäisin sovellukseen pelaajakohtaisia tilastoja, enemmän joukkueiden tietoja sekä visuaalisia tilastokaavioita. (Esim pelaajakortteja)

### Mitä opin?

[Kirjoita omin sanoin, mitä opit jQuerystä, AJAX-kutsuista, Bootstrapista, DOM-skriptauksesta ja sovelluksen julkaisemisesta.]

### Mistä haluaisin oppia lisää?

Samaa aihetta, mutta vähän laajemmin vielä. Viilata enemmän yksityiskohtia ja hyödyntää eri variaatioita. 

**Oma arvio projektista: 8/10 pistettä**

## Lähteet ja kiitokset

- jQuery. Dokumentaatio. https://api.jquery.com/
- Bootstrap. Dokumentaatio. https://getbootstrap.com/docs/5.3/
- MDN Web Docs. JavaScript. https://developer.mozilla.org/en-US/docs/Web/JavaScript
- MDN Web Docs. localStorage. https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- NHL API. https://api-web.nhle.com/
- NHL. Joukkueiden tiedot ja logot. https://www.nhl.com/
- Netlify. Dokumentaatio. https://docs.netlify.com/
- GitHub. Dokumentaatio. https://docs.github.com/

### Tekoälyn käyttö

Projektissa käytettiin OpenAI:n ChatGPT-tekoälytyökalua tukena.

ChatGPT:tä hyödynnettiin projektin arviointikriteerien tarkistamisessa, Netlify-julkaisun ohjeistuksessa ja README.md-tiedoston laatimisessa.

Myös ohjelmakoodin toteuttamisessa, muun muassa visuaalisenkuvan apuna. Virheiden etsimisessä ja ratkaisuissa. 

## Lisenssi

Tämä projekti on lisensoitu MIT-lisenssillä.

Lisätietoja: [MIT License](LICENSE).
