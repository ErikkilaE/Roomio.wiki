Projekti-idea


Tilavarausjärjestelmä ja kalenteri


Järjestelmässä on kaikki tilat mitä voi varata ja niiden ominaisuudet.  Voidaan etsiä tiloja joilla on haluttuja ominaisuuksia kuten: koko (monelle paikat), varustus (projektori, videoneuvottelu, tms.), tyyppi (kokoushuone, luokkahuone), ajankohta.  Voidaan etsiä vapaita tiloja ja tehdä varauksia, yksittäisiä ja säännöllisesti toistuvia. Voidaan samalla automaattisesti tilata kahvit ja pullat.  Järjestelmästä saa raportteja jotka kertovat statistiikka tilojen käytöstä ja keneltä laskutetaan kustannukset. Node.js/express, AngularJS/React, MongoDB/SQL




taulukko : huone
* Id
* Kapasiteetti (nro of istumapaikkoja)
* Sijainti:
   * Kerros
   * Rakennus
   * site
* Tyyppi: kokoushuone, luokkahuone, …
* Varustelu (0 tai useampi näistä):
   * Projektori
   * Piirtoheitin
   * Fläppitaulu
   * Videoneuvottelu
   * Iso näyttö/telkkari
   * Äänentoisto
   * tms...


Taulukko: varaus
* Huone -> (viittaa) huone:id
* Ajankohta (alkuaika)
* Varauksen pituus
* Varaaja: nimi, sähköposti
* Pullatarjoilu: int (monelleko)
* Kuvaus: (“Erkin projektikokous”)


Rajaukset:
* Kalenteri käytössä ma-pe, klo 8-20
* Varaukset tunnin tarkkuudella (tasatunnein)
* Ei ota kantaa mihinkään vapaapäiviin, tms.
* Varaus päiväkohtainen, ei useamman päivän varauksia
* Huonekohtainen kalenteri näyttää viikon kerrallaan


Filtterit:
* Filtteröidä voi ajankohdan (päivämäärän ja kellonajan) ja kaikkien huonetaulukon kenttien suhteen
* Päivän valinta
* Ajankohdan valinta (kellonaika)
* Huoneen koko (montako ihmistä tarttisi mahtua)
* Sijainti
* Huoneen nimi
* Varustelu: (checkboxeja vaihtoehtoista)


Jatkokehitysmahdollisuuksia:
* Toistuvat varaukset
* Admin toiminnallisuudet:
   * Huoneiden lisäys, ominaisuuksien muuntelu
* Käyttäjähallinta
* Muistutukset varauksesta
* Varauksen muuttaminen tai poisto
* Raportointi:
   * Tilastoa huoneiden käytöstä
   * Pullalaskutus
* Mahdollisuus antaa käyttäjäpalautetta
* Pullatilauksen välittäminen ravintolalle huonevarauksen yhteydessä


User stories:
1. Käyttäjänä haluan katsoa tietyn huoneen varustelua / ominaisuuksia, jotta voin varata haluamani huoneen
2. Käyttäjänä haluan katsoa jonkun tietyn huoneen varaustilannetta, jotta voin suunnitella kokoukseni ajankohdan
3. Käyttäjänä haluan varata tiettynä ajankohtana huoneen jossa on tietynlainen varustus, jotta voin pitää kokouksen
4. Käyttäjänä haluan mahdollisuuden poistaa varauksiani


Jatkokehitys user stories:
* Käyttäjänä haluan mahdollisuuden muuttaa varauksiani
* Käyttäjänä haluan tietää omat varaukseni jotta voin tarvittaessa tehdä niihin muutoksia
* Käyttäjänä haluan tehdä toistuvia varauksia jotta (toistuvia) varauksia ei tarvitse tehdä yksitellen
* Käyttäjänä haluan muistutuksen tekemästäni varauksesta jotta muistan mennä kokoukseeni
* Käyttäjänä haluan että tekemäni varaus siirtyy suoraan kalenteriini jotta minun ei tarvitse tehdä sitä erikseen
* Admin-käyttäjänä haluan muokata huonetietoja jotta tilojen lukumäärä ja ominaisuudet vastaisivat tehtyjä muutoksia
* Admin-käyttäjänä haluan tietoja (raportteja) huoneiden käytöstä että voin tietää tarvitaanko muutoksia tilojen lukumäärään (tai ominaisuuksiin)
* Käyttäjänä haluan antaa palautetta käyttämästäni huoneesta jotta huone palvelisi paremmin minun käyttötarkoitustani
* Pullatoimittajana haluan saada pullatilauksen jotta voin toimittaa tilauksen haluttuna ajankohtana


Sopivia komponentteja / linkkejä joita voisi tutkia / koittaa / matkia
* https://github.com/intljusticemission/react-big-calendar
* https://www.npmjs.com/package/react-calendar-timeline
* https://react.rocks/tag/DatePicker
* http://www.fullstack4u.com/react-js/top-10-react-js-calendar-examples/
* https://www.mongodb.com/blog/post/6-rules-of-thumb-for-mongodb-schema-design-part-1
* https://angular-ui.github.io/bootstrap/#!#datepickerPopup
* https://angular-ui.github.io/ui-calendar/
* https://fullcalendar.io/
* https://medium.com/opinionated-angularjs/techniques-for-authentication-in-angularjs-applications-7bbf0346acec
